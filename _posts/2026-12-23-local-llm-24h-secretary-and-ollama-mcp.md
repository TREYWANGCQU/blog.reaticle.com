---
layout: post
lang: cn
title: 本地模型的 24h 秘书，你值得拥有
date: 2026-12-23
tags: ai
mathjax: false
---

在商务报告、邮件处理与科研论文、数据推进双线并行的日常工作里，真正拖慢决策节奏的往往不是单次任务的复杂度，而是分散在未读邮件、代码提交与待办文档之间的信息碎片。本地工作站已经常备一张 RTX 4090（24 GB 显存）和部署就绪的 **Qwen3.8-27B-Heretic**（本地标签 `nsfw-lab-27b:latest`），但如果把本地大模型粗暴地接入主对话流、当成云端模型的廉价平替，很快会撞上三堵墙：冷启动与思考模式拉长交互等待、显存余量不足引发模型重载或 CPU 卸载，以及敏感原文经云端 Agent 中转带来的外泄风险。

与其追求“本地模型全天候接管一切”，不如先划清分工边界。本文基于实机探针与测速数据，拆解一套低侵入的工程方案：**用确定性 Python 脚本守住隐私、显存与发信三道闸门，用不传 `num_ctx` 的轻量 stdio MCP Server 维持跨工具零重载共享，并把推理强度（`reasoning_effort`）收敛为可预测的映射契约。**

---

## 1. 一张 24 GB 显卡上的三道物理边界

方案设计的第一步不是画自动化蓝图，而是先摸清本地运行环境的真实上限。在当前工作站（`NVIDIA GeForce RTX 4090`，总显存 `24564 MiB`，桌面常驻占用约 `2.18 GiB`）与 `Ollama 0.40.25`（已配置 `OLLAMA_MODELS=D:\ai\model`、`OLLAMA_FLASH_ATTENTION=1`、`OLLAMA_KV_CACHE_TYPE=q8_0`）下，本地模型 `nsfw-lab-27b:latest`（基于 `RVN-Q4_K_M-multilingual.gguf`，体积 `15.41 GB`，Modelfile 固化 `num_ctx 98304`、`num_predict -1`）的实机单次测速结果如下（探针不传 `num_ctx`，统一使用短题 `1+2+3+4+5`）：

| 测试项 | `think` 参数 | 总耗时 | 加载耗时 | Prompt / Eval Tokens | 生成速度 (`tok/s`) | 思考字符数 | 结果 |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | :--- |
| 冷启动 | `false` | `12.66s` | `11.94s` | 39 / 12 | `44.56` | 0 | 通过 |
| 热驻留 | `false` | `0.45s` | `0.00s` | 39 / 15 | `52.81` | 0 | 通过 |
| 热驻留 | `"low"` | `3.40s` | `0.01s` | 67 / 153 | `50.32` | 194 | 通过 |
| 热驻留 | `"medium"` | `8.93s` | `0.00s` | 37 / 430 | `49.80` | 495 | 通过 |
| 热驻留 | `"high"` | — | — | — | — | — | **`HTTP 500` Jinja Exception** |

> 说明：`ollama show` 中显示的 `architecture: qwen35`、`26.9B` 来自该 GGUF 复用的架构标识，实际模型即 `Qwen3.8-27B-Heretic`，无需额外执行 `ollama pull`。

这组实测数字直接推导出三条硬约束，任何绕开它们的上层封装都会在日常使用中频繁失效：

1. **显存余量逼近红线，禁止私自覆盖 `num_ctx`**：加载 `nsfw-lab-27b:latest` 后，`nvidia-smi` 显示已用显存 `21686 MiB`（`21.18 GiB`）、**仅剩 `2457 MiB`（`2.40 GiB`）**，`100% GPU` 驻留。这意味着同一时刻只容得下**单模型驻留**；一旦某个客户端（例如新接入的 MCP Server）在请求体中传入与 Modelfile 固化值 `98304` 不同的 `num_ctx`，就会触发 KV Cache 重建与约 `12s` 的重载，甚至在前台并行打开 Blender 或 ComfyUI 时将权重挤出显存、回落到 CPU。
2. **GGUF 内置模板存在参数断层**：`RVN-Q4_K_M-multilingual.gguf` 的 `gguf_chat_template` 仅接受 `false`、`"low"`、`"medium"` 和 `"xhigh"`（默认）。按直觉传入 `"high"` 会直接触发 `HTTP 500` Jinja 异常。调用层需要直连原生 `/api/chat` 接口，并在内部显式完成参数映射。
3. **思考预算与交互延迟互相挤压**：热驻留关闭思考时短题仅需 `0.45s`，打开 `"low"` 升至 `3.40s`，`"medium"` 达到 `8.93s`。更隐蔽的风险在于：Ollama `/api/chat` 的 `num_predict` 是**思考 token 与正文 token 的总预算**；若调用方强行设小上限（如 `1024` 或 `2048`），可能出现思考过程耗尽预算、最终正文为空。因此默认应沿用 Modelfile 的 `num_predict -1`（不截断），并通过默认关闭思考来守住前台响应速度。

---

## 2. 三层分工：把隐私、调度与推理拆开

把本地 27B 变成 24h 个人秘书，最常见的反模式是让云端定时 Agent 直接读取原始未读邮件或内部文档，再把原文转发给本地模型总结——这样一来，即便摘要是在本地生成的，敏感原文也已经穿过公网云端上下文，失去了本地部署的意义。

更稳妥的做法是把数据流拆成物理隔离的三层，由确定性 Python 脚本承担前置采集、闸门过滤与本地直连压缩，云端 Sidecar 仅充当“发信投递员”：

```mermaid
flowchart LR
    subgraph Sources["本地与入站数据源（零敏感外泄）"]
        G["Gmail 只读增量"]
        W["本地工作区变更（Git / TODO / 文档）"]
        S["既有 Sidecar 状态文件"]
    end

    subgraph Gate["第一层：确定性 Python 预采集与闸门"]
        P["collect_digest_inputs.py（去重 / 冷却 / 增量判定 / 显存预检）"]
    end

    subgraph LocalLLM["第二层：本地 Ollama（RTX 4090 24GB）"]
        O["nsfw-lab-27b:latest（继承 num_ctx 98304）"]
    end

    subgraph MCP["按需交互通道"]
        M["ollama_qwen_mcp.py（stdio JSON-RPC 2.0）"]
    end

    subgraph Delivery["第三层：Sidecar 投递（仅收脱敏摘要）"]
        SC["Antigravity Sidecar Agent（shouldSendEmail + 脱敏摘要）"]
        MG["Mailgun MCP（reaticle.com 个人白名单通道）"]
    end

    G --> P
    W --> P
    S --> P
    P -->|"无增量或显存不足 -> 静默退出"| End["Skip"]
    P -->|"有增量 -> 本地直连 /api/chat 压缩"| O
    O -->|"仅输出脱敏高密度文本"| SC
    SC --> MG
    M <-->|"显式点名时直连 /api/chat"| O
```

在这一架构里，每类任务由谁接手、在什么条件下成立、超出边界后如何退让，都有明确划分：

| 任务类型 | 推荐执行方 | 运行条件与档位 | 适用边界 |
| :--- | :--- | :--- | :--- |
| **晨报 / 晚报高密度蒸馏** | 本地 27B（定时脚本直连） | 存在未读邮件增量或待办漂移；`think="low"` 或 `false` | 单次汇总输出控制在 300 字以内；无增量直接跳过 |
| **隐私敏感草稿预处理** | 本地 27B（直连或 MCP 显式调用） | 征信、合同、内部纪要或个人复盘等不宜出域文本 | 先完成脱敏摘要、字段抽取与要点聚类，再视情况交云端 |
| **批量初筛与日志聚类** | 本地 27B | `think=false` / `"low"` 极速批处理，省云端额度 | 筛出约 10% 需深度裁决的条目，其余本地消化 |
| **夜间 / 周末离线复盘** | 本地 27B | 空闲显存充足且人不在前台交互时启用 `think="xhigh"` | 不用于实时交互场景，结果通过次日或周日晚间邮件交付 |
| **交互式小工具委派** | `ollama-qwen` MCP | 主对话显式点名“用本地 27B 润色/脱敏/抽取/对比” | 禁止自动劫持常规云端主对话的前后置流程 |
| **强实时工具编排与跨库裁决** | 云端主模型 | 涉及多轮复杂工具调用或跨 10+ 仓库的架构判断 | 超出单卡 27B 稳定性与吞吐优势区，不再硬压到本地 |

---

## 3. 防疲劳的邮件契约：无增量不发信

后台自动化最容易演变成新的噪音源。如果每天固定发送两封塞满流水账的长邮件，读者三天内就会养成直接归档的习惯。要让邮件通道长期维持高信噪比，需要在内容结构与触发门禁两侧同时做减法。

**在内容结构上**，固定为阅读耗时不超过 60 秒的三段式极简模板：

- `【今日决断 Top 3】`：每条一句话，按 `[项目/领域] 动作 + 截止/阻塞点 + 推荐选项` 组织，直接服务决策。
- `【增量雷达】`：仅列发生变化的条目（新来信待回复、仓库滞后或冲突、里程碑逾期），无变化项一律省略。
- `【已代劳/已过滤】`：用一行统计交代噪音屏蔽情况（例如“已过滤 14 封通知类邮件，3 条低优动态留待周末汇总”），让读者确认系统仍在工作而不占用注意力。

**在触发门禁上**，三条硬规则由确定性 Python 脚本兜底，不依赖模型自律：

1. **No Delta, No Email**：先做状态 diff；若当日无新邮件且无逾期预警，直接退出，**0 次 LLM 调用、0 封邮件发出**。
2. **发信白名单与自提醒边界**：沿用现有 `reaticle-mail` 与 `sidecars` 机制（`CRON_TZ=Asia/Shanghai` + Mailgun `post-v3-domain-messages`，发件域名 `reaticle.com`），24h 自动秘书邮件的收件人硬编码锁定为个人预设白名单邮箱，仅对“发给自己”的场景豁免人工确认（HITL）；涉及任何外部收件人仍维持人工确认门禁。
3. **去重冷却与时间窗分流**：写入摘要内容的 SHA-256 指纹与 `lastSentAt` 状态文件，相同摘要 24h 内禁止重发。时间窗按用途切分——晨报定在 `08:30`（聚焦当日 Top 3 与昨日遗留）；急件哨兵每 30–60 分钟纯脚本扫描一次，仅命中高优白名单发件人、关键词或逾期红线时才唤醒本地 27B 压缩并触发邮件，并带 `4h` 同事件冷却；周报定在周日 `20:00`，借夜间窗口跑 `think="xhigh"` 趋势复盘。

---

## 4. 轻量 stdio MCP Server 与 `reasoning_effort` 映射契约

除了无人值守的定时管道，日常在 Antigravity 主对话中偶尔也需要显式调用本地 27B 做一段文本脱敏或要点抽取。在已核查的 Python 环境（`C:\Python314\python.exe`，`Python 3.14.4`）中，系统已安装 `httpx` 与 `requests`，并未预装 `mcp`、`ollama` 或 `pydantic`。因此，MCP Server 采用**纯 Python 标准库 + `httpx` 手写 stdio JSON-RPC 2.0** 的轻量路线——启动快、零外部框架依赖、也免去了维护独立 venv 的长期成本。

由于 Antigravity 通过 `stdin`/`stdout` 承载 MCP 协议帧，**所有诊断日志、异常堆栈与超时重试信息统一写入 `stderr`**，避免任何 `print()` 污染 `stdout` 导致握手断裂。暴露的工具收敛为最小完备集：

- `ollama_chat`：向原生 `/api/chat` 发送单轮或多轮请求，支持显式指定 `reasoning_effort`、`model`、`system`、`temperature`、`keep_alive` 与 `include_thinking`（默认 `false`，防止冗长思考草稿撑爆主对话上下文）。默认不传 `num_ctx`。
- `ollama_digest_to_brief`：固定产出“Top 3 决断 / 增量雷达 / 风险与过滤统计”Markdown 的高密度压缩工具，默认 `reasoning_effort` 为 `"low"` 或 `"none"`。
- `ollama_health`：只读探针，聚合 `/api/tags`、`/api/show` 与 `/api/ps`，返回在线状态、当前驻留模型、GPU 比例与 `thinking` 能力。

推理强度的映射契约严格贴合前文实测结果，把模板不兼容问题吸收在 Server 内部，并按 **单次 tool call 入参 > 环境变量 `OLLAMA_DEFAULT_REASONING_EFFORT` > 硬编码默认值 `"none"`** 三级优先级生效：

| 档位 | MCP 入参 `reasoning_effort` | `/api/chat` 实际载荷 | 适用场景 |
| :--- | :--- | :--- | :--- |
| 关闭（默认） | `"none"` | `"think": false` | 邮件分类、字段抽取、格式转换、交互问答（热驻留约 `0.45s`） |
| 低 | `"low"` | `"think": "low"` | 日常晨报压缩、单封邮件要点提炼（热驻留短题约 `3.40s`） |
| 中 | `"medium"` | `"think": "medium"` | 跨文档摘要、技术方案对比、脱敏草稿生成（热驻留短题约 `8.93s`） |
| 高（兼容映射） | `"high"` | **`"think": "xhigh"`** | 内部自动映射，规避 Jinja `HTTP 500`；复杂报告审阅 |
| 超高（离线） | `"xhigh"` | `"think": "xhigh"` | 夜间或周末离线深度推演，不建议用于交互等待场景 |

对应的 Antigravity MCP 配置片段如下（追加至 `mcpServers` 对象内）：

```json
// config/mcp_config.json
{
  "mcpServers": {
    "ollama-qwen": {
      "command": "C:\\Python314\\python.exe",
      "args": [
        "C:\\Users\\Reaticle\\.gemini\\config\\mcp_servers\\ollama_qwen_mcp.py"
      ],
      "env": {
        "OLLAMA_HOST": "http://127.0.0.1:11434",
        "OLLAMA_MODEL": "nsfw-lab-27b:latest",
        "OLLAMA_DEFAULT_REASONING_EFFORT": "none",
        "OLLAMA_KEEP_ALIVE": "10m",
        "OLLAMA_TIMEOUT_SEC": "180"
      }
    }
  }
}
```

配置里有两处刻意留白值得单独说明：一是**不设置 `OLLAMA_NUM_CTX`**，确保请求体默认不带 `num_ctx`，与 VS Code Copilot 或 Python CLI 交替调用时共用 `98304` 零重载；二是 **`OLLAMA_KEEP_ALIVE` 设为 `"10m"`**，在减少 `11.94s` 冷启动开销与释放 21 GiB 显存之间取折中——若某时段高频交互可调至 `"30m"`，而离线批处理脚本跑完即走时可单次传 `keep_alive: 0` 立即归还显存。

---

## 5. 故障防御与尚未核销的假设

工程方案能长期安静运转，靠的是对失效模式的提前隔离：

- **Ollama 未启动或端口不可达**：MCP 工具捕获连接异常后返回结构化错误 JSON（附带 `ollama serve` 提示），不让 stdio 子进程崩溃退出。
- **单卡 24 GB 显存争用与超时**：配置 `180s` HTTP 超时与跨进程文件锁；定时批处理脚本运行前先读取 `nvidia-smi` 空闲显存，余量不足时直接跳过本轮执行，避免干扰前台渲染或推理任务。
- **内容重复或异常重发**：通过 SHA-256 指纹与 `lastSentAt` 冷却状态文件双重拦截，防止脚本重试引发邮件轰炸。

同时需要把**尚未实测核销的四个假设**单独列明，避免在落地前误当成既定事实：

1. **`"think": "xhigh"` 的真实长文本开销**：短题探针尚未覆盖长文本晨报/周报载荷，`xhigh` 在实际业务摘要下的耗时、思考 token 长度与输出质量仍待实测验证。
2. **Windows 电源与睡眠策略**：工作站夜间若进入睡眠或休眠，本地 Ollama 与定时任务会一并中断；需确认当前主机是否允许仅熄屏常驻，或改由 `Windows Task Scheduler` 配合唤醒策略补位。
3. **入站邮件转发链路稳定性**：入站只读聚合依赖 Cloudflare Email Routing 将 `@reaticle.com` 稳定转发至 Gmail，该链路的长期可靠性仍需在实际运行窗口内观察确认。
4. **长文本 Prefill 叠加峰值显存**：空载加载模型后仅余 `2.40 GiB` 显存；`num_ctx 98304` 在浏览器、Blender 并行且输入长文档时的峰值显存余量尚未压测。

---

## 6. 落地顺序与验收判据

由于四个工作包之间存在清晰的前后依赖（先确认边界，再写脚本、接入配置、部署边车），落地过程采用单会话串行推进（`Single` 拓扑）：

1. **W1（边界核销）**：在真实摘要载荷下补测 `xhigh` 耗时与质量，确认 Windows 夜间电源策略及 `@reaticle.com` 到 Gmail 的转发状态。
2. **W2（MCP Server 实现）**：编写 `ollama_qwen_mcp.py`，落实不传 `num_ctx`、`high -> xhigh` 映射与 `stderr` 日志隔离。
3. **W3（配置接入与冒烟）**：增量更新 `mcp_config.json`，使用 `C:\Python314\python.exe` 完成 stdio 协议握手测试。
4. **W4（24h 秘书第一版）**：部署直连 `/api/chat` 的本地预采集脚本 `collect_digest_inputs.py`（含显存预检、单卡锁与指纹冷却），并配置 `local-secretary-digest/sidecar.json` 及最小权限 `access_grants`。

上线前按六条可测判据逐项核验：stdio 握手（`initialize` → `tools/list` → `tools/call`）全流程 `stdout` 无杂音；`ollama_health` 准确返回 `nsfw-lab-27b:latest` 与 `/api/ps` 驻留比例；与 VS Code Copilot / Python CLI 交替调用时无 KV Cache 重建或模型重载；五档 `reasoning_effort`（`none` / `low` / `medium` / `high` / `xhigh`）调用均无 `HTTP 500` Jinja 异常且耗时梯度合理；默认响应 `include_thinking=false` 不泄露思考草稿；无增量或空闲显存不足时定时管道严格静默（`shouldSendEmail=false`，0 次 LLM 调用、0 封邮件发出）。

这套方案把“本地模型能不能干重活”的问题，改写成了“怎么让它安静、安全、不打扰地干对的那一小部分活”。等 W1–W4 跑通并积累两周真实晨报数据后，下一步真正值得迭代的不是更大的参数量，而是用这批反馈数据进一步校准急件哨兵的白名单阈值与 `xhigh` 离线复盘的提示词模板。

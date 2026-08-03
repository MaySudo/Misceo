# Misceo

[English](README.md) · **简体中文**

[![npm 版本](https://img.shields.io/npm/v/%40misceo%2Fcli?label=npm)](https://www.npmjs.com/package/@misceo/cli)
[![许可证](https://img.shields.io/badge/license-FSL--1.1--ALv2-green)](LICENSE)
![支持平台](https://img.shields.io/badge/platforms-macOS%20%7C%20Linux%20%7C%20Windows-blue)

> [!IMPORTANT]
> 这是 Misceo 的官方公开文档、问题追踪与版本发布仓库。产品通过 npm
> 分发预编译二进制文件，本仓库不包含源代码。

**降低 AI Agent 成本，同时不破坏对话和工具调用闭环。**

Misceo 是一个在本地运行、兼容 Anthropic API 的智能网关。它把符合条件的
请求交给低成本模型，检查完整候选答案，并在策略要求时升级到更强模型。

与只处理单次请求的 Router 不同，Misceo 还保护 Agent 状态，包括会话连续性、
跨模型 transcript 兼容性，以及进行中工具调用的后端归属。

## 为什么需要 Misceo

始终使用强模型很简单，但每个请求都要支付强模型成本。只使用便宜模型可以
降低支出，却无法在答案为空、格式错误或质量不足时自动恢复。

静态 Router 在生成前做决定。Misceo 还可以在首个完整候选答案产生后检查它，
再决定客户端最终收到哪个答案。

| 策略 | 决策时机 | 取舍 |
|---|---|---|
| 只用强模型 | 生成前 | 质量策略一致；所有请求都承担强模型成本。 |
| 只用低成本模型 | 生成前 | 路由开销最低；没有自动恢复能力。 |
| 静态 Router | 生成前 | 可以利用请求元数据，但无法检查实际生成结果。 |
| Misceo | 首次尝试前后 | 接受通过检查的候选答案，或交给强模型重新生成。 |

Misceo 不会让便宜模型变得等同于强模型。它把成本与质量之间的策略变成明确、
可观察且可以针对本地环境调整的配置。

## 一次请求如何流转

```mermaid
flowchart LR
    A["兼容 Anthropic 的客户端"] --> B["Misceo 本地网关"]
    B --> C{"受保护路由？"}
    C -->|"是"| S["强模型后端"]
    C -->|"否"| L["低成本首次尝试"]
    L --> G{"结构检查"}
    G -->|"失败"| S
    G -->|"通过"| J{"评审策略"}
    J -->|"接受或跳过"| R["返回候选答案"]
    J -->|"拒绝或故障关闭"| S
    S --> R2["返回重新生成的答案"]
    B --> O["本地历史与管理界面"]
```

1. 显式覆盖、进行中的工具调用、有效固定和匹配规则先于 cascade 执行。
2. 其余符合条件的流量首先进入配置的低成本后端。
3. 结构检查会拒绝上游故障、空输出和格式错误的工具调用。
4. 根据所选模式，可选评审模型会结合最近一次用户请求为可见答案评分。
5. 通过的候选答案直接返回；被拒绝的候选答案会被丢弃，并由强模型重新生成。
6. 发生升级后，会话会在可配置数量的新请求中继续使用强模型。

决策优先级、会话身份、工具调用保护和不同模式的故障行为，请阅读
[路由与会话接管](docs/routing-and-handoff.zh-CN.md)。

## 面向 Agent 的安全路由

### 会话连续性

当客户端提供结构化会话身份时，Misceo 会据此归组请求。同一次启动中的
bootstrap、标题生成和可见请求不会被错误拆成不同会话。

### 跨模型接管

在模型家族边界，Misceo 会处理服务商特有的思考签名、缓存标记、模型名称和
消息约束，同时保留原始本地审计记录。

### 工具调用闭环归属

一个模型开启工具调用闭环后，对应后端会保持归属直到闭环完成。Misceo 不会在
一次 `tool_use` / `tool_result` 交换尚未结束时把它切换到其他模型家族。

### 首个可见回答保护

对于符合条件的结构化会话，已知启动请求会与用户的首个可见请求区分。首个
可见回答由强模型完成，之后的请求再进入正常路由。

## 数据会去哪里

代理、内嵌管理界面、配置和流量日志在本地运行。但本地不等于离线：推理请求
仍会发送给路由策略选择的模型服务商。

符合 cascade 条件时，第一个服务商会收到请求。如果候选答案被拒绝，升级服务商
也会收到请求。配置评审后，评审服务商会收到截断后的最近用户请求、可见候选答案
和工具名称。

处理敏感提示词或把监听端口暴露到 loopback 之外前，请先阅读
[隐私与数据](docs/privacy-and-data.zh-CN.md)。

## 核心能力

- 使用一个兼容 Anthropic 的入口连接 Claude、GLM 和自定义后端。
- 提供 `quality-first`、`balanced`、`savings-first` 三种明确策略。
- 结构检查加可选 LLM 评审模型。
- 具备会话意识的跨模型接管和工具调用闭环保护。
- 内嵌管理界面，提供实时流量、历史、成本和删除能力。
- 可观察实际服务后端、评审结果、延迟、用量和路由原因。
- 支持通过 CLI 或管理界面手动切换后端。

## 运行要求

- 使用 Node.js 18 或更高版本和 npm 完成安装并运行 npm launcher。
- 为启用的后端准备服务商凭据。
- 不需要单独安装 Bun、Docker 或管理界面。

当前已发布的平台包包括：

| 操作系统 | 架构 |
|---|---|
| macOS | arm64、x64 |
| Linux | glibc arm64、glibc x64 |
| Windows | x64 |

客户端与平台边界请阅读[兼容性](docs/compatibility.zh-CN.md)。

## 5 分钟启动

安装 CLI：

```bash
npm install --global @misceo/cli
```

不要使用 `--omit=optional`。对应平台的可执行文件通过 optional package 分发。

创建私有配置：

```bash
mkdir my-misceo
cd my-misceo
misceo init --mode balanced
```

在 `.env` 中添加实际使用的服务商凭据：

```dotenv
ANTHROPIC_API_KEY=your-anthropic-key
ZAI_API_KEY=your-zai-key
```

检查并启动：

```bash
misceo doctor
misceo start
```

`doctor` 只进行静态检查。它不会连接服务商、验证实际凭据或证明模型可用。

在 macOS 或 Linux 上连接 Claude Code：

```bash
ANTHROPIC_BASE_URL=http://127.0.0.1:4141 \
ANTHROPIC_AUTH_TOKEN=misceo \
claude
```

Windows PowerShell 和完整验证流程请阅读[快速开始](docs/getting-started.zh-CN.md)。

默认本地地址：

- 代理：`http://127.0.0.1:4141`
- 管理界面：`http://127.0.0.1:5141`

## 用 60 秒验证路由

在 Claude Code 中发送一条正常请求，再发送第二条较小请求。对于符合条件的结构化
会话，首个可见回答受到保护，后续请求可以进入 cascade。

打开管理界面的 **Live traffic**，确认实际服务后端、路由或 cascade 说明、状态、
延迟，以及评审模型运行时产生的分数。

在另一个终端运行：

```bash
curl http://127.0.0.1:4141/healthz
misceo status
```

健康响应、流量记录和 `misceo status` 中的会话共同证明客户端正在使用 Misceo，
而不是绕过它直接访问模型服务商。

## 路由模式

| 模式 | 评审行为 | 评审不可用时 |
|---|---|---|
| `quality-first` | 必须配置 | 升级到强模型后端。 |
| `balanced` | 配置后使用 | 采用结构检查通过的低成本答案。这是默认模式。 |
| `savings-first` | 跳过 | 不调用评审模型，直接以结构检查结果继续。 |

初始化时选择模式：

```bash
misceo init --mode quality-first
misceo init --mode balanced
misceo init --mode savings-first
```

## 管理界面

管理界面内嵌在安装后的可执行文件中，提供：

- 实时路由状态、会话、手动切换和固定状态；
- 请求、响应、评审、状态和延迟详情；
- 带字段说明的 token 和成本数据；
- 可搜索、可翻页的会话历史；
- 删除单个会话或全部历史的能力。

管理界面没有用户登录功能。除非前方已经配置可信认证和网络控制，否则应始终
监听 loopback。

监听参数和数据控制请阅读[管理界面](docs/dashboard.zh-CN.md)。

## 证据与限制

Misceo 不公开宣称普遍适用的节省或质量百分比。结果会受到任务、模型、服务商、
价格、区域和采样行为影响。

公开 benchmark 规范要求在同一份版本化任务集上比较四种策略：

1. `strong-only`
2. `cheap-only`
3. `cheap-first + structural gate`
4. `cheap-first + judge`

报告必须包含任务成功率、质量损失、成本、延迟、升级率、评审误判率和会话接管
保持率。只有任务集与原始报告可以同时公开时，才会发布对应结果。

具体规则请阅读[Benchmark 方法](docs/benchmark.zh-CN.md)。

## CLI 快速索引

| 命令 | 用途 |
|---|---|
| `misceo init` | 创建私有的起始 `.env`。 |
| `misceo doctor` | 静态检查配置。 |
| `misceo start` | 启动代理和内嵌管理界面。 |
| `misceo status` | 查看当前路由与会话状态。 |
| `misceo handoff BACKEND` | 切换活动后端。 |
| `misceo cost` | 报告 token 成本和可计算的节省。 |
| `misceo audit` | 显式执行会产生费用的兼容性探测。 |
| `misceo logs` | 清理、重建索引或删除本地历史。 |

完整参数和配置示例请阅读[快速开始](docs/getting-started.zh-CN.md)和
[配置](docs/configuration.zh-CN.md)。

## 文档

| 文档 | 用途 |
|---|---|
| [快速开始](docs/getting-started.zh-CN.md) | 安装、配置、连接、验证、升级与卸载。 |
| [路由与会话接管](docs/routing-and-handoff.zh-CN.md) | Cascade、会话、评审和工具调用闭环。 |
| [配置](docs/configuration.zh-CN.md) | 环境变量、端点、价格和监听地址。 |
| [兼容性](docs/compatibility.zh-CN.md) | 支持平台、客户端和协议边界。 |
| [管理界面](docs/dashboard.zh-CN.md) | 历史、成本字段、删除与暴露安全。 |
| [隐私与数据](docs/privacy-and-data.zh-CN.md) | 服务商数据流、本地日志、保留与删除。 |
| [故障排查](docs/troubleshooting.zh-CN.md) | 常见安装、端点、端口和历史问题。 |
| [Benchmark 方法](docs/benchmark.zh-CN.md) | 可复现规则、指标和结论边界。 |

## 源码、许可证与支持

本仓库不包含 Misceo 源代码。已发布二进制文件采用
[Functional Source License 1.1 与 Apache 2.0 Future License](LICENSE)。
重新分发或用于竞争性用途前，请先审阅许可证。

可复现的缺陷与文档问题请提交到
[GitHub Issues](https://github.com/MaySudo/Misceo/issues)。提交前请阅读
[SUPPORT.md](SUPPORT.md)。安全漏洞必须按照 [SECURITY.md](SECURITY.md)
中的方式私下报告。

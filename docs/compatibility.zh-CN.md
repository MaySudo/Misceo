# 兼容性

[English](compatibility.md) · [返回 README](../README.zh-CN.md)

兼容性包含三个独立层面：npm 平台包、面向客户端的 Anthropic Messages API，
以及配置的模型服务商端点。

## 已发布平台包

| 操作系统 | 架构 | 包 |
|---|---|---|
| macOS | arm64 | `@misceo/darwin-arm64` |
| macOS | x64 | `@misceo/darwin-x64` |
| Linux glibc | arm64 | `@misceo/linux-arm64-gnu` |
| Linux glibc | x64 | `@misceo/linux-x64-gnu` |
| Windows | x64 | `@misceo/win32-x64` |

顶层 launcher 需要 Node.js 18 或更高版本和 npm。Bun 已经嵌入平台可执行文件，
不需要单独安装。

Linux musl、Windows arm64 和其他未列出的目标暂时没有已发布平台包。

## 客户端兼容性

| 客户端类型 | 状态 | 边界 |
|---|---|---|
| Claude Code | 已提供正式连接方式 | 配置 `ANTHROPIC_BASE_URL` 与 `ANTHROPIC_AUTH_TOKEN`。 |
| Anthropic SDK 客户端 | 协议兼容 | 把 Messages API base URL 指向 Misceo，并测试实际需要的能力。 |
| 自定义 Anthropic Messages 客户端 | 协议兼容 | 需要使用受支持的 `/v1/*` 行为；会话连续性依赖稳定 metadata。 |
| Cursor | 不做普遍兼容承诺 | 取决于具体版本是否允许配置兼容的 Anthropic 自定义端点。 |
| 只支持 OpenAI 的客户端 | 不能直接连接 | OpenAI 兼容位于后端侧，不是面向客户端的入口。 |

“协议兼容”不保证每一种客户端扩展都可用。提交兼容性反馈时必须说明准确版本。

## 后端协议

Misceo 接收兼容 Anthropic 的客户端流量。后端可以使用：

- Anthropic Messages 协议；或
- 通过 Misceo 转换路径接入 OpenAI 兼容 Chat Completions。

服务商特有能力可能不同。思考块、用量字段、模型标识、错误响应和流式帧不一定
能够一一映射。

## 会话行为

最可靠的会话身份来自客户端提供的结构化 metadata。缺少它时会使用备用会话归组，
可能无法获得完全相同的 bootstrap 和首个可见回答保护行为。

无论后续路由如何变化，进行中的工具闭环都会保持在开启它的后端。

## 报告兼容性结果

请使用兼容性 Issue 模板，并提供：

- Misceo 版本；
- 客户端名称和版本；
- 操作系统与架构；
- 后端协议和脱敏后的端点形态；
- 是否测试流式输出、工具调用、会话连续性和模型接管；
- 脱敏后的复现步骤和实际结果。

禁止附加凭据或原始私有提示词。

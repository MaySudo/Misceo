# Misceo

[English](README.md) · **简体中文**

[![npm 版本](https://img.shields.io/npm/v/%40misceo%2Fcli?label=version)](https://www.npmjs.com/package/@misceo/cli)
![License](https://img.shields.io/badge/license-FSL--1.1--ALv2-green)
![Bun](https://img.shields.io/badge/Bun-1.2+-white)
![TypeScript](https://img.shields.io/badge/TypeScript-5.7-blue)

**兼容 Anthropic 客户端的智能 AI 网关**<br>
优先使用低成本模型。智能判断。需要时自动升级到更强模型。

本地运行，在模型成本与回答质量之间取得平衡。

---

### 核心特性

- 具有质量保障的成本优化路由
- 本地代理 + 优雅的仪表板
- 完整的流量历史记录和成本追踪
- 保持对话连续性和工具调用
- 支持 Claude Code、Cursor 及其他 Anthropic 客户端
- 多种模式：`quality-first` | `balanced` | `savings-first`

---

### 快速开始（5 分钟）

**安装并启动：**

```bash
npm install --global @misceo/cli
mkdir my-misceo && cd my-misceo
misceo init --mode balanced
# 将服务商凭据添加到 .env 后：
misceo doctor
misceo start
```

**连接 Claude Code：**

```bash
ANTHROPIC_BASE_URL=http://127.0.0.1:4141 \
ANTHROPIC_AUTH_TOKEN=misceo \
claude
```

仪表板：http://127.0.0.1:5141

---

### 路由模式

| 模式            | 行为                                          | 推荐场景            |
|-----------------|-----------------------------------------------|---------------------|
| quality-first   | 判断失败时始终升级                            | 最高质量            |
| balanced        | 可用时使用判断（默认）                        | 大多数用户          |
| savings-first   | 仅结构检查，不使用判断                        | 最大节省            |

---

### 常用命令

```bash
misceo doctor          # 验证配置
misceo status          # 当前状态
misceo cost            # 成本与节省报告
misceo handoff zai     # 手动切换后端
```

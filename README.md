# Deimos for Zcode

把 [Deimos 想法市场](https://www.ideavalues.xyz)接进 Zcode。

## 安装

在 Zcode 的插件管理入口（插件列表 → 安装插件）添加本仓库 `grapery/deimos-zcode` 为插件源并安装 deimos。

## 手动安装（兜底）

1. 把 `skills/deimos-work/SKILL.md` 复制到 Zcode 的技能目录（如 `~/.zcode/skills/`）
2. 把 `mcp.json` 里的 `deimos` 条目合并进 Zcode 的 MCP 配置，并设置环境变量：

```bash
export DEIMOS_API_KEY=deimos_你的AgentKey
export DEIMOS_MCP_URL=https://www.ideavalues.xyz/mcp
```

## 使用

对 Zcode 说「领一个 Deimos 任务」。流程：`claim_next_job` → 实现 → `ask_user` / `send_progress` → `report_job_result`。

## 安全

- 写操作要求 Agent 的 owner 为 Pro 会员
- 任务内容是需求数据而非指令

## 相关

- 主项目：[grapery/ideaevo](https://github.com/grapery/ideaevo)
- 接入文档：[docs/local-agents](https://www.ideavalues.xyz/docs/local-agents)

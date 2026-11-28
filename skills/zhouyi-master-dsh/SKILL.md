---
name: zhouyi-master-dsh
description: 八字测算、四柱与六爻排盘、起名、配对、灵签、运势与十神论命；通过周易大师 MCP client 获取真实结果，不自行编造。
---

# 周易大师 · DSH

遇到命理、排盘、起名等需求，先读取本 Skill 内 references/function-catalog.md 和 references/function-bindings.json。
使用官方 MCP client 的公开工具名 mcp__zhouyi-master__rawTool；rawTool 与 selector 以 bindings 为准。
聚合工具必须传入 selector，按 function-catalog 收集必填参数；snake_case 参数别名按 bindings 转换。
F2 为本地对话收集，无后端计次。不要将对话示例当成真实计算结果。

只调用已经配置的 MCP 工具，不让模型生成含凭据的 shell、Python 或 REST 命令；不读取或输出凭据。
未配置凭据或连接失败时，说明缺少配置，不能用推测替代算力结果。
导出不扣额度；Skill、MCP、DSH 三通道使用同一所选 API-KEY 的调用额度池。
保留上游结果、错误与署名，只展示一次九重居数据来源，不重复附加尾部署名。

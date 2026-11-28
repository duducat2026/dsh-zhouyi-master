# 周易大师 DSH bundle

本包为 npm tarball，归档根为 package/，版本 1.1.0，模式 marketplace。
用户可自行选择目标 profile 执行：

    dsh plugin --profile my-profile add /absolute/path/zhouyi-dsh-private.tgz

将命令中的绝对路径替换为实际下载文件路径；也可在 DSH plugin manager 中选择 tarball 绝对路径或宿主支持的 URL。该操作由用户执行，开放平台不会自动安装或发布。
npm 包名为 dsh-zhouyi-master，Skill 名为 zhouyi-master-dsh。这是能力 bundle，不是完整 DSH；宿主需已有 tools、skills 等基础服务。
安装前必须使用 DSH 0.2.2-rc.5 与 Node.js >=24.9.0，宿主的 DSH peer 依赖需统一为 0.2.2-rc.5。
官方 MCP client 与 skill-filesystem 依赖精确固定到 npm 已发布的 0.2.2-rc.5；engines.dsh 与 manifest 的 dshRuntimeRange 均精确声明 0.2.2-rc.5，不支持缺少凭据展开和启动/关闭超时能力的 rc.1。
这是运行时兼容要求，不改变本 bundle 的独立产物版本；实际安装后仍需核验插件激活、凭据配置与远程连接。

公开包不包含账户材料；在宿主 credentials 服务配置 ZHOUYI_API_KEY，MCP client 在运行时解析凭据引用。

Skill 调用使用 mcp__zhouyi-master__rawTool，详见 skills/zhouyi-master-dsh/references/ 下的 function-catalog.md 与 function-bindings.json。
serverName 固定为 zhouyi-master，同一 profile 只安装一份同名租户 bundle；filesystem provider 使用独立名称且不扫描默认根。
ZHOUYI_API_KEY 只保存周易服务 key，不能混用模型服务的 DEEPSEEK_API_KEY。共享 Host 的 SaaS 多租户需独立进程或凭证域，本包不提供宿主多租户隔离。
首期 DSH 调用来源按 MCP 统计。远程结果不提供 HTML 文件下载，服务端文件路径不是用户本地文件。
远程 MCP 请求有显式工具、启动与关闭超时，并有限次重连。密钥重置/删除后旧私有包失效。
导出不扣额度；三类产物的实际调用按所选同一 API-KEY 合池，不会生成新的凭据或额度。
manifest 不包含账户信息；使用前请核对下载与依赖来源。MIT 许可证不授予共享凭据的权利。

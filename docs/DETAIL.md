# 吃白饭桌宠桥

把桌宠接到当前 DSH 实例：桌宠发 HTTP 请求，Host 插件在本进程里开一个受限 Agent，回复通过 SSE 流回桌宠。

## 提供什么

- `GET /pet/v1/health`：健康检查。
- `POST /pet/v1/chat`：聊天；请求体 `{ "message": "...", "persona": "..." }`，返回 SSE，事件为 `start` / `delta` / `done` / `error`。
- `POST /pet/v1/analyze`：把页面和候选交给 DSH 分析；请求体 `{ "persona": "...", "profile": {...}, "page": {...}, "candidates": [...] }`，返回 `{ ok, text, analysis }`。

所有请求都要带 `Authorization: Bearer <token>`；浏览器带 `Origin` 的请求会被拒绝。

## 发现文件

插件启动后把地址和 token 写到：

```text
%LOCALAPPDATA%\ChiBaifan\dsh-bridge.json
```

桌宠读这个文件连接；DSH 退出时插件会删除自己写的文件。

## 人格

请求里的 `persona` 是完整的自定义人格文本；插件只在**新建 Agent** 时使用它，所以修改人格会切换到一个新的会话 id（后缀是人格哈希），旧聊天记录仍留在 DSH 里。

## 工作区

聊天和分析会话使用固定目录：

```text
%USERPROFILE%\Documents\吃白饭
```

插件启动时创建这个目录，并在 DSH 工作区列表里登记为「吃白饭」；新会话会挂到这个工作区下，不再落到 `_no-cwd`。已有旧会话（`-ws` 之前的 id）不会迁移，仍留在未分组里。工作区路径可以在插件配置里用 `workspace` 覆盖。

## 工具限制

每个桌宠 Agent 只允许 `web_search` / `web_fetch` / `skill`，其余工具由 Agent 作用域的 guard 拒绝。聊天和页面分析各用一个独立会话，不污染用户自己的会话。

## 限制

- 必须保持 DSH 运行；DSH 不在时桌宠回退到本地规则。
- 模型、额度、登录态都跟随当前 DSH profile；分析结果仍需用户自己核对。
- 这是本地桥，不监听公网地址；不要把发现文件或 token 发给别人。
- 依赖 DSH 0.2.x 的 Host 插件接口；升级 DSH 后需要重新验证。

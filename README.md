# dsh-url-router-web

> 仓库：<https://github.com/DDDMUC/dsh-url-router-web> · npm：[`dsh-url-router-web`](https://www.npmjs.com/package/dsh-url-router-web)

**DSH 地址栏路由插件的 Web 浏览器版。** 专为浏览器标签页场景设计：不画顶部假地址栏，默认零界面遮挡直接同步浏览器原生地址栏；同时可在设置页按需启用 `Ctrl+K` 快捷跳转面板。

## 安装

```sh
dsh plugin install dsh-url-router-web
# 或者在本仓目录里：
dsh plugin install .
```

> 不要在同一个 profile 中与 `dsh-url-router` 或 `dsh-url-router-win` 同时启用。

## 核心能力
- **缩短的链接格式**：`#/workspace/<工作区名>/<sessionId>/turn/<n>`（同时向下兼容旧的 `/session/<sessionId>` 链接）。
- **子代理名称与工作区识别**：从 `catalog` 与 `subagentCatalog` 自动补出子代理所属工作区与名称，在列表中显示为 `<子代理名/label>（子代理 · <父会话名>）`，URL 上同步标注父会话与子代理名称。
- **全界面路由与原生地址栏同步**：支持会话、面板、插件/组件页、任务看板、设置、轮次、轨迹行、视图、右栏与子代理路由。
- **侧栏真链接与右键复制**：会话行左键当前页跳转，中键 / Ctrl 点击新标签页打开，右键菜单「复制链接」复制带完整 `origin + pathname + ?token` 的 URL。
- **设置页可选「快捷跳转面板（Ctrl+K）」（无需刷新即时生效）**：
  - **关（默认）**：仅使用浏览器原生地址栏与书签，零界面注入与遮挡。
  - **开**：不画假地址栏，仅提供一个可通过 `Ctrl+K` / `Cmd+K` 或右下角胶囊唤起的居中快捷跳转面板，支持 6 色类型标签、置顶「已固定」分组、搜「界面上的字」与「第 N 轮」。

## 许可

MIT。

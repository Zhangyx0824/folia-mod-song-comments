# 提交记录与剩下的动作（v1.2.0）

## 1. 模组更新（folium-compound）· 已提交

- issue：<https://github.com/chthollyphile/folium-compound/issues/242>
- 内容：模组 id `song-comments`、版本 `v1.2.0`、渠道 / 分类「保持不变」、确认项已勾选
- CI（`submission-check.yml`）**格式检查已通过**：1.1.1 → 1.2.0，签名摘要 `sha256:f319796d…`，4 个文件（LICENSE / client.mjs / mod.json / preview.jpg）
- 下一步：等维护者审查，通过后在本 issue 评论 `/sign 162449972f98`
- 正文见 `UPDATE-BODY.md`（不进 URL：带 changes 的链接有一万四千多字符，浏览器和表单都会截断）

需要重开时用这个预填链接（只带 template / title / mod-id / ref）：

https://github.com/chthollyphile/folium-compound/issues/new?template=mod-update.yml&title=%5B%E6%A8%A1%E7%BB%84%E6%9B%B4%E6%96%B0%5D%20%E6%AD%8C%E6%9B%B2%E8%AF%84%E8%AE%BA%20song-comments&mod-id=song-comments&ref=v1.2.0

> 表单里 **渠道 = 保持不变**、**分类 = 保持不变** 要手动选：URL 带参数时，没写进 URL 的下拉框会被清成「无」。

## 2. 上游 feature request（folia-major）· 不提

**决定（2026-11-30）**：不提。页签图标已经在模组内部解决（styles 注册表注入一条作用域限死在本模组
页签按钮的 CSS，mask 图标 + currentColor）。功能上不缺什么，没必要为了写法更干净去推上游改 API。

出现下面任一情况再回来提：想给页签换多色图标（mask 只能单色）；图标尺寸 / 留白跟宿主固定死的
不一致、CSS 兜不住；宿主改了页签按钮 DOM 标记（补丁依赖
`[data-ponder-panel-tab-button*="song-comments"]`）导致失效。

草稿正文见 `FEATURE-REQUEST.md`（不再打印长 URL，`featureUrl` 只保留在脚本里备查）。

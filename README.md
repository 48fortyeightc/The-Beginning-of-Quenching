# 打铁花 · IRON FLOWERS

面向 PC 展陈的网页项目，围绕“真实感与仪式感”呈现打铁花的历史、匠人谱系与互动体验。

## 页面说明
- `index.html`：交互体验首页（火花氛围 + 入口）
- `guide.html`：全屏导览页（统一导航 + 快速入口）
- `history.html`：工艺流程（分阶段呈现真实技艺）
- `craftsmen.html`：匠人铁花树（谱系节点 + 信息卡）
- `open.html`：开放场景（击打交互 + 生成作品 Seed + 导出海报）
- `share.html`：分享联动（二维码 + 手机互动入口）
- `site.css`：全站基础视觉与导航样式

## 运行方式
直接双击打开 `index.html` 或 `guide.html` 访问主入口。

## 分享与手机互动
1. 打开 `share.html`，生成 Seed 与二维码。
2. 手机扫码后进入 `open.html` 的移动模式，倾斜手机即可控制火花风向。

`open.html` 支持如下参数：
- `seed`：作品种子，例如 `open.html?seed=AB12CD`
- `palette`：色调 `classic | ember | white`
- `mobile`：移动模式 `1` 或 `0`

二维码生成使用公共接口：
`https://api.qrserver.com/v1/create-qr-code/`

## 下一步建议
- 在 `open.html` 中加入更复杂的物理、音效与多阶段特效。
- 将匠人数据替换为真实人物素材与故事内容。
- 引入 WebSocket 做 PC 与手机的实时联动。


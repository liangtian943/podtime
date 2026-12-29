<div align="center">

# 🎧 PodTime · 耳机时光

**耳机是我的第二个心脏。**
**Headphones: my second heart.**

一个安静记录耳机聆听时长的小工具 — 记下、看趋势、带走自己的数据。
A quiet log of your headphone listening time: record it, see the trend, take your data with you.

`单文件 HTML` · `无后端` · `移动端友好` · `localStorage + JSON` · `中英双语`

</div>

---

## 功能一览 / At a glance

| | 功能 Feature | 说明 Details |
|---|---|---|
| ✍️ | **快速记录** Quick logging | 快捷时长（15m–2h）或自定义分钟，5 种场景：音乐 / 学习 / 播客 / 通话 / 通勤，可补记往日。Preset or custom minutes, 5 scenes (music / study / podcast / call / commute), back-dating supported. |
| 📌 | **核心统计** Core stats | 累计聆听、今日时长、连续天数，一眼看清。Total, today, and day streak at a glance. |
| 📊 | **聆听图表** Charts | 本周 / 近 30 天柱状图，今天是金色。Weekly and 30-day bar charts, today in gold. |
| 📈 | **趋势分析** Trends | 本周与本月和上一周期同期环比（百分比 + 差值）、近 30 天日均与峰值日、场景占比条。Week/month vs. the same span last period, 30-day daily average and peak day, scene-share bars. |
| 📅 | **最佳聆听日** Top days | 单日时长最高的 7 天，日期与时长并列。Your 7 longest listening days, with dates. |
| 💾 | **JSON 导入导出** Import / export | 一键导出全部记录为 JSON 备份；导入时自动合并、跳过重复，旧版数据也能读。Export everything as JSON; imports merge and skip duplicates, older exports included. |
| 🌐 | **中英双语** ZH / EN | 右上角一键切换，语言偏好会被记住。One-tap toggle, remembered. |
| 👀 | **示例数据** Demo data | 还没记录？一键填入两周示例，先看看效果。One tap loads two weeks of demo data. |

## 使用 / Usage

直接用浏览器打开 `index.html` 即可，无需安装、无需联网。手机上打开同样好用，也可以「添加到主屏幕」当 App 用。

Just open `index.html` in any browser — no install, no network needed. Works well on mobile; add it to your home screen to use it like an app.

## 数据与隐私 / Data & Privacy

所有记录只保存在你浏览器的 `localStorage`（键名 `podtime_v3`；若有旧版 `podtime_v2` 数据会自动带过来），不上传任何服务器，没有账号、没有追踪。换设备或清浏览器前，先用「导出 JSON」备份，之后在新设备「导入 JSON」即可恢复；页面里也有「清空全部」按钮。

Everything is stored only in your browser's `localStorage` (key `podtime_v3`; existing `podtime_v2` data is carried over automatically). No server, no account, no tracking. Before switching devices or clearing your browser, export a JSON backup and import it on the new device. An in-page "Clear all" button removes everything.

## 技术 / Tech

单文件 HTML + CSS + 原生 JavaScript，零依赖、零构建。图表与占比条用纯 CSS 绘制，趋势计算与 JSON 导入导出全在前端完成。

Single-file HTML + CSS + vanilla JS. Zero dependencies, zero build step. Charts and share bars are pure CSS; trend math and JSON import/export run entirely client-side.

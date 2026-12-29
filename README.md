# 🎧 PodTime · 耳机时光

记录你的耳机使用时长，把聆听变成一场有成就感的小游戏。
Track your headphone listening time and turn it into a rewarding little game.

![single file](https://img.shields.io/badge/single--file-HTML-orange) ![no backend](https://img.shields.io/badge/backend-none-green) ![mobile](https://img.shields.io/badge/mobile-friendly-blue)

## 玩法 / Features

- **快速记录** — 快捷时长按钮（15m–2h）或自定义分钟数，5 种场景：音乐 / 学习 / 播客 / 通话 / 游戏，可补记往日。
  Quick logging with preset durations or custom minutes, 5 scenes (music / study / podcast / call / game), back-dating supported.
- **等级系统** — 累计聆听从「初听者」一路升到「耳机之王」，进度条实时更新。
  Level up from *New Listener* to *Headphone Royalty* as your total grows.
- **🎖️ 成就徽章（14 枚）** — 累计时长、连续天数、单日马拉松、夜猫子、晨光聆听、全场景玩家……解锁时有弹窗动画 + 五彩纸屑 + 震动反馈。
  14 badges (total hours, streaks, marathon day, night owl, early bird, scene explorer…) with an unlock animation, confetti and haptics.
- **🏆 周挑战** — 自选周目标（3h / 5h / 8h / 12h），圆环进度实时推进，达标解锁专属徽章。
  Pick a weekly goal (3h / 5h / 8h / 12h), watch the progress ring fill, earn the challenge badge.
- **📊 排行榜式图表** — 本周 / 近 30 天柱状图（今天是金色），外加「最佳聆听日排行榜」🥇🥈🥉。
  Weekly / 30-day bar charts (today in gold) plus a top-listening-days leaderboard.
- **中英双语** — 右上角一键切换，语言偏好会被记住。One-tap ZH/EN toggle, remembered.
- **示例数据** — 还没记录？一键填入两周示例，先看看效果。One tap loads two weeks of demo data.

## 使用 / Usage

直接用浏览器打开 `index.html` 即可，无需安装、无需联网。手机上打开同样好用，也可以「添加到主屏幕」当 App 用。

Just open `index.html` in any browser — no install, no network needed. Works great on mobile; add it to your home screen to use it like an app.

## 数据与隐私 / Data & Privacy

所有记录只保存在你浏览器的 `localStorage`（键名 `podtime_v2`），不上传任何服务器，没有账号、没有追踪。清空浏览器数据即删除全部记录；页面里也有「清空全部」按钮。

Everything is stored only in your browser's `localStorage` (key `podtime_v2`). No server, no account, no tracking. Clearing browser data — or the in-page "Clear all" button — removes it all.

## 技术 / Tech

单文件 HTML + CSS + 原生 JavaScript，零依赖、零构建。图表用纯 CSS 柱子绘制，徽章与挑战逻辑全在前端。

Single-file HTML + CSS + vanilla JS. Zero dependencies, zero build step. Charts are pure CSS bars; badges and challenges run entirely client-side.

# 给 Codex 的说明

你负责制作 `shots.md` 中“负责”一栏为 Codex 的图片和动画。

## 开始和交付

1. 拉取最新的 `main`，新建分支 `codex/<素材编号>`，例如 `codex/T01`。
2. 只制作被分配的素材，文件名和路径必须与 `shots.md` 完全一致。
3. 只修改 `assets/`（`assets/refs/` 除外）和 `scenes/`。不要修改 `film.html`、`script.md`、`shots.md` 或 `review.md`。
4. 完成后提交并推送分支，不要直接推送到 `main`。
5. 回复中列出完成的文件、实际尺寸，以及未完成或不确定的地方。

需求不清楚时先提问，不要猜。`review.md` 中退回的素材按意见修改后，推送到同一个分支。

## 图片

- 使用 PNG、JPG 或 WebP，尺寸不小于 `shots.md` 的要求，比例一致。
- 生成的图片要复制到指定路径，不要只留在 Codex 自己的目录里。
- 除非分镜要求，图片中不要出现文字。文字在动画或合成时添加，方便修改。

## 动画

动画是 OpenFilm 页面，不是 MP4。以 `scenes/_example.html` 为起点：

- 页面设置 `window.film = { duration, ready, frame(t) }`，`t` 的单位是秒。
- 同一个 `t` 必须画出同一个画面。每次都重画整个画面，不要在调用之间累加数值，也不要用定时器推进动画。
- 使用 GSAP 时用 `fromTo` 写明起止值，并用 `timeline.seek(t)` 控制。
- 有 `window.filmHost` 时，页面不能自己播放。
- 按窗口大小排版，不要写死 1920×1080。
- 图片、字体和脚本放在项目内，用相对路径引用，并在 `ready` 中等待加载完成。
- 重要文字用普通 HTML 元素并设置 `id`，方便以后在 OpenFilm 中修改。

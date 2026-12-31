# my-video

Claude 和 Codex 分工制作视频的项目。

| 电脑 | 智能体 | 负责 |
|---|---|---|
| A（主机） | Claude | 分析素材、脚本、分镜、合成、检查 |
| B（素材机） | Codex | 图片、动画 |

## 文件

| 路径 | 内容 | 谁来修改 |
|---|---|---|
| `script.md` | 脚本 | Claude |
| `shots.md` | 分镜和素材需求 | Claude |
| `review.md` | 素材验收和成片检查意见 | Claude |
| `assets/refs/` | 给 Codex 的参考截图 | Claude |
| `assets/` | 生成的图片 | Codex |
| `scenes/` | OpenFilm 动画页面 | Codex |
| `film.html` | 影片时间线，合成时创建 | 只有 Claude |
| `source/` | 原视频，只在 A 上，不上传 | 只读 |
| `output/` | 导出的视频，不上传 | Claude |

## 流程

1. Claude 看 `source/` 里的原视频，写 `script.md` 和 `shots.md`。
2. **你确认分镜**，然后推送到 `main`。
3. Codex 拉取 `main`，在 `codex/` 开头的分支上制作素材并推送。
4. Claude 验收，结果写进 `review.md`。合格的合并到 `main`，不合格的退回 Codex。
5. Claude 用 OpenFilm 合成 `film.html`，导出到 `output/`。
6. 新的 Claude 会话检查成片，意见写进 `review.md`。
7. **你定稿。**

正式开始前，先完成 `shots.md` 里的 T01 和 T02 两个测试任务。

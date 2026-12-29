# 黑胶资料包（2026-12-01）

网站构建时取用。

- `find-20261201.tar.00` 到 `.09`：一个 tar 切成的 10 段，按顺序接起来用，整包的 sha256 在代码仓库的 `tools/find.json` 里。
- `songs-20261201.tar`：按曲名搜的索引，157 万首歌，每首记着收它的最热门的那张唱片。
- `codes-20261201.tar`：按唱片编号（SHVL 804）找的索引，366 万条，每条记着是哪张专辑。
- `labels-20261201-3.tar`：按厂牌（Blue Note、ECM）列唱片的索引，5 万家，每家最热门的 480 张。
- `styles-20261201.tar`：按风格（City Pop、Shoegaze）列唱片的索引，706 种，每种最热门的 480 张；还有 89 万张专辑各是什么风格。
- `bars-20261201.tar`：按封底条码找的索引，82 万条，每条记着是哪张专辑的第几个版本。
- `videos-20261201.tar.00`、`.01`：整首视频的配法改进以后的补丁，只有切片的最后四列（YouTube 视频编号、秒数和每首用哪一个），构建时合进上面的切片。
- `notes-20261201-2.tar`：备注的补丁，26.9 万个版本。备注里写明、格式里没写的几样，各收成几个字：折门封套（17.5 万）、装在厂牌纸袋或素纸袋里（5.8 万）、有没有侧标（1.4 万）、哪一面 33 转哪一面 45 转（1.8 万）、什么颜色的胶（5,700）、从里往外放（822）。构建时合进上面的切片。
- 内容：Discogs 每月公开的整份数据（CC0，https://data.discogs.com/ ，2026-12-01 那期）里出过黑胶或虫胶的 4,385,244 张专辑、8,604,472 个版本和曲目，曲目对应的 YouTube 视频编号，搜索索引，对应的 MusicBrainz 编号。没有录音和封面图片。
- 做法：代码仓库的 `tools/dump/`、`tools/pack-find.mjs`、`tools/pack-songs.mjs`、`tools/pack-codes.mjs`、`tools/pack-labels.mjs`、`tools/pack-styles.mjs`、`tools/pack-bars.mjs`、`tools/pack-videos.mjs` 和 `tools/pack-notes.mjs`。

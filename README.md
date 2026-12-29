# PlaVin 的资料

[PlaVin](https://harrychenn.github.io/PlaVin/) 网站用的资料都放在这里，黑胶和 CD 都是。网站的代码在 [HarryChenn/PlaVin](https://github.com/HarryChenn/PlaVin)。

[English below](#plavin-data)

## 放在哪里

| 位置 | 内容 |
| --- | --- |
| `main` 分支 | 这份说明 |
| `discogs-20261201` 分支 | 2026-12-01 那一期资料：`vinyl/` 是黑胶，`cd/` 是 CD（还在做） |

每一期资料单独一条分支，名字里是日期。换了新的一期，旧分支就可以删掉，仓库不会一直变大。

## 资料从哪里来

Discogs 每月 1 日公开的整份数据，CC0，<https://data.discogs.com/>。从里面取出过黑胶、虫胶或 CD 的专辑，整理成网站能直接读的小文件，再做成搜索用的索引。另外配上了 MusicBrainz 编号（CC0）。

没有录音，也没有封面图片。

## 每月换新

Discogs 不让 GitHub Actions 下载这份数据，所以要在自己的电脑上，或者在 Claude Code 里做。脚本都在代码仓库的 `tools/` 里，具体命令写在 `tools/dump/get.sh` 和各个脚本开头。

1. 下载新的一期。
2. 提取、切片、做索引、打包。
3. 在这里新开一条 `discogs-日期` 分支，把包放进去。
4. 把代码仓库 `tools/find.json` 里的日期和校验和改成新的，测过以后合并，网站就换上新资料。
5. 网站上看过没问题，删掉旧分支。

---

# PlaVin data

All the data behind [PlaVin](https://harrychenn.github.io/PlaVin/), for both vinyl and CD. The website's code is in [HarryChenn/PlaVin](https://github.com/HarryChenn/PlaVin).

## Where things are

| Place | What it holds |
| --- | --- |
| `main` branch | This page |
| `discogs-20261201` branch | The 2026-12-01 edition: `vinyl/` for records, `cd/` for CDs (in progress) |

Each edition has its own branch, named by date. Once a new edition is live, the old branch can be deleted, so the repository doesn't keep growing.

## Where the data comes from

The full data dump Discogs publishes on the 1st of every month, CC0, <https://data.discogs.com/>. Albums that came out on vinyl, shellac or CD are pulled out, cut into small files the website can read directly, and indexed for search. MusicBrainz IDs (CC0) are added.

There are no recordings and no cover images here.

## Monthly update

Discogs doesn't let GitHub Actions download the dump, so this runs on your own computer or in Claude Code. The scripts are in `tools/` in the code repository. The commands are in `tools/dump/get.sh` and at the top of each script.

1. Download the new edition.
2. Extract, slice, index and pack it.
3. Add a new `discogs-<date>` branch here with the packs.
4. Update the date and checksums in `tools/find.json` in the code repository, test, and merge. The website then uses the new data.
5. Check the website, then delete the old branch.

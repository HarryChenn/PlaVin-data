# PlaVin 的资料

[PlaVin](https://harrychenn.github.io/PlaVin/) 网站用的资料都放在这里，黑胶和 CD 都是。网站的代码在 [HarryChenn/PlaVin](https://github.com/HarryChenn/PlaVin)。

[English below](#plavin-data)

## 放在哪里

| 位置 | 内容 |
| --- | --- |
| `main` 分支 | 这份说明；`cd.json` 写着现在用哪一期 CD 资料；`.github/workflows/publish.yml` 照着它发布 |
| `discogs-20261201` 分支 | 2026-12-01 那一期资料：`vinyl/` 是黑胶，`cd/` 是 CD |

一个 Pages 网站最多 1 GB，黑胶和 CD 各要将近 1 GB，所以分开放：

- **黑胶**：PlaVin 构建时来这里取包，解开放进它自己的网站。用哪一期写在代码仓库的 `tools/find.json`。
- **CD**：这个仓库自己的 Actions 解开，发布到 <https://harrychenn.github.io/PlaVin-data/>，网页直接从那里读。用哪一期写在 `cd.json`。

每一期资料单独一条分支，名字里是日期。换了新的一期，旧分支就可以删掉，仓库不会一直变大。

## 资料从哪里来

Discogs 每月 1 日公开的整份数据，CC0，<https://data.discogs.com/>。从里面取出过黑胶、虫胶或 CD 的专辑，整理成网站能直接读的小文件，再做成搜索用的索引。另外配上了 MusicBrainz 编号（CC0）。

没有录音，也没有封面图片。

## 每月换新

Discogs 不让 GitHub Actions 下载这份数据，所以要在自己的电脑上，或者在 Claude Code 里做。脚本都在代码仓库的 `tools/` 里，用法写在各个脚本开头，完整的命令在 `docs/DATA.md`。

1. 下载新的一期，提取、做索引，黑胶和 CD 各一份。
2. 在这里新开一条 `discogs-日期` 分支，黑胶的包放进 `vinyl/`，CD 的包放进 `cd/`。
3. 黑胶：把代码仓库 `tools/find.json` 里的日期和校验和改成新的，测过以后合并。
4. CD：把 `main` 分支的 `cd.json` 换成新的（`tools/ship-cd.mjs` 会写好），推送后自动发布。
5. 网站上看过没问题，删掉旧分支。

---

# PlaVin data

All the data behind [PlaVin](https://harrychenn.github.io/PlaVin/), for both vinyl and CD. The website's code is in [HarryChenn/PlaVin](https://github.com/HarryChenn/PlaVin).

## Where things are

| Place | What it holds |
| --- | --- |
| `main` branch | This page; `cd.json`, which names the CD edition in use; and `.github/workflows/publish.yml`, which publishes it |
| `discogs-20261201` branch | The 2026-12-01 edition: `vinyl/` for records, `cd/` for CDs |

A Pages site can hold at most 1 GB, and vinyl and CD need almost 1 GB each, so they are published separately:

- **Vinyl**: PlaVin fetches the packs from here when it builds, and serves them from its own site. The edition is set in `tools/find.json` in the code repository.
- **CD**: this repository's own workflow unpacks them and publishes to <https://harrychenn.github.io/PlaVin-data/>, where the web page reads them directly. The edition is set in `cd.json`.

Each edition has its own branch, named by date. Once a new edition is live, the old branch can be deleted, so the repository doesn't keep growing.

## Where the data comes from

The full data dump Discogs publishes on the 1st of every month, CC0, <https://data.discogs.com/>. Albums that came out on vinyl, shellac or CD are pulled out, cut into small files the website can read directly, and indexed for search. MusicBrainz IDs (CC0) are added.

There are no recordings and no cover images here.

## Monthly update

Discogs doesn't let GitHub Actions download the dump, so this runs on your own computer or in Claude Code. The scripts are in `tools/` in the code repository, with usage at the top of each one; the full list of commands is in `docs/DATA.md` there.

1. Download the new edition, then extract and index it, once for vinyl and once for CD.
2. Add a new `discogs-<date>` branch here, with the vinyl packs in `vinyl/` and the CD packs in `cd/`.
3. Vinyl: update the date and checksums in `tools/find.json` in the code repository, test, and merge.
4. CD: replace `cd.json` on `main` (`tools/ship-cd.mjs` writes it) and push. It publishes automatically.
5. Check the website, then delete the old branch.

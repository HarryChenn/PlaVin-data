# CD

2026-12-01 那一期。363 万张出过 CD 的专辑，546.7 万个版本。`main` 分支的 `cd.json` 写着每个包的校验和，那边的 Actions 照着它取包、解开、发布到 <https://harrychenn.github.io/PlaVin-data/>。

| 包 | 内容 |
| --- | --- |
| `index-20261201.tar.*` | 搜索索引：专辑名和艺人、曲名、目录号、条码、厂牌、风格；`catalog/` 是首页的热门名单 |
| `albums-20261201.tar.*` | 每张专辑的版本和曲目，分成 65536 片 |
| `names-20261201.tar.*` | 最后解开，盖住 `index` 里的同名文件：名单、热门名单、风格，流派和年份用的是专辑自己的（Discogs 的 masters 那份资料） |

一个文件最多 100 MB，所以切成几段，先接起来再解：

```bash
cat albums-20261201.tar.* | tar -x
```

`a/` 里的文件大多用 PlaVin 自己的压法（比 gzip 小三分之一），程序和格式说明在代码仓库的 `tools/press/cm.c` 和 `tools/press.mjs`；开头是 `1f 8b` 的是普通 gzip。

---

The 2026-12-01 edition: 3.63 million albums released on CD, in 5.467 million editions. `cd.json` on `main` lists the checksums, and the workflow there fetches, unpacks and publishes these packs.

- `index-20261201.tar.*`: search indexes for albums and artists, songs, catalog numbers, barcodes, labels and styles. `catalog/` is the popular list on the home page.
- `albums-20261201.tar.*`: editions and track lists for every album, in 65,536 files.
- `names-20261201.tar.*`: unpacked last, over the same files in `index`: the album list, the popular list and the styles, with genre and year taken from the album itself (Discogs masters data).

Each pack is split to stay under 100 MB, so join the parts before unpacking. Most files in `a/` use PlaVin's own compression, about a third smaller than gzip; see `tools/press/cm.c` and `tools/press.mjs` in the code repository. Files that start with `1f 8b` are plain gzip.

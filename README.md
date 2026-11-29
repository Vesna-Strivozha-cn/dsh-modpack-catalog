# dsh-modpack-catalog

DSH 整合包目录（只存清单与元数据，不搬别人的文件）。规则与插件市场的插件目录同一套思路：
**提交清单 → CI 校验 → 生成 `packs.json` → 客户端按目录浏览**。

- `packs.json`：机器读的目录（每日 03:17 UTC 由 `scripts/build.mjs` 重新生成并提交）。
- `data/packs/*.json`：每个整合包一份清单，靠 PR 提交。
- `packs/*.dshpack`：包文件本体（轻量包一般只有十几 KB，放仓库里最省事；大包或者想要真实下载量，就放自己的 Release，条目里写 `host: "release"`、`repo`、`tag`）。
- `covers/*.png`：可选的封面（正方形、≤300 KB）。

## 分类与体量

- 分类里有一个 **水槽**：一个包里的插件横跨三种以上插件市场分类时，构建会自动把它归到这里（不用作者硬塞）。
- 体量词条由插件总数自动算：0-3 轻量、4-8 中型、9-12 大型、13+ 大宗，作者不用填。

## 收轻量包与混合包，配两个「修改」词条

目录收两种包，**清单里必须写 `customization` 说明「这份包有没有带作者本地改过的配置」**：

| 包里的 `format` | 目录里的 `customization` | 词条 | 说明 |
|---|---|---|---|
| `lite`（轻量包） | `none` | **无修改** | 只记插件名与版本，不带本体也不带改动；安装时联网按版本取 |
| `hybrid`（混合包） | `custom` | **有自定义** | 部分插件连本体一起带走，可能包含作者的配置与改动 |

- `customization` 是**必填**项，只有 `none` / `custom` 两个值；填的和包的格式对不上会被构建挡下。
- 完整包（`full`）不收——它动辄几十上百 MB，请自己放发布页，目录里只放轻量包/混合包。
- 混合包同样要能在没有作者网络的机器上装起来：带本体的那部分离线可装，只记版本的那部分仍需联网。

## 条目格式（`data/packs/<id>.json`）

```json
{
  "id": "bili-trio",
  "category": "实用功能",
  "customization": "none",
  "file": "bili-trio-lite.dshpack",
  "sha256": "…64 位小写十六进制…",
  "createdAt": "2026-11-27",
  "updatedAt": "2026-11-27",
  "homepage": "",
  "cover": "covers/bili-trio.png"
}
```

条目只写「这个文件是谁、放哪、怎么核对」。**介绍、名称、作者、插件清单、打包策略一律不写在条目里**——构建时从 `.dshpack` 里的 `dsh-modpack.json` 读（也就是打包那一刻填的内容），目录直接显示它。写了 `name`/`author`/`description`/`plugins`/`strategy`/`version` 会被构建挡下。

字段规则（`scripts/build.mjs` 会逐条挡）：

| 字段 | 规则 |
|---|---|
| `id` | 3~40 位小写字母/数字/短横线，全局唯一 |
| `category` | 必须是：工作办公 / 性能优化 / 界面美化 / 实用功能 / 开发调试 / 娱乐休闲 / 学习资料 / 水槽 / 其它；插件横跨三类以上会被自动归到「水槽」 |
| `customization` | **必填**：`none`（无修改，轻量包）或 `custom`（有自定义，混合包）；与包里的 `format` 不一致会被挡下 |
| `cover` | 可选：`covers/<id>.png`（png/jpg，≤ 300 KB，文件要一起提交；插件里上传时会先裁成正方形） |
| `host` / `tag` | 可选：包托管在自己 GitHub Release 时写 `host: "release"、repo: "owner/name"、tag: "标签"`，构建读资产 `download_count` 当真实下载量 |
| `repo` | 可选，写成 `owner/name`：存放包文件的仓库。默认是本目录仓库；若你把自己的包托管在别的仓库，填它——收录门槛会查这个仓库 |
| `description` / `name` / `author` / `plugins` / `strategy` / `version` | **不许写**：构建从包里 `dsh-modpack.json` 读取（介绍就是打包时填的那段），写了两边会不一致 |
| `file` | `packs/` 下的 `.dshpack` 文件名；文件在仓库里时 sha256 与 size 会被当场核对；后缀不带 `-lite` 也认 |
| `sha256` | 64 位小写十六进制 |
| `size` | 字节数，≤ 64 MB |
| 包里的 `plugins` | 至少一个；`name` 必填；`version` 是 `x.y.z`，或写 `"latest": true` 表示安装时取市场最新（推荐） |

`downloads` 不用手写、也不要把插件下载量加进来：它指的是**这个 `.dshpack` 安装文件本身**被下载的次数。文件放在 Git 仓库里没有逐文件计数，所以构建不输出该字段，客户端显示「下载量未统计」；以后把包放 GitHub Release 并在清单写 `downloads`（Release 资产的 download_count）才会透传。

## 收录门槛：仓库要建满一天

跟插件市场同一条：**存放包文件的仓库必须建满 24 小时才收**，挡掉「当天开号、一天刷一堆包」。
构建时会调 `api.github.com` 查 `repo`（默认本目录仓库）的 `created_at`：

- 不满 24 小时：构建失败，提示还要等多久；
- 查不到仓库（名字写错、私有仓库、没网）：同样失败，写清楚是查不到；
- 本地调试想跳过：`SKIP_REPO_AGE=1 node scripts/build.mjs`（CI 上不要用）。

## 两种提交方式

### 方式一：插件里一键上传（推荐，不用命令行）

在 dsh-modpack-kit 的 **社区资源 → 整合包 → 上传我的整合包** 里走一遍：

1. **凭据**：填一次自己的 GitHub token（classic 勾 `repo`；fine-grained 给 `contents` 与 `pull requests` 读写）。凭据只在插件内存里活着——离开上传页或上传结束就清掉，下次要重新填；不落盘、不进设置、不进整合包。
2. **选包**：`.dshpack` 支持「选择文件…」与「浏览文件夹…」；只收轻量包（lite）与混合包（hybrid），完整包会被挡。
3. **改词条（可选）**：名称 / 作者 / 简介 / 主页可以当场改，改了会写回包里的 `dsh-modpack.json` 并重算 sha256（所以目录显示的就是改后的）。
4. **封面（可选）**：选图后在框里拖动、缩放，挑出要的那块；输出 256×256 或 512×512，**只上传框里那一块**（PNG，300 KB 以内），存成 `covers/<id>.png`。没有封面时列表显示分类色块。
5. **放在哪**：
   - **放进目录仓库**（默认）：插件自己算 sha256、写条目、fork 本仓库、开 PR，一次 PR 带三样东西：`packs/<id>-<strategy>.dshpack`、`data/packs/<id>.json`、可选的 `covers/<id>.png`。
   - **放进我的 Release（真实下载量）**：包传到你自己的 GitHub Release 资产里，条目写 `host: release`、`repo: owner/name`、`tag: 标签`；目录构建时读资产的 `download_count`，列表里就能显示真实次数（Git 仓库里的文件没有逐文件计数）。
6. **提交**：上传是后台任务，进度在左下角悬浮窗；完成给「打开 PR #N」，出错给「我已知晓」。合并后同上：每天一轮或手动 Run workflow。

提交前想先看看长什么样：点「放进社区列表预览」，这份没上传的包会出现在列表顶部（橙色「测试预览」），可以试「下载到本地 / 下载并安装」，不会上传、不开 PR。

### 方式二：自己手动提 PR

**第 0 步：准备一个包（轻量包或混合包）**

在 dsh-modpack-kit 的「打包」页里选策略：

- **轻量包**：只记版本，十几 KB，装的人联网按版本取包；清单一律写 `customization: "none"`。
- **混合包**：会把你勾了「自定义配置 / 带本体」的插件连代码一起带走（常见几十 MB），适合分享带本地改动的组合；清单写 `customization: "custom"`。
  混合包里带本体的插件离线能装，只记版本的那部分仍要联网，所以介绍里最好说清楚「哪些插件必须联网」。

打包后文件名建议 `<名字>-<日期>-lite.dshpack` / `<名字>-<日期>-hybrid.dshpack`（后缀只是给人看的，构建按包里的 format 判）。

**第 1 步：算 sha256 与体积**

- Windows：`certutil -hashfile 名字-lite.dshpack SHA256`
- macOS / Linux：`shasum -a 256 名字-lite.dshpack`
- 体积：`stat -c %s`（Linux）或 `ls -l` 看字节数；不能超过 64 MB。

**第 2 步：fork + 分支**

```bash
git clone https://github.com/<你>/dsh-modpack-catalog
cd dsh-modpack-catalog
git checkout -b add-<包id>
```

**第 3 步：放东西**

1. 包放进 `packs/`：文件名只许字母数字 `.` `_` `-`，例如 `packs/test-basic-2026-11-27-lite.dshpack`。
2. 写 `data/packs/<id>.json`（只写定位字段，格式见上一节）。
3. 封面（可选）放进 `covers/<id>.png`，条目里写 `"cover": "covers/<id>.png"`；png/jpg、≤ 300 KB，建议正方形。
4. 放在自己 Release 的话，条目加 `"host": "release"、"repo": "owner/name"、"tag": "标签"`，`packs/` 里就不用放包文件。

**第 4 步：本地先构建一遍**

```bash
node scripts/build.mjs
```

正常会打印 `packs.json: N 个整合包，…`；出现 `构建失败` 就按提示改（最常见：sha256 或 size 对不上、分类写错、customization 与包不一致、封面超过 300 KB）。

**第 5 步：提交并提 PR**

```bash
git add packs data/packs covers
git commit -m "add: <包显示名>（<分类>）"
git push origin add-<包id>
```

然后在 GitHub 上开 PR。CI 会重跑一遍 `scripts/build.mjs`，PR 里的 `packs.json` 不用手工改。

**第 6 步：合并后等目录重建**

- 定时任务：每天 `03:17 UTC`（本地 11:17）跑一轮，重建 `packs.json` 并提交。
- 想立刻进目录：仓库 Actions 页面手动 `Run workflow`（`daily.yml` 支持 `workflow_dispatch`），一轮约十几秒到一分钟。
- 客户端（dsh-modpack-kit）最多缓存 24 小时；等不及就在「社区资源」里点一次同步。

> 想撤下自己提交的条目：开 PR 删掉 `data/packs/<id>.json`、对应包文件与封面即可；已合并的会在下一轮目录重建后消失。

## 许可与安全

- 只收你自己打的包，或者你能保证有权再分发的插件组合；插件作者没写许可证的组合请先问作者。
- 目录里只放元数据与轻量包（不含插件代码），完整包请自行托管并在清单里写直链与 sha256。
- 发现条目有问题：开 issue 或在 PR 里说明，维护者会下架对应清单。

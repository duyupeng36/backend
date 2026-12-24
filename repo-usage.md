# repo (git-repo) 完整使用指导

`repo` 是 Google 的多仓管理工具：读取一份 **manifest**（XML，描述 N 个 git 仓库及其路径/分支），把它们检出成一棵工作树，并提供跨仓的批量命令（status/sync/grep/forall…）。单个仓库仍然用普通 `git` 操作，`repo` 负责"哪些仓、放在哪、跟哪个分支"以及跨仓动作。

本指导基于本机 **launcher v2.75** 实测（`repo version`：来自 tuna 镜像、跟踪 `stable`；工具源码检出于 `.repo/repo/`；git 2.98.0、Python 3.14.9）。所有命令与选项均取自 `repo help --all` / `repo help <command>` 的实际输出，示例输出为本检出（`duyupeng36/backend`，17 个项目）实跑结果。

命令总数 **29 个**（`repo help --all`），本文按"只读浏览 / 分支工作流 / 评审 / 同步维护 / 批量"分组逐一说明。

---

## 1. 核心概念

- **manifest**：`.repo/manifests/default.xml`（由 `repo init -u <url> -b <branch>` 拉取），定义 remote、default revision 和每个 project。可用 `-m NAME.xml` 选别的文件，可用 `local_manifests/` 叠加覆盖。
- **project**：manifest 里的一个 `<project>`，对应一个 git 仓库；`path` 是相对检出根的目录，`name` 是远端仓名。
- **topic branch**：`repo start` 创建的开发分支（所有项目同名），区别于 manifest 的上游 revision。
- **`.repo/`**：工具自身的家目录，布局如下（实测）：

```
.repo/
├── manifest.xml            # 当前生效 manifest（由 manifests/default.xml + local_manifests 合成；生成物，勿手改）
├── manifests/              # manifest 仓的 git 检出（本检出跟踪 origin/br_backend_master）
│   └── default.xml         # 权威 manifest 定义
├── manifests.git/          # manifest 仓的对象库
├── local_manifests/        # 可选：放 *.xml 增删 project（本检出暂无；见 §3.3 的限制）
├── projects/               # 各项目的 git 数据（工作树里 .git 是指向这里的符号链接）
├── project-objects/        # 各项目的对象库（按仓名组织）
├── repo/                   # repo 工具本体（Python 源码，repo sync 会自动更新它）
├── project.list            # 检出的项目路径清单
├── copy-link-files.json    # copyfile/linkfile 记录
├── TRACE_FILE              # 调试跟踪输出
└── .repo_*times.json       # fetch/checkout/本地同步时间戳等状态
```

- **工作树里的 `.git` 是符号链接**（如 `01-notes/.git -> ../.repo/projects/01-notes.git`）。删除该链接 = 切断该仓与 repo 的关联；`repo` 会把它视为需要重新挂接的项目。

---

## 2. 检出：`repo init`

```sh
# 本检出实测通过的命令（manifest 仓 README 记录）
REPO_URL=https://github.com/GerritCodeReview/git-repo \
  repo init -u https://github.com/duyupeng36/manifest.git -b br_backend_master --no-repo-verify
```

`repo init` 只需跑一次；之后 `repo sync` 更新。关键选项（取自 `repo help init`）：

| 选项 | 作用 |
| --- | --- |
| `-u URL` / 位置参数 | manifest 仓地址 |
| `-b REV` / `--manifest-branch` | manifest 分支或 commit（不给 = 远端默认分支，即 `-b HEAD`） |
| `-m NAME.xml` | 初始 manifest 文件名 |
| `--manifest-upstream-branch` | `-b` 给 commit 时，指定该 commit 所在 ref |
| `-g GROUPS` | 按组过滤项目：`default`、`all`、`G1,G2`、`-G5` 排除 |
| `-p PLATFORM` | 按平台组过滤（`auto/all/none/linux/darwin/…`） |
| `--repo-url=URL`（`$REPO_URL`） | repo 工具自身的源地址 |
| `--repo-rev=REV`（`$REPO_REV`） | repo 工具自身的分支/版本 |
| `--no-repo-verify` | 不校验 repo 源码签名（用镜像时需要） |
| `--mirror` | 镜像仓模式（裸仓集合，非工作树） |
| `--depth=N` / `--partial-clone` / `--reference=DIR` | 浅克隆 / 部分克隆 / 引用克隆，省磁盘与流量 |
| `--no-clone-bundle` | 关闭 clone.bundle 加速（代理不支持时用） |
| `--standalone-manifest` / `--manifest-depth` | manifest 按静态文件下载 / 浅克隆 manifest |
| `--tags` / `--no-tags`、`-c/--current-branch` | 取 tag / 只取当前分支 |

**验证检出**：

```sh
repo info        # manifest 分支 + 每个项目的 revision/本地分支
repo list        # path -> 仓名
repo status      # 每仓分支与脏状态
```

---

## 3. manifest 详解

### 3.1 实际文件（`.repo/manifests/default.xml`，实测）

```xml
<manifest>
  <remote name="origin" fetch="ssh://***@gerrithub.io:29418"
          review="ssh://***@gerrithub.io:29418" />
  <default remote="origin" revision="master" sync-jobs="16" />
  <project groups="default" name="duyupeng36/backend" path="." revision="master" />
  <project groups="default" name="duyupeng36/notes" path="01-notes" revision="master" />
  <project groups="default" name="duyupeng36/mini-kv" path="04-projects/mini-kv" revision="master" />
  <!-- …共 17 个 project -->
</manifest>
```

### 3.2 支持的元素与属性（取自 `.repo/repo/manifest_xml.py` 的解析代码 + 上例）

- `<remote>`：`name`、`fetch`（`https://`、`ssh://`、`persistent-https://`、`git://`）、`review`（`repo upload` 的评审地址）、`alias`、`pushurl`、`revision`。
- `<default>`：`remote`、`revision`、`sync-jobs`、`dest-branch`、`rebase`、`groups`（`default-groups`）、`revision` 等——project 未写时的缺省值。
- `<project>`：`name`（仓名）、`path`（检出目录，`.` 表示根）、`revision`、`remote`、`groups`、`dest-branch`（`repo upload` 推的目标分支）、`clone-depth`、`copyfile`/`linkfile`（检出时复制/链接文件）、`alias`、`force-path`。
- `<include name="…"/>`：包含另一个 manifest 文件。
- `<remove-project name="…"/>` / `<extend-project name="…">`：删除/扩展已有 project（多用于 `local_manifests/`）。
- `<annotation>`、`<repo-hooks>`、`<extend-project>` 的 `upstream` 等属性同源码可查。

### 3.3 本地覆盖：`.repo/local_manifests/`

放一个 `local.xml` 即可叠加覆盖（不要改 `.repo/manifest.xml`——那是生成物）：

```xml
<manifest>
  <!-- 常见用途：增删 project、按组调整检出 -->
  <remove-project name="duyupeng36/exercises" />
  <project name="duyupeng36/resources" path="07-resources" revision="master" />
</manifest>
```

**限制（本检出实测）**：`local_manifests` **不能重定义已存在的 remote**——把 `fetch` 改成 `https://github.com/` 会直接报 `error: remote origin already exists with different attributes`；也不能重复定义已存在的 `path`（`error: duplicate path 06-exercises`）。所以要修 remote，只能改 `.repo/manifests/default.xml` 本身（它是一个 git 检出，改动可保留/提交）：

```xml
<remote name="origin" fetch="https://github.com/" />
```

### 3.4 manifest 检视与快照

```sh
repo manifest                 # 打印当前合成 manifest
repo manifest -r              # revision-locked 快照：revision 写成当前 commit hash
repo manifest -o my.xml       # 导出（含 local_manifests）成可复用文件
repo manifest -m NAME.xml     # 指定输入文件
repo diffmanifests a.xml b.xml   # 两份 manifest 的 project revision 差异
repo diffmanifests old.xml       # 不给第二份 = 与当前 manifest 比
```

`diffmanifests --raw` 输出可解析格式：`A/R/C/U` = 新增/删除/变更/revision 不可达的 project，`A/R/C` = commit 增删改。

---

## 4. 命令参考

### 4.1 只读浏览

**`repo list [-f] [<project>…]`** — 目录 → 仓库映射。
`-n` 仅仓名、`-p` 仅路径、`-f` 绝对路径、`--relative-to=PATH`、`-r` 正则/通配过滤、`-g GROUPS` 按组、`-a` 含未检出的项目（默认只列实际存在的）。

```sh
$ repo list -p | head -3
.
01-notes
01-notes/01-modern-c
```

**`repo status [<project>…]`** — 每仓工作区 vs index vs HEAD 的差异。`-j N` 并行，`--orphans` 显示不属于任何 project 的游离文件/目录（如手工放进来的目录）。

显示格式（help 原文）：

```
project repo/ branch devwork [ahead 1, behind 2] -m subcmds/status.py
```

第一列是 index 相对 HEAD 的状态（大写）：`-` 无差异、`A` 新增、`M` 修改、`D` 删除、`R` 重命名、`C` 复制、`T` 权限变更、`U` 冲突未解决。

实测（本检出，全部干净）：

```
project ./                                      branch br
project 01-notes/                               branch br
project 01-notes/01-modern-c/                   branch br
…
```

**`repo info [-dl] [-o [-c]] [--format=<fmt>] [<project>…]`** — manifest 分支 + 每仓 revision/本地分支。`-d` 附未推送提交，`-l` 附本地分支列表，`-o` 附 overview，`--format` 机器可读输出。

实测头部：

```
Manifest branch: master
Manifest merge branch: refs/heads/br_backend_master
Manifest groups: default,platform-linux
----------------------------
Project: duyupeng36/backend
Mount path: /home/dyp/github.com/backend
Current revision: dd308a8…
Current branch: br
Manifest revision: master
Local Branches: 1 [br]
```

**`repo branches [<project>…]`**（别名 `repo branch`）— topic 分支汇总，四列：

```
列1  * = 该分支是当前检出分支
列2  空 / p / P = repo upload 发布状态（未发布 / 部分 / 全部已发布）
列3  分支名
列4  | 后列出含该分支的项目；无列表 = 所有项目
```

实测：`*p br  | in all projects`（`br` 在全部项目中存在，当前检出）。

**`repo overview [--current-branch] [<project>…]`** — 各仓分支上尚未合入上游的本地提交总览（`-c` 只看当前检出分支）。干净时无输出。

**`repo grep {pattern | -e pattern} [<project>…]`** — 跨仓搜索，支持布尔组合：`-e PATTERN`、`--and/--or/--not/-\(/-\)`、`--all-match`、`-r/--revision` 多树扫描（同一文件多树命中只报第一个）。

```sh
repo grep -e '#define' --and \( -e MAX_PATH -e PATH_MAX \)
repo grep --all-match -e NODE -e Unexpected
```

**`repo diff [<project>…]`** — 跨仓 diff；`-u` 路径相对仓库根，可直接喂 `patch`；`--absolute` 用绝对路径。

**`repo config`** — repo 自身的用户设置（与 git config、检出设置分离，存 `REPO_CONFIG_DIR`）：

```sh
repo config list                 # 全部设置（本检出为空）
repo config get <section.name>   # 如 sync.smartsync；未设置则无输出且退出码 1
repo config set <name> <value>   # --type=… 可校验并规范化（"on"→"true"）
repo config unset <name>
```

**`repo help [--all|<cmd>]`** — 无参列常用命令；`--all` 列全部 29 个；`<cmd>` 给 Summary/Usage/Options/Description 四段详细手册。**任何不确定的选项先 `repo help <cmd>`**。

**`repo version`** — launcher 与工具源版本、git/Python/OS 信息、bug 上报地址。

### 4.2 分支工作流

```sh
repo start <newbranchname> [--all | <project>...]   # 从 manifest revision 建分支
  # -r/--rev 指定起点；--head = --rev HEAD；--all 在所有项目建；-j 并行
repo checkout <branchname> [<project>...]           # 切到 repo start 建过的分支
  # 等价于 repo forall -c git checkout <branchname>
repo rebase [<project>...] | -i <project>...        # 把本地提交变基到上游 HEAD 之下
  # --auto-stash、--onto-manifest、--force-rebase、--fail-fast、--autosquash、-i 交互
repo prune [<project>...]                           # 删除已合并的 topic 分支
repo abandon [--all | <branchname>] [<project>...]  # 永久删分支（= git branch -D）
repo stage -i [<project>...]                        # 交互式暂存（需 TTY）
repo cherry-pick <sha1>                             # 摘一个提交，更新 Change-Id 并保留旧 id 引用
```

注意：**repo 没有 commit 命令**——`repo start` 之后用普通 `git add/commit`（在各项目目录内，或 `repo forall -c 'git …'`）。

### 4.3 评审（Gerrit）

```sh
repo upload [--re --cc] [<project>]...
  # 找出未发布的 topic 分支上传到 review remote；多分支时打开编辑器选择
  # 常用：--dry-run 预演、--yes 跳过确认、--current-branch/-c 只传当前分支
  # --topic/--hashtag 打标签、-l 列出将上传内容、--private/--wip/--ready
  # --reviewers / --cc 指定评审人/抄送、--no-cert-checks、-D 删远端评审分支
repo download {[project] change[/patchset]}...      # 拉取评审变更到本地
  # --cherry-pick / --revert / --ff-only / -b 先建分支 / --record-origin
```

二者都只针对 **manifest 的 `review` remote**。本检出该 remote 是坏的（见 §6）。

### 4.4 同步与维护

```sh
repo sync [<project>...]      # fetch + checkout 到 manifest revision（核心命令）
repo smartsync [<project>...] # = repo sync -s（smart sync，跟随 manifest 智能分支）
repo gc                       # 清理"已不活跃"项目的 git 数据
repo selfupdate               # 升级 repo launcher（通常 repo sync 自动做）
repo wipe <project>...        # 删除工作树内容 + .repo 里的项目 git 数据（不可恢复）
```

`repo sync` 选项分组（`repo help sync` 全量）：

- **并行**：`-j N`、`--jobs-network`、`--jobs-checkout`、`--force-jobs`、`--interleaved`（默认并行）/ `--no-interleaved`（分阶段）。
- **范围**：给 project 参数（名字或相对/绝对路径）只同步这些仓；`-g GROUPS` 按组；`-m NAME.xml` 临时 manifest。
- **模式**：`-l/--local-only`（不 fetch）、`-n/--network-only`（只 fetch 不检出）、`-d/--detach`（detach 回 manifest revision）、`-c/--current-branch`（只取当前分支）、`--no-manifest-update/--nmu`（用现有 manifest）、`--rebase`（本地提交自动变基）、`--prune/--no-prune`、`--optimized-fetch`、`--retry-fetches=N`、`--auto-gc/--no-auto-gc`、`--tags/--no-tags`、`--use-superproject`、`--recurse-submodules`。
- **失败处理**：`--fail-fast`（首错即停）。
- **危险（help 明确标注 may cause loss of data）**：`--force-sync`（覆盖指向不同对象库的 git 目录）、`--force-checkout`（丢弃未提交修改）、`--force-remove-dirty`（删除 manifest 里已不存在但有未提交改动的项目）。
- 其余：`--clone-bundle/--no-clone-bundle`、`-u`、`-p`、`--smart-sync/--no-smart-sync/-t`、`--force-broken`（已废弃）。

`repo gc`：`--dry-run` 预演、`--yes` 免确认、`--repack`、`--keep-manifest-projects`（保留仍在 manifest 中的项目数据）。

`repo wipe`：`--force`、`--force-uncommitted`、`--force-shared`；按名字或路径指定：`repo wipe platform/build`。

### 4.5 批量：`repo forall`

```sh
repo forall [<project>...] -c '<command>' [<arg>...]
repo forall -r <regex|wildcard> -c '<command>'      # 按名字过滤
repo forall -g <groups> -c '<command>'              # 按组过滤
repo forall --inverse-regex <pattern> -c '…'        # 反向过滤
```

选项：`-j N` 并行（默认按 CPU 核数）、`--abort-on-errors`（任一仓失败即停）、`--ignore-missing`、`--interactive`（强制 `-j 1`，交互式命令必须带）、`-p` 把各仓输出合进一个 pager、`-v/-q`。

**命令内可用环境变量**（实测 `repo forall 01-notes -c 'env | grep ^REPO_'`）：

| 变量 | 含义 |
| --- | --- |
| `REPO_PROJECT` | 仓名，如 `duyupeng36/notes` |
| `REPO_PATH` | 相对检出根的路径，如 `01-notes` |
| `REPO_REMOTE` | manifest remote 名（`origin`） |
| `REPO_RREV` | manifest 规定的 revision（`master`） |
| `REPO_LREV` | 本地 HEAD hash |
| `REPO_INNERPATH` / `REPO_OUTERPATH` | 相对当前子 manifest 的内/外路径 |
| `REPO_UPSTREAM` | 上游 ref（未设置则为空） |
| `REPO_COUNT` / `REPO_I` | 总数 / 当前序号（从 1 起） |
| `REPO_DEST_BRANCH`、`REPO_PROJECT_FETCH_URL` | 目标分支、fetch 地址 |

输出顺序稳定但处理顺序不保证；交互式命令必须加 `--interactive`（强制 `-j 1`）。示例：

```sh
repo forall -c 'git status --short'                 # 各仓状态
repo forall 01-notes -c 'echo $REPO_PROJECT -> $REPO_PATH'
repo forall -r 'mini-.*' -c 'git log --oneline -1'  # 只跑匹配的仓
```

---

## 5. 典型工作流

**首次检出**

```sh
REPO_URL=https://github.com/GerritCodeReview/git-repo \
  repo init -u https://github.com/duyupeng36/manifest.git -b br_backend_master --no-repo-verify
repo sync                    # 或只同步部分：repo sync 01-notes/01-modern-c
repo info && repo list       # 验证
```

**日常开发循环**

```sh
repo start my-topic --all          # 或只对个别仓：repo start my-topic 01-notes
# …编辑（用普通 git 查看：repo status / repo diff）…
cd 01-notes && git add … && git commit -m "docs(notes): …"
repo rebase                       # 上游有新提交时，把本地提交垫到其上
repo upload --dry-run             # 预演上传（Gerrit 可用时）
repo upload                       # 正式上传
repo prune                        # 合并后清理分支
```

**跨仓批量操作**

```sh
repo forall -c 'git pull --ff-only'          # 全部拉平（注意：本地有提交会失败）
repo forall -r '0[1-6]-.*' -c 'pwd'          # 按路径模式筛选
repo grep -e TODO                             # 找 TODO
repo status | grep -v 'branch br'            # 只看有改动的仓
```

**版本快照与比对**

```sh
repo manifest -r > snapshot.xml               # 锁定当前所有 revision
repo diffmanifests snapshot.xml               # 现在与快照差在哪
repo manifest -o full.xml                     # 导出可复用 manifest（含 local 覆盖）
```

---

## 6. 故障排查与坑（本检出实测）

1. **`repo init` 卡住/失败**：`gerrit.googlesource.com` 本机不可达，必须给 `REPO_URL` GitHub 镜像（`https://github.com/GerritCodeReview/git-repo`）并加 `--no-repo-verify`。
2. **manifest 默认分支是过期的**：manifest 仓 `master` 上的 `default.xml` 可能是旧布局，必须 `-b br_backend_master`。用 `repo info` 看 `Manifest merge branch`、`repo manifest -r` 看实际内容来确认。
3. **`repo sync` 不可靠**：manifest 的 `remote fetch="ssh://***@gerrithub.io:29418"`（用户名是字面量 `***`）与实际托管地（GitHub）不符，SSH 认证必失败。实测 `modern-c` 偶然成功、`algorithms` 挂起 120 秒超时。修法见 §3.3——`local_manifests` 改不了 remote，只能直接改 `.repo/manifests/default.xml`：把 `fetch` 换成 `https://github.com/` 并删掉 `review`。**判断远端状态用 `git ls-remote <url>` 实测**，别凭 `curl`/`getent` 下结论。
4. **没有 `repo push`**（v2.75 确认无此命令），`repo upload` 只会走 `review` remote。remote 坏时：修好各仓 `origin` 后用普通 `git push`。
5. **`.git` 符号链接不能删**：删了就切断 repo 检出；`.repo/manifest.xml` 是生成物，不要手改，覆盖用 `.repo/local_manifests/`。
6. **危险选项**：`repo sync --force-sync/--force-checkout/--force-remove-dirty`、`repo wipe`、`repo abandon` 都可能不可恢复地丢数据；`repo stage -i` 是交互式的，非 TTY 环境会卡住。
7. **父仓不带子仓提交**：索引型父仓（如 `.`、`01-notes/`、`04-projects/`）的 `.gitignore` 忽略子仓目录——`repo forall` 能跑到每个仓，但提交必须逐仓进行，父仓 `git add -A` 不含子仓改动。
8. **`repo status`/`repo overview` 空输出**是正常的（表示干净/无未合并提交），不是命令坏了。
9. **游离文件**：手工放进检出根、不属于任何 project 的文件，用 `repo status --orphans` 找。

---

## 7. 环境变量汇总

| 变量 | 作用位置 | 含义 |
| --- | --- | --- |
| `REPO_URL` | launcher / `repo init --repo-url` | repo 工具自身源地址（init、selfupdate 用） |
| `REPO_REV` | launcher / `repo init --repo-rev` | repo 工具自身的分支/版本 |
| `REPO_CONFIG_DIR` | `repo config` | repo 用户设置存放目录（与 git config 分离） |
| `REPO_PROJECT` 等 | `repo forall` 命令内 | 见 §4.5 表 |

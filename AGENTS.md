# AGENTS.md

本仓库是 duyupeng36 的 **3 年后端学习计划总控仓**：`README.md` 是计划正文（Phase 1 计算机基础，M1–M20；Phase 2 Golang 后端开发工程师，M21–M36），其余目录是笔记、刷题、博客、项目、面试、习题的**独立子仓**。仓库本身没有可构建的程序：无 Makefile/CMake/package.json、无 CI、无测试，唯一的格式配置是 `.clang-format`——"构建与测试"在此只指 C++ 练习代码能否编译运行。

## 仓库结构与检出

用 Google `repo` 多仓工具检出，18 个仓库，远端默认分支均为 `master`，工作区分支为 `br`。各目录下的 `.git` 是指向 `../.repo/projects/…` 的符号链接，不是普通 git 目录。

- `.` = `duyupeng36/backend`（总控：计划 + 编辑器配置）
- `01-notes/` = 索引仓，下辖 7 个笔记子仓（`01-modern-c` … `07-database-systems`）
- `02-algorithms` `03-blogs` `05-interview` `06-exercises` `07-resources`（private）
- `04-projects/` = 索引仓，下辖 `mini-kv`、`user-tcpip`、`mini-db`；项目索引与收官标准见 `04-projects/README.md`

索引型父仓（`.`、`01-notes`、`04-projects`）的 `.gitignore` 忽略其子仓目录，所以在父仓 `git add -A` **不会**带上子仓改动，子仓要各自提交。

## 常用命令

```sh
REPO_URL=https://github.com/GerritCodeReview/git-repo \
  repo init -u https://github.com/duyupeng36/manifest.git -b br_backend_master --no-repo-verify
```

上述 `repo init` 是 manifest 仓 README 记录、已实测通过的检出命令；`-b br_backend_master` 不可省，见 Pitfalls。

```sh
repo list       # 18 个「目录 → GitHub 仓库」映射
repo status     # 各仓分支 + 相对 manifest 上游的差异（未推送的提交会显示为 -m）
repo branches   # 当前 topic 分支，应为 br
```

## 约定

- **提交信息**：Conventional Commits 1.0.0 + 50/72，模板在 `~/.gitmessage`——`type(scope): 描述`，祈使句、≤50 字符、结尾无句号，正文每行 ≤72 列。
- **Change-Id**：`~/.git-hooks/commit-msg`（Gerrit 钩子）给每次提交自动追加 `Change-Id:` trailer，**勿手写、勿修改**。
- **文档语言**：中文。目录用 `NN-` 数字前缀排序。
- **LICENSE**：每仓一个 MIT `LICENSE`，`07-resources` 例外（存第三方版权材料，刻意不设 MIT）。
- **C++**：基线 C++23。`.clang-format` = `BasedOnStyle: Microsoft`、`IndentWidth: 4`、`ColumnLimit: 200`；`.vscode/settings.json` 开了 `formatOnSave`，保存即格式化。

## 角色分工（本仓特有）

用户按 `README.md` 的 3 年计划学习，agent 以**资深后端架构师 / 老师**身份带学：苏格拉底式提问讲解、出题并批改、按验收标准验收。**笔记与习题正文必须由用户本人完成**，agent 不代写，只做讲解、提问、批改与验收。交流用中文。

计划的目标是**跳槽**，时间盒为 **36 个月（3 年），且这是硬上限、不再顺延**：讲解与验收一律以「能否在面试里讲深、能否 5 分钟演示、有没有量化数据」为准，而不是「学完了」。排期的约束与砍范围规则见 `README.md` 的「目标与时间盒」。

## Pitfalls

- **推送链路是坏的**。manifest 的 remote 是 `ssh://***@gerrithub.io:29418`（用户名位置是字面量 `***`），SSH 认证直接失败（`Permission denied (publickey)`），而仓库实际托管在 GitHub。repo 2.75 **没有 `repo push` 命令**，`repo upload` 走的是上面这个坏 review remote，`repo sync` 的可靠性未验证。用户要求「用 repo 推送，不要直接 `git push`」，但按当前 remote 配置推不上去——先修 remote URL，别假设能推。
- **manifest 默认分支是过期的**：`duyupeng36/manifest` 的 `master` 分支上 `default.xml` 是旧版（13 仓、旧目录布局），18 仓的权威定义在 `br_backend_master` 分支，`repo init` 必须带 `-b br_backend_master`。
- **C++ 一次性探针别用 `import std;`**：`g++ -std=c++23 -x c++ -` 下，不加 `-fmodules` 报「'import'不是一个类型名」，加了又因缺 `gcm.cache/std.gcm` 报「读取已编译模块失败」。快速验证用 `#include <print>` 等头文件（实测可编译可运行）。`.clangd` 里的 `-fmodule-file=std=/home/dyp/.cache/clang-std/std.pcm` 是 clangd 索引用的 clang 产物，g++ 不认。
- **别删各目录下的 `.git` 符号链接**，删了就切断 repo 检出；`07-resources` 是 private 仓且刻意无 LICENSE。
- **网络**：本机 DNS 解析正常（`github.com` → 20.205.243.166，`gerrithub.io` → 144.217.182.195，均可达），但 `gerrit.googlesource.com` 不可达，所以 `repo init` 需要 `REPO_URL` 镜像。判断远端状态以 `git ls-remote` 的实际结果为准，别凭 `curl` 或 `getent` 下结论。

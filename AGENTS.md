# AGENTS.md

本仓库是 3 年后端学习计划的**总控仓**：`README.md` 是计划正文（Phase 1 计算机基础 M1–M20，Phase 2 Golang M21–M36），其余编号目录是笔记、刷题、博客、项目、面试、习题的**独立子仓**，由 Google `repo` 多仓工具按 manifest 检出。仓库本身**没有可构建的程序**：全树无 Makefile / CMakeLists.txt / package.json / CI workflow / 测试，唯一的工具链配置是 `.clang-format` 与 `.clangd`。

## 仓库结构与检出

- 检出命令（manifest README 记载、已实测）：

  ```sh
  REPO_URL=https://github.com/GerritCodeReview/git-repo \
    repo init -u https://github.com/duyupeng36/manifest.git -b br_backend_master --no-repo-verify
  ```

- 当前检出 **17 个项目**（`repo list` 实测输出），工作区分支 `br`（`repo branches`：in all projects），远端默认分支 `master`。
- 各目录下的 `.git` 是指向 `.repo/projects/…` 的符号链接，不是普通 git 目录——**勿删**。
- 索引型父仓（`.`、`01-notes/`、`04-projects/`）的 `.gitignore` 忽略子仓目录：在父仓 `git add -A` **不会**带上子仓改动，子仓要各自提交。
- 常用只读命令：`repo list`（目录→仓库映射）、`repo status`（各仓分支与差异）、`repo branches`。

## 构建与测试

**当前没有任何可运行的构建/测试/lint 命令**——不要发明。C/C++ 练习代码的编译方式以 README 各月条目为准：

- C 基线：gcc `-std=c23 -Wall -Wextra`（M1 起 Makefile 写死该标准）。
- C++ 基线：C++23；CMake + GoogleTest + sanitizer + GitHub Actions CI 从 M6 起才进入 mini-kv，出现后以其子仓内文件为准。
- 计划口径：Phase 1 = C（M1–2）→ C++（M3–6）→ 数据结构与算法（M7–11，C++ 单遍）→ mini-kv 收官（M12）→ 计组（M13–14）→ OS（M15–16）→ 网络（M17–18）→ 数据库（M19–20）；学习时间 39.5h/周（见 README「学习时间」）。
- 格式化：`.clang-format`（`BasedOnStyle: Microsoft`、`IndentWidth: 4`、`UseTab: Never`、`ColumnLimit: 200`）；`.vscode/settings.json` 开了 `formatOnSave`，clangd 为默认 formatter。
- clangd 索引配置在 `.clangd`：`g++ -std=c++23 -fmodules -fmodule-file=std=/home/dyp/.cache/clang-std/std.pcm`（PCM 文件已存在）。

## 约定

- **提交信息**：Conventional Commits，模板 `~/.gitmessage`（全局 `commit.template`）——`type(scope): 描述`，祈使句、≤50 字符、结尾无句号、正文每行 ≤72 列；实测历史形如 `docs(backend): 计划重排为 36 个月…`、`fix(backend root): 更新 .gitignore`。
- **Change-Id**：全局 `core.hooksPath=/home/dyp/.git-hooks`，`commit-msg` 钩子自动追加 `Change-Id:` trailer——**勿手写、勿修改**。
- **文档语言：中文**；目录用 `NN-` 数字前缀。
- **LICENSE**：每仓一个 MIT `LICENSE`；`07-resources`（private）刻意不设。
- **角色分工**：agent 以资深后端架构师/老师身份带学——讲解、提问、批改、按验收标准验收；**笔记与习题正文必须由用户本人完成，agent 不代写**。
- **验收口径**：36 个月是硬上限不顺延；一切以「能否 5 分钟演示、能否面试里讲深、有无量化数据」为准。
- **项目状态维护**：里程碑打 tag（`v0.x`/`v1.0`），`04-projects/README.md` 索引表的「状态」「当前版本」随 tag 回填，不手工估。

## Pitfalls

- **推送链路是坏的**：所有仓（含根仓）的 origin 都是 `ssh://***@gerrithub.io:29418/…`（用户名是字面量 `***`），SSH 认证失败，而仓库实际托管在 GitHub；repo 2.75 没有 `repo push`，`repo upload` 走同一个坏 remote。先修 remote URL 再推，别假设能推；判断远端状态用 `git ls-remote` 实测。
- **manifest 默认分支过期**：`duyupeng36/manifest` 的 `master` 上 `default.xml` 是旧布局，`repo init` 必须带 `-b br_backend_master`；`repo sync` 可靠性未验证（remote 指错是根因，见该 manifest README）。
- **`gerrit.googlesource.com` 不可达**：`repo init` 必须带 `REPO_URL` GitHub 镜像。
- **C++ 一次性探针别用 `import std;`**：g++ 下不加 `-fmodules` 报「'import'不是一个类型名」，加了又缺 `gcm.cache/std.gcm`；快速验证用 `#include <print>` 等头文件。`.clangd` 的 `-fmodule-file=…std.pcm` 是 clang 的产物，g++ 不认。
- **`07-resources` 本地不存在**：当前 manifest（`br_backend_master` 的 `default.xml`，17 个 project）不含它，README 引用的 `07-resources/modernC.pdf` 本地取不到；`.gitignore` 仍忽略该目录名。目录命名一律以 `repo list` 实测为准（根 `README.md` 与 `01-notes/README.md` 已按实测修正）。
- `.repo/` 被 gitignore 且在 VS Code 中隐藏；`07-resources` 是 private 仓，刻意不设 MIT。

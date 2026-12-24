# 后端工程师：3 年学习计划（36 个月）

```mermaid
graph LR
    subgraph P1["🟢 Phase 1 · 计算机基础（M1-20，20 个月）"]
        C["C 语言<br/>M1-2"]
        CPP["现代 C++（C++23）<br/>M3-6"]
        DSA["数据结构与算法<br/>C++ 实现 · M7-11"]
        CO["计算机组成原理<br/>M13-14"]
        OS["操作系统<br/>M15-16"]
        NET["计算机网络<br/>M17-18"]
        DB["数据库系统原理<br/>M19-20"]
        C --> CPP --> DSA --> CO --> OS --> NET --> DB
    end

    subgraph P2["🔵 Phase 2 · Golang 后端开发工程师（M21-36，16 个月）"]
        G1["Go 语言核心与并发<br/>M21-22"]
        G2["Go 进阶与 runtime<br/>M23"]
        G3["Web 后端与存储层<br/>M24-25"]
        G4["中间件与容器化<br/>M26-27"]
        G5["微服务与分布式<br/>M28-32"]
        G6["部署与可观测<br/>M33"]
        G7["系统设计 + 源码 + 求职<br/>M34-36"]
        G1 --> G2 --> G3 --> G4 --> G5 --> G6 --> G7
    end

    KV["mini-kv<br/>内存版 KV 存储"]
    TCPIP["user-tcpip<br/>用户态 TCP/IP 协议栈 + HTTP demo"]
    MINIDB["mini-db<br/>B+Tree 存储引擎 + 迷你 SQL"]
    PROJ1["项目① url-shortener-pro"]
    PROJ2["项目② microservice-platform"]
    PROJ3["项目③ distributed-kv"]

    DB --> P2
    CPP -.-> KV
    DSA -.-> KV
    NET -.-> TCPIP
    DB -.-> MINIDB
    G3 -.-> PROJ1
    G5 -.-> PROJ2
    G5 -.-> PROJ3
```

---

> 总时长 36 个月（3 年）：**Phase 1 计算机基础（M1–M20，20 个月）** → **Phase 2 Golang 后端开发工程师（M21–M36，16 个月）**。
> 全程**项目实践驱动**：每个月都有可运行、可展示的交付物；理论服务于项目，项目反过来逼出理论的深度。
> Phase 1 的主线顺序（2026-12 调整）：**C（M1–2）→ 现代 C++（M3–6）→ 数据结构与算法（M7–11，C++ 单遍实现、对照 STL）→ mini-kv 收官（M12）→ 计组（M13–14）→ 操作系统（M15–16）→ 计算机网络（M17–18）→ 数据库原理（M19–20）**。

## 学习时间

| 星期 | 可学习时段 | 小时 |
| --- | --- | --- |
| 周一 / 周二 / 周四 | 21:30–24:00 | 2.5 × 3 = 7.5 |
| 周三 / 周五 | 19:00–24:00 | 5 × 2 = 10 |
| 周六 / 周日 | 08:00–12:00、13:00–17:00、18:00–21:00 | 11 × 2 = 22 |
| **合计** | | **39.5h/周 ≈ 171h/月** |

各月交付与「每月自检」按此口径评估：满勤 ≈171h/月，月度投入 ≥150h 为达标线，欠账用下月同档时段补齐，**不顺延出 3 年上限**。

## 仓库结构

本仓库是 3 年学习的**总控仓库**（计划 + 笔记 + 刷题 + 日志），同时是 [manifest](https://github.com/duyupeng36/manifest) 定义的 `repo` 多仓检出根：17 个仓库各自独立（`repo list` 实测，`07-resources` 不在当前 manifest 中），远端默认分支 `master`，工作区分支 `br`。下面每个编号目录都是**独立仓库**，`04-projects/README.md` 只做项目索引。

```
backend/                        # 总控仓（计划正文 + agent/编辑器配置）
├── README.md                   # 本文件：3 年计划（总入口）
├── AGENTS.md                   # 编码 agent 的仓库工作说明
├── .gitignore                  # 忽略 .repo/ 与 7 个子仓目录，父仓不含子仓内容
├── .clang-format / .clangd     # C/C++ 格式化与 clangd 索引配置
├── .vscode/settings.json       # 编辑器设置（formatOnSave 等），仅此文件入库
├── 01-notes/                   # 笔记仓索引，下辖 7 个独立笔记子仓
│   ├── README.md               # 子仓索引 + 检出说明
│   ├── 01-modern-c/            # Modern C
│   ├── 02-modern-cpp/          # 现代 C++
│   ├── 03-data-structures-and-algorithms/   # 数据结构与算法
│   ├── 04-operating-systems/   # 操作系统
│   ├── 05-computer-networks/   # 计算机网络
│   ├── 06-database-systems/    # 数据库系统
│   └── 07-csapp/               # 计算机组成原理（仓名 computer-organization）
├── 02-algorithms/              # 刷题线（全程不断）
├── 03-blogs/                   # 对外输出文章（草稿 → 成稿）
├── 04-projects/                # 项目索引仓
│   ├── README.md               # 主线项目索引：仓库链接 + 状态 + 收官标准
│   ├── mini-kv/                # 独立仓库（计划原名 mini-kv-cpp）
│   ├── user-tcpip/             # 独立仓库
│   └── mini-db/                # 独立仓库
├── 05-interview/               # M35–M36 使用
├── 06-exercises/               # 练习题
└── 07-resources/               # 后端学习资料（private 仓，刻意不设 MIT；当前 manifest 未检出）
```

> 各编号目录都是独立仓库，`01-notes/`、`04-projects/` 是索引型父仓，其 `.gitignore` 忽略子仓目录，因此父仓的提交不包含子仓内容。`01-notes/` 下 7 个笔记子仓与 Phase 1 七门课一一对应，但**目录序 ≠ 课程序**（如 `07-csapp` 即计算机组成原理），笔记按子仓归档。

---

## Phase 1 · 计算机基础（M1–M20，20 个月）

### 阶段目标

- 打通 **C → C++ → 数据结构与算法 → 系统四课（计组 → OS → 网络 → 数据库）** 的主线，以 **C++23** 为基线标准，理解从源码到二进制的完整链路。
- 用现代 C++ **一遍**实现核心数据结构与算法（M7–M11，5 个月）：模板 + concepts + 迭代器，全程对照 STL；复杂度分析成为本能。原「C / C++ 两遍」设计已取消（2026-12 调整），C 的深度由 M1–M2 与贯穿全程的手撕保证。
- 吃透 CSAPP 级别的系统观：缓存、并发、虚拟内存、I/O、文件系统。
- 掌握网络分层与 TCP/IP 协议族，能自己实现一个在真机上跑得起来的简化协议栈。
- 理解数据库内核：存储、索引、事务、日志、恢复。
- **三个主线项目**（都已建仓，写好 README + 设计文档）：
  1. **mini-kv**（计划原名 `mini-kv`，仓库已建为 [mini-kv](https://github.com/duyupeng36/mini-kv)）—— C++ 实现的**内存版** KV 存储：哈希表 + 跳表索引 + 并发读写 + 工程化（贯穿 M3–M12，随 C++ 与数据结构进度推进）；持久化与 B+ 树由 mini-db 承载，两者不重复实现
  2. **user-tcpip** —— 用户态 TCP/IP 协议栈 + HTTP demo（M17–M18）
  3. **mini-db** —— B+Tree 存储引擎 + 迷你 SQL 层（M19–M20）

### 月度安排

#### M1 · C 语言基础与工具链

- C 语法速通：类型、运算符、控制流、函数、作用域与存储类
- 指针与数组：指针运算、数组退化、多级指针、函数指针、`const` 与指针的组合用法
- 结构体、联合体、枚举、位域；预处理与宏（`#define`、条件编译、头文件守卫）
- 工具链：gcc（**基线 `-std=c23`，`-Wall -Wextra`**）、编译链接全流程 `-E -S -c`、静态库与动态库、Makefile 入门。基线已定为 **C23**，与主教材《Modern C》一致，并在 M1 的 Makefile 里写死 `-std=c23`
- Linux 基础：shell、文件权限、进程查看、`/proc`
- **交付**：C 基础练习集（字符串处理 + 动态数组 `dynarray`）；GDB 实战调试记录（4 个刻意 bug 定位成文）；工具链产物观察笔记
- 阅读：《Modern C》**第 1–6 章**（类型、控制流、函数、指针与数组——本书主讲现代 C 的内存模型，指针部分比 K&R 更贴近今天的实践）；《C 程序设计语言》(K&R) 第 5 章指针作为对照

#### M2 · C 语言核心：内存与工程

- 动态内存：`malloc`/`calloc`/`realloc`/`free`；常见内存错误（越界、泄漏、悬垂指针、重复释放）
- 字符串与缓冲区：C 字符串、`strncpy` 陷阱、缓冲区溢出；自研带长度边界的字符串函数
- 多文件工程：头文件设计、`extern`、链接属性、`static` 的两种含义；用 Makefile 组织多目录项目
- 调试与检测：GDB 进阶（断点、watch、backtrace、core dump）；valgrind 与 ASan（`-fsanitize=address`）
- 用 C 把数据结构起个头：动态数组、单链表、哈希表（链地址法）——这是 M3 起用 C++ 重写、M7 起在数据结构课中系统实现的底子
- 最小 CI：GitHub Actions 跑「编译 + 单元自测 + ASan」——从 M2 起就让每月自检第 3 条可满足
- **交付**：自研容器库第一版（`dynarray` / `list` / `hashmap`，纯 C 实现，`void*` 泛型接口）+ 单元自测 + GitHub Actions 绿灯；valgrind 零泄漏报告
- 阅读：《Modern C》**第 7–12 章**（动态内存、字符串、多文件工程、链接与存储类）+ 《C 陷阱与缺陷》选读；K&R 第 7–8 章可作对照

#### M3 · C++ 基础：从 C 到 C++

- C 与 C++ 的差异：引用 vs 指针、函数重载与默认参数、`nullptr`、命名空间、`auto` 与结构化绑定
- 类与对象、构造/析构、拷贝控制（三/五法则、`= default`/`= delete`）、运算符重载
- **RAII——本阶段最重要的思想**；异常安全（基本/强/不抛保证）；`const` 体系、`static_cast` 系列
- 字符串与格式化：`std::string`/`std::string_view`、`std::format`/`std::print`
- STL 第一遍：`vector`/`deque`/`list`/`map`/`unordered_map` 的使用与复杂度——与 M1–M2 自己写的 C 版（`dynarray`/`list`/`hashmap`）逐个对照
- **交付**：把 M2 的 C 容器起头用 C++ 重写第一版（RAII + 拷贝控制），写清两版差异——**`void*` + 回调 → 模板 + 类**；`vec` 类 + 单元测试；**mini-kv 立项（v0.1）**——在 C++ 版哈希表上实现 `get/set/del` 的内存版 KV，带 Benchmark 脚本
- 阅读：《C++ Primer》(第 5 版) 第 1–4 章，第 5–13 章选读

#### M4 · 现代 C++（C++11→17 演进 + C++20/23 新标准）

- 右值引用、移动语义、完美转发；智能指针（`unique_ptr`/`shared_ptr`/`weak_ptr`）
- 模板进阶：函数/类模板、特化、SFINAE → **concepts**、变参模板
- **C++20/23 新特性**：`ranges`、协程（coroutines）、modules、`consteval`/`constinit`、三路比较 `<=>`、`std::format`/`std::print`/`std::println`、`std::expected`、`std::span`/`mdspan`、`flat_map`/`flat_set`
- lambda、`std::function`、`optional`/`variant`/`any`
- STL 源码选读：`vector` 扩容、`unordered_map`、迭代器与 allocator 概览
- **交付**：mini-kv v0.2——C++ 模板版序列化器（用 `std::format`）；用 ranges/concepts 重构一处旧接口；一处移动语义/智能指针重构实践
- 阅读：《Effective Modern C++》条款 1–30；《C++20 - The Complete Guide》+《C++23 - The Complete Guide》(Josuttis) 选读；cppreference 养成查阅习惯（以 C++23 为准）

#### M5 · C++ 并发

- 内存模型与原子操作（`atomic`、memory order 概念级）、互斥锁、条件变量、`std::thread`/`async`/`future`
- C++20 并发原语：`std::jthread`/`stop_token`、`semaphore`、`latch`/`barrier`
- 死锁四条件、锁的粒度与性能、伪共享；无锁结构概念（不深入实现）
- **交付**：mini-kv v0.3——并发读写（读写锁）版本 + 正确性测试（TSan 全绿）；一个多线程练习（线程池或生产者-消费者）
- 阅读：《C++ Concurrency in Action》第 1–7 章（基于 C++11/17，C++20 新原语对照 cppreference）

#### M6 · C++ 工程化与工具链

- CMake 工程化：多目录、目标与属性、第三方库引入（FetchContent）、安装与导出
- GoogleTest/GoogleMock、sanitizer（ASan/TSan/UBSan）、clang-tidy 与 clang-format；CI（GitHub Actions：编译 + 测试 + sanitizer）
- 性能分析：`perf`、benchmark 方法论（防优化、重复测量、统计口径）
- **交付**：mini-kv v0.4——CMake 化 + GoogleTest 覆盖核心路径 + CI 绿灯；benchmark 方法论笔记（对 M4–M5 的练习做一组对照测量）
- 阅读：《Professional CMake》选章；《STL 源码剖析》选读；GoogleTest 官方文档

#### M7 · 数据结构（一）：线性结构 + 排序（C++ 实现）

- 复杂度分析（大 O/Θ/Ω、摊还分析入门）、数组/链表/栈/队列/双端队列
- 哈希表：冲突解决、扩容、一致性哈希（概念）
- 排序：快排/归并/堆排/基数排序；比较器与稳定性；手写一遍并与 `std::sort` 对比
- **实现约定（已定）：模板 + concepts + 迭代器**——容器用 `template<class T>`，比较用函数对象/ranges，接口与 STL 对齐；类型安全由编译期保证（M2 的 `void*` + 回调正是这里要替换掉的旧做法）
- **全部用现代 C++ 实现**：动态数组、单/双向链表、栈、队列、循环队列、哈希表、堆——自己设计接口、写 GoogleTest 单测，与 STL 同名容器逐个对照复杂度与语义
- LeetCode 启动：数组/链表/哈希/双指针/滑动窗口专题（每周 3–5 题，从此不断）
- **交付**：C++ 版容器库 `my-stl` 第一版（`dynarray`/`list`/`stack`/`queue`/`hash_map`/`heap`）+ GoogleTest 单测 + 与 STL 的对照 benchmark；排序算法 benchmark；LeetCode 20 题
- 阅读：《算法（第 4 版）》相关章节；《Hello 算法》对应章节；cppreference 容器与迭代器文档

#### M8 · 数据结构（二）：树与堆（C++ 实现）

- BST、AVL/红黑树（原理与旋转，会手写 AVL）、堆与优先队列、Trie、并查集
- 线段树/树状数组（至少各写一遍）
- **交付**：`my-stl` 第二版（BST/AVL/堆/Trie/并查集）；LRU/LFU 缓存两种实现（C++）；LeetCode 25 题（树/堆专题）
- 阅读：《算法（第 4 版）》树与平衡树章节

#### M9 · 算法设计 + 图论（C++ 实现）

- 图：存储方式（邻接表/邻接矩阵）、BFS/DFS、拓扑排序、最短路（Dijkstra/Bellman-Ford）、最小生成树、并查集应用
- 动态规划：背包、区间 DP、状态机 DP；贪心证明思路；回溯；分治
- 字符串：KMP、Trie 应用
- **交付**：`my-stl` 图算法模块（图存储 + BFS/DFS/拓扑/最短路/MST）+ DP 专题实现；LeetCode 35 题（DP/图专题）
- 阅读：《算法（第 4 版）》图论章节；《Hello 算法》动态规划章节

#### M10 · 数据结构专题：跳表、B+ 树与存储结构（C++ 实现）

> 本月专门把后端最常用的三类结构做深，直接服务 mini-kv 与 mini-db。

- 跳表：多层索引、随机层数、查找/插入/删除；与平衡树的取舍（Redis 为什么用跳表）
- B 树与 B+ 树：分裂与合并、阶数与高度、范围查询、聚簇与非聚簇——**用 C++ 模板实现一遍，直接服务 mini-kv 与 mini-db**
- 存储结构入门：页与槽页、记录序列化、堆文件——为 M19 数据库课打底
- 缓存结构：LRU/LFU 的两种实现对比与 benchmark（哈希表 + 双向链表 vs 纯链表）
- **交付**：C++ 版跳表（含迭代器），并作为 **mini-kv v0.5** 的跳表索引落地；C++ 版 B+ 树（分裂/合并/范围查询）；页式记录序列化的小实验 + benchmark 报告
- 阅读：《算法（第 4 版）》平衡树与 B 树章节；《Redis 设计与实现》跳表与字典章节（提前预热）

#### M11 · 算法综合与数据结构收口

- 专题复盘：错题重做、模板固化（二分、图、DP、链表骨架手撕，用 C++）
- 限时训练：每周一次 90 分钟模拟（3 题），练「一次写对」
- 复杂度直觉：给一段代码先估复杂度，再用实验验证
- **数据结构阶段工程收口**：把 M7–M10 的 `my-stl` 整理成可复用库——统一接口、concepts 约束、迭代器类别、多目录 CMake、GoogleTest 与 benchmark，ASan/TSan 全绿
- **交付**：`my-stl` v1.0（`list`/`stack`/`queue`/`hash_map`/跳表/AVL/B+ 树/LRU，模板 + 迭代器）对比 STL 的完整 benchmark 报告；手撕模板集（C++ 版）；一篇「用现代 C++ 实现数据结构的得与失」长文；LeetCode 累计约 150 题
- 阅读：《STL 源码剖析》重点章节（对照自己的实现读）；《算法导论》作为工具书查阅（不逐章通读）

#### M12 · mini-kv 收官与 C++ 工程整合

> 本月是 Phase 1 的 C++ 与项目收官月：把 M3–M11 学的 C++ 与数据结构全部落到 mini-kv 上，发布 v1.0。

- 结构整合：把 M7–M10 的实现接入 mini-kv——哈希表 + 跳表索引 + 迭代器 + 序列化器统一重构（模板 + concepts + ranges 收敛接口）
- 正确性与性能：并发正确性测试集；单线程 QPS 与并发吞吐压测（防优化、重复测量、统计口径）；ASan/TSan 全绿
- 工程收口：CMake 安装/导出、GoogleTest 覆盖核心路径、CI 绿灯、README + 设计文档
- **交付**：mini-kv **v1.0 发布**（性能报告：单线程 QPS、并发吞吐）+ 一篇「我如何设计一个 KV 存储」长文；LeetCode 累计约 170 题
- 阅读：cppreference 容器与迭代器文档；《Professional CMake》选章复盘

> **持久化能力（WAL + 崩溃恢复 + B+ 树索引）不在 mini-kv 做**，由 mini-db 在 M19–M20 承载：那时 M16 的文件系统与 `fsync` 已学完，依赖链才通，也避免与 mini-db 重复实现同一套东西。mini-kv 因此保持「内存版 KV」的清晰定位。

#### M13 · 计算机组成原理（一）：数据与 CPU

- 数据表示与运算：补码、IEEE 754 浮点、溢出与舍入
- 指令集体系：以 RISC-V 为主线看汇编，对照 x86-64；用 `objdump` 反推 C 代码
- CPU：流水线、冒险与转发、分支预测；超标量与乱序执行概念
- **交付**：手写汇编小函数（递归/字符串拷贝）并用 `objdump` 反推对照；「从 C 代码到汇编」观察笔记
- 阅读：《深入理解计算机系统》(CSAPP) 第 1–4 章——第 4 章「处理器体系结构」正是流水线、冒险与分支预测的出处；配套 CMU 15-213 对应 lab

#### M14 · 计算机组成原理（二）：存储层次与虚拟内存

- 缓存层次：cache 局部性、cache line、伪共享、写策略——用实验量化，不背结论
- 内存层次与虚拟内存：页表、TLB、多级页表、MMU、缺页
- 总线、DMA、I/O：中断 vs 轮询
- **交付**：cache 局部性实验（矩阵遍历顺序对耗时的影响，画出数据）；CSAPP 的 Bomb Lab / Cache Lab 至少完成两个
- 阅读：《深入理解计算机系统》(CSAPP) 第 6、8、9、10 章——总线与 DMA 在 6.1.2，中断与轮询在第 8 章「异常控制流」

#### M15 · 操作系统（一）：进程、线程与调度

- 进程/线程、上下文切换、调度算法（CFS 思路）；`fork`/`exec`/`wait`、进程关系
- 并发原语：信号量、互斥锁、条件变量、管程；死锁与死锁避免
- 信号、进程间通信（管道、共享内存、消息队列、socket）
- **交付**：迷你**协程/用户态调度器**（ucontext 或手写汇编切换）；用 `strace`/`perf`/`top` 解释一个真实程序的行为
- 阅读：《OSTEP》虚拟化与并发部分重点章节 + APUE 选读（进程、信号、线程）

#### M16 · 操作系统（二）：内存、文件系统与 Linux 系统编程

- 内存管理：分段/分页、页面置换、mmap、写时复制
- 文件系统：inode、目录项、日志式文件系统、页缓存；`fsync` 与数据可靠性
- Linux 系统编程：文件 I/O、多路复用（select/poll/**epoll**）、非阻塞 I/O
- **交付**：用 epoll 实现并发 echo server，与多线程版对比性能与复杂度；MIT 6.S081 (xv6) 实验至少做 2 个
- 阅读：《OSTEP》持久化部分 + APUE 选读（文件 I/O、IO 多路复用）

#### M17 · 计算机网络（一）：分层与 TCP/IP

- 分层模型：OSI vs TCP/IP、封装与解封装；以太网帧、MTU
- ARP、IP（分片、路由、NAT）、ICMP（`ping`/`traceroute` 的原理）
- TCP：三次握手/四次挥手、状态机、seq/ack、滑动窗口、超时重传、拥塞控制；UDP 与二者选型
- **项目 user-tcpip 启动**：在 TUN/TAP 或原始套接字上实现 ARP + IP + ICMP + 简化 TCP（握手、seq/ack、超时重传）
- **交付**：能 `ping` 通自己协议栈的演示；TCP 状态机逐图推演笔记
- 阅读：《计算机网络：自顶向下方法》第 1–6 章——以太网与 ARP 在第 6 章「链路层和局域网」，ICMP 在第 5 章；版次不同章节号有差异，按手上版本核对 + 《TCP/IP 详解 卷1》TCP 章节选读

#### M18 · 计算机网络（二）：Socket 编程与应用层

- socket 编程全流程：TCP/UDP、选项（`SO_REUSEADDR`、`TCP_NODELAY`）、粘包与分帧
- 高并发网络模型：每连接一线程 → I/O 多路复用 → Reactor；与 M16 的 epoll 衔接
- 应用层：DNS 解析过程、HTTP/1.1 与 HTTP/2、TLS 概念（证书、握手）
- **交付**：**user-tcpip 收官**——一个能响应 `curl` 的 HTTP demo；用 tcpdump/Wireshark 抓包验证的笔记
- 阅读：Beej's Guide to Network Programming；《计算机网络：自顶向下方法》应用层章节

#### M19 · 数据库系统原理（一）：存储与索引

- 关系模型、关系代数、SQL 语法（连接、子查询、窗口函数、CTE）；范式与反范式
- 存储引擎：页与槽页、行存与列存、记录序列化、堆文件——与 M10 的存储结构专题衔接
- 索引：B+ 树索引（聚簇/非聚簇）、覆盖索引、回表、最左前缀与索引失效
- 缓冲池：页管理、LRU/Clock 替换策略、脏页刷盘
- **项目 mini-db 启动**：B+ 树存储引擎（页管理、缓冲池 + LRU 替换）+ 记录序列化
- **交付**：能建表、插入、按主键查询的存储引擎；读 `EXPLAIN` 判断索引使用的实验记录
- 阅读：《MySQL 是怎样运行的》前半本；CMU 15-445 讲义 + Bustub Project #1

#### M20 · 数据库系统原理（二）：事务、恢复与 SQL 层

- 事务 ACID、隔离级别、异常（脏读/不可重复读/幻读）、MVCC 思路
- 锁：两阶段锁、意向锁、死锁检测；日志与恢复：WAL、ARIES 思想、检查点；分布式事务概念（2PC）
- 查询执行：火山模型、连接算法（Nested Loop/Hash/Merge Join）、优化器概览
- 实战对照：MySQL 索引调优、`EXPLAIN`、慢查询、主从复制、分库分表概念；Redis 五大结构的底层实现（SDS、跳表、字典）
- **交付**：**mini-db 收官**——B+ 树存储引擎 + WAL 崩溃恢复 + MVCC 或简单两阶段锁 + 迷你 SQL 解析（`CREATE/INSERT/SELECT WHERE`），跑通 SQL 逻辑测试集；**mini-kv 未做的持久化能力由本项目承载**
- **Phase 1 毕业验收**：三个项目代码整洁、文档完整、有演示视频/动图；做一次 20 个月复盘长文
- 阅读：《MySQL 是怎样运行的》后半本 + 《数据库系统内幕》选章；CMU 15-445 Project #2

---

## Phase 2 · Golang 后端开发工程师（M21–M36，16 个月）

### 阶段目标

- Go 语言与 runtime 达到「面试不怕问原理、线上不怕查性能」的水平。
- 完整走通：Web 服务 → 中间件与容器化 → 微服务 → 分布式 → 部署与可观测，每个环节都有可运行的服务。
- 补齐工程侧能力：可观测体系、系统设计方法论、源码深挖。
- **跳槽导向**：每个项目收官即产出「项目讲述稿（架构、取舍、踩坑、量化数据）」，并同步更新简历——不把求职准备堆到最后两个月。
- **三个主线项目**：
  1. **url-shortener-pro** —— 短链服务（M24–M27，从单体演进到带缓存与 MQ 的高并发版）
  2. **microservice-platform** —— 微服务平台（M28–M30）
  3. **distributed-kv** —— 分布式 KV 与共识（M31–M33）

### 月度安排

#### M21 · Go 语言核心

- 语法与类型系统：接口（隐式实现、组合）、结构体与组合、错误处理哲学、`defer`/`panic`/`recover`
- 泛型（类型约束）、反射（会用即可）、包管理（go mod）
- 工具链：`go test`/`go vet`/`pprof`/`trace`、交叉编译、内嵌资源
- **交付**：用 Go 重写 mini-kv 的网络版（TCP 协议 + 并发 handler），作为「Go 版 KV」的起点；LeetCode 用 Go 重写 20 题
- 阅读：《Go 程序设计语言》

#### M22 · Go 并发编程

- goroutine 调度模型（GMP）、channel 语义与模式（fan-in/out、pipeline、worker pool）
- `sync` 包全家桶、`context` 传播与超时取消、`errgroup`
- 并发陷阱：数据竞争、channel 泄漏、`-race` 实战
- **交付**：并发爬虫/下载器（限速、断点续传、取消）+ 数据竞争排查报告；Go 版 KV 加上并发压测
- 阅读：《Go 专家编程》并发章节 + Go 官方博客（Scheduler 一篇）

#### M23 · Go 进阶 + Runtime

- 内存分配（tcmalloc 思路、逃逸分析）、GC（三色标记、调优 GOGC）
- map/slice/channel 底层结构（hmap、sudog、环形缓冲）、`sync.Pool`
- 性能分析实战：pprof 火焰图、基准测试、常见优化手段
- **Runtime 源码走读**：调度器、GC、chan/map 三处源码，对着 GMP 模型逐段读
- **交付**：对 Go 版 KV 做压测 + 火焰图优化，写出「性能优化实录」；runtime 源码走读笔记 2 篇
- 阅读：《Go 语言高级编程》选章 + Go 官方博客（GC 一篇）+ Go runtime 源码

#### M24 · Web 后端基础

- `net/http` 原理（Handler、中间件、路由）、Gin 或 Echo、参数校验、优雅退出
- 分层架构：handler/service/repository、依赖注入、配置管理（viper）、日志（zap/zerolog）
- 单元测试与 mock（gomock/testify）
- **交付**：**url-shortener-pro 立项**——短链生成（发号器：自增/雪花）、302 跳转、过期时间、基础限流
- 阅读：《Go 程序设计语言》网络章节 + Gin 官方文档

#### M25 · 存储层：MySQL + Redis

- GORM/sqlx、连接池、事务与锁的正确用法、慢查询与索引优化
- Redis：五大结构实战、持久化、缓存三大问题（穿透/击穿/雪崩）、分布式锁（Redlock 之争）、Lua 脚本
- **交付**：短链服务加缓存层（Cache Aside + 布隆过滤器）+ MySQL 索引调优报告；做一次缓存与 DB 一致性的实验并写文
- 阅读：《Redis 设计与实现》对应章节

#### M26 · 消息队列 + 认证 + 服务可靠性

- Kafka（分区、副本、消费组、幂等/Exactly-once 思想）或 RocketMQ/RabbitMQ 选一
- JWT/OAuth2、RBAC 权限、接口幂等（唯一键 + 去重表）
- 限流（令牌桶）、熔断降级（gobreaker）、超时与重试设计
- **交付**：短链服务接入 MQ（点击日志异步入库 + 实时统计）+ 认证鉴权；完成一次故障演练（依赖超时/DB 抖动）
- 阅读：所选 MQ 的官方文档对应章节

#### M27 · 容器化 + 短链项目收官

- Docker：镜像构建（多阶段）、Compose、网络与存储；Dockerfile 最佳实践
- Makefile/脚本化开发、环境隔离、配置与密钥管理
- 压测：wrk/vegeta、基准报告、瓶颈分析（连接池/锁/GC）
- **交付**：url-shortener-pro **v1.0 发布**：Docker Compose 一键起（app + MySQL + Redis + MQ），压测报告 + 架构文档 + 设计复盘；**项目讲述稿 + 简历第一次更新**；想提前试水市场的话，本月即可开始投递
- 阅读：Docker 官方最佳实践文档

#### M28 · 微服务基础

- gRPC + Protobuf（流式、拦截器、错误码）、服务契约管理
- 服务注册与发现（etcd/Consul/Nacos 三选一）、客户端负载均衡、健康检查
- 微服务拆分原则（DDD 战术建模入门：限界上下文、聚合）
- **交付**：**microservice-platform 立项**——拆出 用户/订单/商品 三个服务 + gRPC 通信 + 网关（路由、鉴权）
- 阅读：《数据密集型应用系统设计》(DDIA) 前 4 章

#### M29 · 微服务治理

- 分布式事务：Saga / 本地消息表 / TCC **三种都实现一遍并做选型对比**；分布式 ID（雪花、Leaf 两种都实现）
- 配置中心（etcd/apollo 思路）、灰度发布与蓝绿发布、配置热更新
- 可观测性接入：结构化日志、TraceID 传播、OpenTelemetry 基础
- **交付**：平台接入分布式事务（订单-库存-支付链路，三种模式各自跑通）+ 全链路 TraceID + 配置热更新
- 阅读：《数据密集型应用系统设计》(DDIA) 第 5–6 章

#### M30 · 微服务可靠性 + 平台收官

- 熔断/限流/降级体系化（gRPC 拦截器统一实现）、超时预算、重试风暴防护
- 流量网关进阶（认证、限流、灰度）、混沌工程入门（随机注入故障）
- **交付**：microservice-platform **v1.0 发布**：完整链路（下单→扣库存→支付→消息通知）+ 全链路 TraceID + 压测报告 + 故障注入报告 + 架构文档；**项目讲述稿 + 简历第二次更新**
- 阅读：《数据密集型应用系统设计》(DDIA) 第 7–9 章

#### M31 · 分布式理论与共识

- CAP/BASE、一致性模型、Paxos/Raft（论文 + Raft 可视化 + 逐图推演）
- etcd 架构与 raft 实现选读；分布式时间（向量时钟、TrueTime 思想）
- **交付**：手写 **Raft 共识库**（选举 + 日志复制 + 持久化，先单机模拟多节点），通过 Raft 论文的场景自测用例——这是项目③ 的地基，范围不可再砍；**本月起正式投递**，用已收官的两个项目与简历进入市场
- 阅读：Raft 论文 + 《数据密集型应用系统设计》(DDIA) 第 5、7、8 章

#### M32 · 分布式存储 + 项目③ 启动

- 分布式 KV/存储设计：分片（一致性哈希）、副本、读写 quorum、故障恢复
- 分布式表/分库分表、分布式事务在存储层的应用；对象存储概念
- **交付**：**distributed-kv 立项**——Raft 库 + 分片路由 + 客户端 SDK，节点宕机自动切换，跑通故障恢复用例
- 阅读：《数据密集型应用系统设计》(DDIA) 第 9 章

#### M33 · 部署与可观测 + 项目③ 收官

> 本月把「云原生」与「可观测性」合为一个月。**必做**项控制在预算内，标注「选修深入」的部分时间不够就跳过，不影响毕业验收。

- **必做**：Kubernetes 核心——Pod/Deployment/Service/Ingress/ConfigMap、资源与调度、探针；CI/CD 流水线（GitHub Actions 或 GitLab CI + 镜像仓库）
- **必做**：Prometheus + Grafana（指标设计 RED/USE、告警规则）；OpenTelemetry 全链路追踪入门（Jaeger/Tempo 跑通一次）
- **必做**：把 distributed-kv 部署上 K8s（滚动更新 + 探针），并挂上 Grafana 看板与一条告警
- **选修深入**：Helm chart 与 Operator 概念、K8s 网络与存储基础、ELK/Loki 日志体系、容量评估与全链路压测体系、一篇容量评估与性能调优长文
- Go 性能调优实战：GC、锁、内存、网络
- **交付**：**distributed-kv 收官**——K8s 上滚动更新 + 探针 + 故障恢复用例 + 可观测看板 + 告警演练；**项目讲述稿 + 简历第三次更新（三个项目全部量化）**
- 阅读：Kubernetes 官方入门文档 + Prometheus 官方入门

#### M34 · 系统设计 + 源码深挖

- 方法论：需求澄清→估算→API→数据模型→高层架构→深入→权衡；案例精讲：短链、秒杀、IM 消息、Feed 流、网盘、支付系统
- 框架源码选读：Gin、GORM、etcd/raft、grpc-go
- 中间件原理各挑一个模块：Redis 持久化/主从、MySQL redo log/MVCC、Kafka ISR
- **交付**：系统设计文档 5 篇（每篇含估算、架构图、故障与扩展方案）+ 白板讲解录音回听；源码阅读笔记 6 篇 + 1 次技术分享（录视频）；**面试题库开始滚动编写**（每题 = 原理 + 自己的项目佐证）
- 阅读：《System Design Interview》(Alex Xu) + 《Go 语言高级编程》选章

> 注：Go runtime（调度器、GC、chan/map）的源码走读已放在 M23 完成，本月不再重复，专注框架与中间件。

#### M35 · 面试准备（一）：八股 + 算法

- 专题复习：Go 语言、MySQL、Redis、MQ、操作系统、网络、分布式（结合自己的项目组织答案，不背题）
- LeetCode 高频 150 题复盘（重点：手撕不出 bug）；系统设计再练 5 题
- **交付**：自建面试题库（每题 = 原理 + 自己的项目佐证）；模拟面试 ≥ 4 次（含复盘）；**面试反馈回灌**——每次面试后把答不上的题补进题库与项目讲述稿

#### M36 · 面试准备（二）+ 收官

> 收尾交付（题库定稿、GitHub 学习主页、复盘长文）在 M35 完成初稿，M36 只做定稿；本月不安排新知识点，全部时间让给面试。

- 面试季：持续投递与面试，理想状态是**已拿到 offer 或处在面试流程中**——若尚未达成，继续投递，不再新增学习内容
- 简历最终版（三个项目量化：QPS、可用性、优化幅度）；项目深挖演练（为什么这么设计、踩过什么坑、如何改进）
- 查漏：**按面试反馈进行**，不预排时间——面试问到什么补什么，没有反馈就不补
- 开源贡献（给 Go 生态提交 1–2 个 PR 更佳）
- **最终交付**：GitHub 学习主页（项目索引 + 三年复盘长文）定稿 + 面试题库定稿

---

## 主线项目一览

| # | 项目 | 时间 | 技术点 | 收官标准 |
|---|------|------|--------|----------|
| 1 | mini-kv | M3–M12 | C++23、哈希表、跳表、并发读写、CMake/CI | v1.0 tag + 并发压测报告（内存版，不含持久化） |
| 2 | user-tcpip | M17–M18 | TUN/TAP 或原始套接字、TCP 状态机、HTTP | curl 能访问自研 HTTP demo |
| 3 | mini-db | M19–M20 | B+树、缓冲池、WAL/MVCC、SQL 解析 | 跑通 SQL 逻辑测试集 |
| 4 | url-shortener-pro | M24–M27 | Go、MySQL、Redis、MQ、Docker | Compose 一键起 + 压测报告 |
| 5 | microservice-platform | M28–M30 | gRPC、注册发现、分布式事务三种模式、链路追踪 | 故障注入报告 + 完整业务链路 |
| 6 | distributed-kv | M31–M33 | Raft、分片、quorum、K8s、可观测 | 节点宕机自动切换 + K8s 滚动更新 + 可观测看板 |

各项目的仓库链接、当前状态与里程碑拆解见 [`04-projects/README.md`](04-projects/README.md)：1–3 已建仓（`mini-kv`、`user-tcpip`、`mini-db`，尚无源码），4–6 待建仓。

## Phase 2 毕业验收

对照下列五条，全部达标才算完成，而不是「学完了」：

1. 三个项目均有**可运行演示** + 压测或故障报告 + 架构文档 + 项目讲述稿。
2. 简历上三个项目均有**量化数据**（QPS、可用性、优化幅度），且每个数字都能解释来路。
3. 面试题库覆盖 Go 语言、MySQL、Redis、MQ、操作系统、网络、分布式七个专题，**每题都有自己的项目佐证**。
4. 模拟面试 ≥ 4 次，且能不看稿讲清三个项目的架构取舍与踩坑。
5. 手上**有 offer 或处在面试流程中**——这是跳槽目标的唯一硬指标。

## 贯穿性任务（全程）

- **LeetCode**：M7 起每周 3–5 题（周末集中 2h + 碎片时间），按专题推进，累计约 500–600 题；每题写清复杂度与至少一种 follow-up。
- **周记**：每周日 30 分钟——本周做了什么、卡在哪、下周计划；每月最后一天写月度复盘并打 tag。
- **技术输出**：每月至少 1 篇博客/笔记（项目复盘、源码解析、原理推演）。

## 每月自检清单（验收标准）

1. 这个月的交付物能否在 5 分钟内演示给别人看？
2. 能否不看资料给同事讲清楚本月 3 个核心概念（画图讲）？
3. 代码是否进了 CI、测试是否覆盖核心路径？（M2 起适用，CI 从 M2 接入）
4. LeetCode 是否按量完成、错题是否重做？
5. 时间投入是否 ≥ 150h（39.5h/周 × 4 周 ≈ 171h 为满勤）？不足则**下月同档时段补课，不顺延**——3 年是硬上限。

## 核心资源

**C**（主教材《Modern C》Jens Gustedt，覆盖 C23，已在 `07-resources/modernC.pdf`）：《Modern C》为主线，辅以《C 程序设计语言》(K&R) 对照 + 《C 陷阱与缺陷》+《C 专家编程》；man 手册随时查
**C++**（基线 C++23）：《C++ Primer》（基础，止于 C++11）→《Effective Modern C++》→《C++20 - The Complete Guide》+《C++23 - The Complete Guide》(Josuttis)→《C++ Concurrency in Action》；cppreference（以 C++23 为准）；《STL 源码剖析》重点读（M7–M11 自己实现的对照依据）
**算法**：LeetCode（Hot 100 → 剑指 Offer → 专题）；《算法（第 4 版）》；《Hello 算法》；《算法导论》工具书
**计组**：《深入理解计算机系统》(CSAPP) + CMU 15-213 Lab
**操作系统**：《OSTEP》+ MIT 6.S081 (xv6) 实验（至少做 2 个）；APUE 选读
**网络**：《计算机网络：自顶向下方法》+《TCP/IP 详解 卷1》选读 + Beej's Socket Programming
**数据库**：《MySQL 是怎样运行的》+ CMU 15-445（Bustub）+ 《数据库系统内幕》+ 《Redis 设计与实现》
**Go**：《Go 程序设计语言》→《Go 专家编程》→《Go 语言高级编程》；Go 官方 blog（Scheduler/GC 等）
**分布式/架构**：《数据密集型应用系统设计》(DDIA) + Raft 论文与可视化 +《System Design Interview》(Alex Xu) + 《大型网站技术架构》
**云原生与可观测**：Kubernetes 官方文档 + Prometheus 官方文档；Jaeger/Tempo、ELK/Loki 官方文档按需查

## 风险与预案

- **时间不足**：优先砍「阅读量」与「选修深入」，**永不砍项目交付**；3 年是硬上限，落后只能靠月度余量（39.5h/周口径下的富余）与阶段收口吸收，不能顺延出计划。
- **投递窗口**：永不为学习顺延——M31 起投递是硬约束；若届时项目未收官，用手上已完成的项目投递，剩余项目边面边补。
- **某月延期**：连续两次延期则重新评估目标速度，调低月度目标与范围，而不是延长总时长。
- **贪多嚼不烂**：每个技术点以「能在项目里用出来」为准；M33/M34 的「选修深入」跳过不影响毕业验收。
- **倦怠期**（约 M14、M23、M31 附近常见）：切换为「输出模式」（写文/录分享/做演讲），降低新知识输入量。

# IT 全景知识树与 GitHub 开源项目导航

> **定位**：面向零基础学习者、开发者和技术研究者的计算机知识总导航。以“计算机科学基础 → 技术领域 → 工程实践 → AI 生态 → 行业应用”为主线，把专业术语、学习路径、开源项目和实践入口连接起来。
> 
> **版本**：V1.0（知识框架版）  
> **原则**：这是知识地图，不是把 GitHub 项目简单堆在一起。每个知识节点都应回答：它是什么、解决什么问题、需要什么前置知识、从哪里学、用什么项目实践。

---

## 目录导航

- [00. 如何使用这份知识地图](#00-如何使用这份知识地图)
- [01. 计算机科学基础与数学基础](#01-计算机科学基础与数学基础)
- [02. 计算机硬件与体系结构](#02-计算机硬件与体系结构)
- [03. 操作系统与系统软件](#03-操作系统与系统软件)
- [04. 编程语言与程序设计](#04-编程语言与程序设计)
- [05. 数据结构、算法与计算理论](#05-数据结构算法与计算理论)
- [06. 软件工程与开发方法](#06-软件工程与开发方法)
- [07. 开发工具、IDE 与开发者效率](#07-开发工具ide-与开发者效率)
- [08. Web、前端与用户界面工程](#08-web前端与用户界面工程)
- [09. 后端、服务端与分布式系统](#09-后端服务端与分布式系统)
- [10. 数据库、数据建模与数据工程](#10-数据库数据建模与数据工程)
- [11. 计算机网络与通信技术](#11-计算机网络与通信技术)
- [12. 网络安全、隐私与数字信任](#12-网络安全隐私与数字信任)
- [13. 云计算、云原生与基础设施](#13-云计算云原生与基础设施)
- [14. DevOps、SRE、测试与质量工程](#14-devopssre测试与质量工程)
- [15. 移动、桌面、跨平台与应用开发](#15-移动桌面跨平台与应用开发)
- [16. 游戏开发、图形学与数字内容技术](#16-游戏开发图形学与数字内容技术)
- [17. 嵌入式、物联网、机器人与边缘计算](#17-嵌入式物联网机器人与边缘计算)
- [18. 人工智能总论与数学基础](#18-人工智能总论与数学基础)
- [19. 机器学习与传统 AI](#19-机器学习与传统-ai)
- [20. 深度学习与神经网络](#20-深度学习与神经网络)
- [21. 大语言模型与生成式 AI](#21-大语言模型与生成式-ai)
- [22. AI 数据工程、知识库与 RAG](#22-ai-数据工程知识库与-rag)
- [23. AI Agent、工具调用与多智能体](#23-ai-agent工具调用与多智能体)
- [24. AI 模型训练、微调、评测与对齐](#24-ai-模型训练微调评测与对齐)
- [25. AI 推理、部署、服务与算力基础设施](#25-ai-推理部署服务与算力基础设施)
- [26. 多模态 AI：视觉、语音、音频与视频](#26-多模态-ai视觉语音音频与视频)
- [27. AI 编程、软件工程智能化与自动化](#27-ai-编程软件工程智能化与自动化)
- [28. AI 应用开发框架与平台生态](#28-ai-应用开发框架与平台生态)
- [29. AI 创作工具与内容生产](#29-ai-创作工具与内容生产)
- [30. 数据科学、统计分析与商业智能](#30-数据科学统计分析与商业智能)
- [31. 区块链、密码经济与 Web3](#31-区块链密码经济与-web3)
- [32. 量子计算与前沿计算](#32-量子计算与前沿计算)
- [33. 行业信息化与垂直领域技术](#33-行业信息化与垂直领域技术)
- [34. 开源生态、项目发现与技术情报](#34-开源生态项目发现与技术情报)
- [35. IT 学习资源、课程、教材与知识体系](#35-it-学习资源课程教材与知识体系)
- [36. 技术职业发展、产品化与商业实践](#36-技术职业发展产品化与商业实践)
- [37. IT 历史、标准、规范与技术趋势](#37-it-历史标准规范与技术趋势)
- [附录 A：建议的学习主线](#附录-a建议的学习主线)
- [附录 B：GitHub 项目收录规范](#附录-bgithub-项目收录规范)
- [附录 C：原两份知识体系文档的调整说明](#附录-c原两份知识体系文档的调整说明)

---

## 00. 如何使用这份知识地图

### 00.1 三层导航定义

| 层级  | 含义                     | 示例                             |
| --- | ---------------------- | ------------------------------ |
| 一级  | 稳定的知识领域/学科门类           | 人工智能、网络、数据库                    |
| 二级  | 领域内的技术方向               | 大语言模型、关系型数据库                   |
| 三级  | 可独立学习或实践的具体主题          | Transformer、PostgreSQL 索引、向量检索 |
| 资源层 | 具体学习资料、标准、课程、GitHub 仓库 | 官方文档、教程、源码、示例项目                |

三级节点下面可继续增加四级、五级，不必为了形式强行限制深度。**目录树负责定位，标签负责交叉关联**：例如 Docker 同时关联后端、云原生、DevOps；向量数据库同时关联数据库、RAG、AI 应用。

### 00.2 每个知识节点建议采用统一模板

| 字段        | 内容                   |
| --------- | -------------------- |
| 名称        | 中文术语 + 英文原名 + 常见缩写   |
| 一句话解释     | 用小白能理解的话说明它是什么       |
| 解决的问题     | 为什么需要它、它解决什么痛点       |
| 前置知识      | 学习它之前最好掌握什么          |
| 核心概念      | 关键术语、原理、架构、流程        |
| 学习资源      | 教程、课程、书籍、官方文档        |
| GitHub 项目 | 入门示例、实战项目、成熟框架、源码    |
| 实践任务      | 能动手完成的练习或作品          |
| 关联节点      | 上下游、相邻领域、容易混淆的概念     |
| 难度/状态     | 入门/进阶/高级；待整理/已验证/需更新 |

### 00.3 项目资源类型标记

- **[学习]**：课程、教程、示例代码、循序渐进练习。
- **[工具]**：可直接安装使用的软件或开发工具。
- **[框架]**：用于构建应用的库、框架或 SDK。
- **[平台]**：完整平台、服务或开发环境。
- **[数据]**：数据集、语料、基准测试集。
- **[论文]**：论文索引、研究资料、复现代码。
- **[源码]**：值得阅读、分析或参与贡献的成熟项目。

> GitHub 链接是项目入口，不等于完整课程；收录时应再补充官方文档、许可证、活跃度、适用人群和最后验证日期。

---

# 01. 计算机科学基础与数学基础

## 1.1 数学基础

- **离散数学**：命题逻辑、谓词逻辑、集合、关系、函数、组合数学、图论、递归。
- **线性代数**：向量、矩阵、线性变换、特征值、特征向量、矩阵分解。
- **微积分与优化**：极限、导数、偏导、梯度、链式法则、凸优化。
- **概率论与数理统计**：随机变量、分布、期望、方差、贝叶斯、假设检验。
- **数值计算**：浮点数、误差分析、数值稳定性、迭代方法。
- **信息论**：熵、交叉熵、互信息、KL 散度、编码。

## 1.2 计算机基础原理

- 二进制、进制转换、位运算、补码、字符编码（ASCII/Unicode/UTF-8）。
- 布尔代数、逻辑门、组合逻辑、时序逻辑。
- 编译、解释、链接、装载、运行时。
- 程序执行过程：源代码 → 编译/解释 → 指令执行 → 内存与 I/O。
- 时间复杂度、空间复杂度、吞吐量、延迟、并发与并行。

## 1.3 计算理论

- 自动机、有限状态机、正则语言、上下文无关文法。
- 图灵机、可计算性、停机问题。
- P、NP、NP 完全、近似算法。
- 编程语言形式语义、类型系统基础。

**学习/项目入口**

- [Teach Yourself Computer Science](https://teachyourselfcs.com/)（[学习] 计算机系统学习路线）
- [OSSU Computer Science](https://github.com/ossu/computer-science)（[学习] 开源计算机科学课程）
- [CS50](https://cs50.harvard.edu/x/)（[学习] 编程与计算机科学入门）
- [Project Euler](https://projecteuler.net/)（[练习] 数学与编程问题）
- [OpenDSA](https://opendsa-server.cs.vt.edu/)（[学习] 数据结构与算法可视化）

# 02. 计算机硬件与体系结构

## 2.1 计算机组成

- CPU：指令集、寄存器、ALU、流水线、分支预测、缓存。
- GPU：SIMD/SIMT、CUDA 核心、显存、并行计算。
- 内存：RAM、ROM、缓存、虚拟内存、内存层次。
- 存储：HDD、SSD、NVMe、文件系统与 RAID。
- 主板、总线、PCIe、USB、固件、BIOS/UEFI。
- 电源、散热、功耗、性能与能效。

## 2.2 处理器与体系结构

- x86-64、ARM、RISC-V、MIPS。
- CISC/RISC、指令集扩展、ABI。
- 多核、SMT、NUMA、缓存一致性。
- 异构计算、CPU/GPU/NPU/TPU。
- 服务器、工作站、个人电脑、移动 SoC。

## 2.3 AI 算力硬件

- GPU、AI 加速卡、NPU、TPU。
- 显存容量与带宽、算力 FLOPS、互联带宽。
- PCIe、NVLink、InfiniBand、RDMA。
- 训练集群、推理服务器、边缘 AI 芯片。

**项目入口**

- [RISC-V](https://github.com/riscv)（[生态] 开放指令集）
- [QEMU](https://github.com/qemu/qemu)（[工具] 处理器与系统模拟）
- [gem5](https://github.com/gem5/gem5)（[研究] 计算机体系结构模拟）
- [Coreboot](https://github.com/coreboot/coreboot)（[源码] 开源固件）
- [OpenROAD](https://github.com/The-OpenROAD-Project/OpenROAD)（[工具] 开源芯片设计自动化）

# 03. 操作系统与系统软件

## 3.1 操作系统原理

- 进程、线程、协程、调度、上下文切换。
- 内存管理、虚拟内存、分页、分段、内存映射。
- 文件系统、设备管理、I/O、中断、驱动。
- 同步与互斥、锁、死锁、信号量。
- 用户态/内核态、系统调用、权限模型。

## 3.2 操作系统家族

- Linux：内核、发行版、Shell、systemd、包管理。
- Windows：Windows NT、PowerShell、注册表、服务。
- macOS：Darwin、XNU、APFS、系统框架。
- BSD、Unix、Android、iOS。
- 实时操作系统：FreeRTOS、Zephyr、RT-Thread。

## 3.3 系统编程与底层工具

- C/C++ 系统编程、POSIX、Win32 API。
- Shell/Bash、PowerShell、命令行工具。
- 编译器、链接器、调试器、系统调用追踪。
- 虚拟机、容器、沙箱、WASM 运行时。

**项目入口**

- [Linux](https://github.com/torvalds/linux)（[源码] Linux 内核）
- [Linux From Scratch](https://www.linuxfromscratch.org/)（[学习] 从零构建 Linux）
- [ xv6 ](https://github.com/mit-pdos/xv6-riscv)（[学习] 教学操作系统）
- [Operating Systems: Three Easy Pieces](https://pages.cs.wisc.edu/~remzi/OSTEP/)（[学习] 操作系统教材）
- [FreeRTOS](https://github.com/FreeRTOS/FreeRTOS-Kernel)（[框架] 实时操作系统）
- [Zephyr](https://github.com/zephyrproject-rtos/zephyr)（[框架] 嵌入式 RTOS）

# 04. 编程语言与程序设计

## 4.1 语言范式

- 面向过程、面向对象、函数式、声明式、逻辑式、事件驱动。
- 静态类型/动态类型、强类型/弱类型。
- 编译型、解释型、JIT、字节码、虚拟机。
- 泛型、类型推导、类型系统、内存安全。

## 4.2 主要语言族

- 系统级：C、C++、Rust、Assembly。
- 企业与通用后端：Java、C#、Go。
- Web：JavaScript、TypeScript、PHP、Ruby。
- 数据与 AI：Python、R、Julia。
- 移动端：Kotlin、Swift、Dart。
- 科学与工程：Fortran、MATLAB、Julia。
- 函数式/研究：Haskell、OCaml、Scala、Elixir。
- 数据与查询：SQL、GraphQL、Cypher。
- 配置与脚本：Bash、PowerShell、Lua、YAML。

## 4.3 语言工程

- 词法分析、语法分析、AST、语义分析。
- 编译器、解释器、虚拟机、垃圾回收。
- 包管理、依赖管理、构建系统、运行时。
- API 设计、代码规范、可读性、可维护性。

**项目入口**

- [The Algorithms](https://github.com/TheAlgorithms)（[学习] 多语言算法实现）
- [Rust By Example](https://github.com/rust-lang/rust-by-example)（[学习] Rust 示例）
- [Exercism](https://github.com/exercism)（[练习] 多语言编程训练）
- [Crafting Interpreters](https://craftinginterpreters.com/)（[学习] 编译器/解释器实践）
- [free-programming-books](https://github.com/EbookFoundation/free-programming-books)（[资源] 免费编程书籍索引）

# 05. 数据结构、算法与计算理论

## 5.1 数据结构

- 数组、链表、栈、队列、哈希表。
- 树、二叉树、平衡树、B 树、Trie。
- 堆、优先队列、并查集。
- 图、邻接表、邻接矩阵。
- 布隆过滤器、跳表、位图。

## 5.2 算法设计

- 排序、查找、递归、分治、回溯。
- 贪心、动态规划、双指针、滑动窗口。
- 图算法：BFS、DFS、最短路径、最小生成树。
- 字符串算法、匹配算法、几何算法。
- 随机化、近似、在线算法。

## 5.3 工程算法

- 缓存淘汰、限流、负载均衡、一致性哈希。
- 搜索排序、推荐、路径规划。
- 并行算法、分布式算法、流式算法。

**项目入口**

- [TheAlgorithms/Python](https://github.com/TheAlgorithms/Python)（[学习] Python 算法）
- [cp-algorithms](https://github.com/cp-algorithms/cp-algorithms)（[学习] 算法竞赛知识库）
- [visualgo](https://github.com/visualgo)（[可视化] 算法动画）
- [Algorithms](https://github.com/keon/algorithms)（[学习] 算法实现）
- [LeetCode](https://leetcode.com/)（[练习] 在线算法训练）

# 06. 软件工程与开发方法

## 6.1 需求与产品

- 用户研究、需求分析、用户故事、用例、原型。
- PRD、功能规格、非功能需求、验收标准。
- 产品设计、交互设计、可用性、无障碍。

## 6.2 架构与设计

- 模块化、分层架构、MVC/MVP/MVVM。
- 单体、模块化单体、微服务、事件驱动。
- DDD、六边形架构、Clean Architecture。
- API-first、契约设计、领域建模。
- 设计模式、重构、技术债务。

## 6.3 团队协作

- 敏捷、Scrum、Kanban、迭代与版本管理。
- Git Flow、Trunk Based Development、Code Review。
- 技术文档、ADR、架构评审、项目管理。

**项目入口**

- [Refactoring.Guru](https://github.com/RefactoringGuru)（[学习] 设计模式与重构）
- [architecture-patterns-with-python](https://github.com/cosmicpython/book)（[学习] 架构模式）
- [C4-Model](https://c4model.com/)（[方法] 软件架构图）
- [The Twelve-Factor App](https://12factor.net/)（[规范] 云端应用设计原则）

# 07. 开发工具、IDE 与开发者效率

## 7.1 编辑器与 IDE

- VS Code、Visual Studio、JetBrains IDE、Vim/Neovim、Emacs。
- Xcode、Android Studio、Rider、PyCharm、GoLand。
- 在线 IDE、云开发环境、远程开发。

## 7.2 版本控制与协作

- Git、GitHub、GitLab、Gitea、Forgejo。
- 分支、提交、合并、Rebase、Tag、Release、Pull Request。
- Issue、项目看板、代码审查、开源协作。

## 7.3 构建与依赖

- npm/pnpm/yarn、pip/uv/Poetry、Maven/Gradle、Cargo、Go Modules。
- Make、CMake、Bazel、Nx、Turborepo。
- 包仓库、制品库、版本锁定、供应链安全。

## 7.4 终端与效率工具

- 终端模拟器、Shell、Tmux、fzf、ripgrep、jq。
- 文档、Markdown、知识管理、代码片段。
- API 调试、数据库客户端、HTTP 客户端。

**项目入口**

- [VS Code](https://github.com/microsoft/vscode)（[工具] 代码编辑器）
- [Neovim](https://github.com/neovim/neovim)（[工具] 可扩展编辑器）
- [Git](https://github.com/git/git)（[工具] 版本控制）
- [Gitea](https://github.com/go-gitea/gitea)（[平台] 自托管 Git 服务）
- [GitHub CLI](https://github.com/cli/cli)（[工具] GitHub 命令行）
- [Dev Containers](https://github.com/devcontainers/spec)（[规范] 开发容器）

# 08. Web、前端与用户界面工程

## 8.1 Web 基础

- HTTP/HTTPS、URL、DNS、浏览器渲染、DOM、事件循环。
- HTML、CSS、JavaScript、TypeScript。
- Cookie、Session、LocalStorage、IndexedDB、Service Worker。

## 8.2 前端框架与工程化

- React、Vue、Angular、Svelte、Solid。
- Next.js、Nuxt、Remix、Astro、Vite。
- 状态管理、路由、组件库、表单、国际化。
- SSR、SSG、ISR、SPA、微前端。

## 8.3 UI/UX 与可视化

- 设计系统、设计令牌、响应式布局、无障碍。
- Tailwind CSS、Bootstrap、Ant Design、Material UI。
- Canvas、SVG、WebGL、Three.js、D3.js、ECharts。

## 8.4 Web 新技术

- WebAssembly、WebGPU、PWA、WebRTC、WebSocket。
- 浏览器扩展、插件系统、低代码页面构建。

**项目入口**

- [freeCodeCamp](https://github.com/freeCodeCamp/freeCodeCamp)（[学习] Web 全栈课程）
- [The Odin Project](https://github.com/TheOdinProject)（[学习] Web 开发课程）
- [React](https://github.com/facebook/react)（[框架] 前端 UI）
- [Vue](https://github.com/vuejs/core)（[框架] 前端 UI）
- [Svelte](https://github.com/sveltejs/svelte)（[框架] 前端 UI）
- [Next.js](https://github.com/vercel/next.js)（[框架] React 全栈框架）
- [Three.js](https://github.com/mrdoob/three.js)（[框架] Web 3D 图形）
- [Storybook](https://github.com/storybookjs/storybook)（[工具] UI 组件开发）

# 09. 后端、服务端与分布式系统

## 9.1 后端开发

- REST、RPC、GraphQL、gRPC、WebSocket。
- 身份认证、授权、会话、任务队列、文件服务。
- Java/Spring、Python/FastAPI/Django、Go、Node.js/NestJS、.NET、PHP/Laravel、Rust。

## 9.2 服务架构

- 单体、微服务、模块化服务、Serverless、BFF。
- 服务发现、配置中心、API 网关、服务网格。
- 消息队列、事件总线、异步任务、工作流。
- 分布式事务、幂等、重试、熔断、限流。

## 9.3 分布式系统原理

- CAP、BASE、一致性模型、共识算法。
- Raft、Paxos、复制、分片、故障恢复。
- 缓存、负载均衡、容错、高可用、可观测性。

**项目入口**

- [Spring Boot](https://github.com/spring-projects/spring-boot)（[框架] Java 后端）
- [FastAPI](https://github.com/fastapi/fastapi)（[框架] Python API）
- [Django](https://github.com/django/django)（[框架] Python Web）
- [Gin](https://github.com/gin-gonic/gin)（[框架] Go Web）
- [NestJS](https://github.com/nestjs/nest)（[框架] Node.js 服务端）
- [gRPC](https://github.com/grpc/grpc)（[框架] RPC）
- [NATS](https://github.com/nats-io/nats-server)（[工具] 消息系统）
- [etcd](https://github.com/etcd-io/etcd)（[工具] 分布式键值存储）

# 10. 数据库、数据建模与数据工程

## 10.1 数据库类型

- 关系型：PostgreSQL、MySQL、MariaDB、SQLite、SQL Server。
- 键值/缓存：Redis、Valkey。
- 文档型：MongoDB、CouchDB。
- 搜索引擎：Elasticsearch、OpenSearch、Meilisearch。
- 列式/分析型：ClickHouse、DuckDB、Druid。
- 时序：TimescaleDB、InfluxDB。
- 图数据库：Neo4j、NebulaGraph、ArangoDB。
- 向量数据库：Milvus、Qdrant、Weaviate、Chroma、pgvector。
- NewSQL/分布式 SQL：TiDB、CockroachDB、YugabyteDB。

## 10.2 数据库原理

- 数据模型、范式、ER 图、主键/外键、事务。
- ACID、隔离级别、MVCC、锁、索引、查询优化。
- WAL、备份恢复、复制、高可用、分区分片。
- SQL、NoSQL、HTAP、OLTP、OLAP。

## 10.3 数据工程

- ETL/ELT、数据仓库、数据湖、Lakehouse。
- 批处理、流处理、CDC、数据质量、数据血缘。
- Spark、Flink、Kafka、Airflow、dbt、Dagster。
- 数据目录、元数据、治理、权限与脱敏。

**项目入口**

- [PostgreSQL](https://github.com/postgres/postgres)（[源码] 关系数据库）
- [DuckDB](https://github.com/duckdb/duckdb)（[工具] 嵌入式分析数据库）
- [Redis](https://github.com/redis/redis)（[源码] 内存数据结构服务）
- [ClickHouse](https://github.com/ClickHouse/ClickHouse)（[源码] OLAP 数据库）
- [Apache Kafka](https://github.com/apache/kafka)（[平台] 事件流）
- [Apache Spark](https://github.com/apache/spark)（[平台] 大规模数据处理）
- [Apache Flink](https://github.com/apache/flink)（[平台] 流处理）
- [dbt Core](https://github.com/dbt-labs/dbt-core)（[工具] 数据转换）

# 11. 计算机网络与通信技术

## 11.1 网络基础

- OSI、TCP/IP、以太网、IP、子网、路由、交换。
- TCP、UDP、QUIC、HTTP/1.1、HTTP/2、HTTP/3。
- DNS、DHCP、NAT、ARP、ICMP、TLS。
- IPv4/IPv6、VPN、代理、CDN、负载均衡。

## 11.2 网络工程

- 路由交换、无线网络、Wi-Fi、蓝牙。
- SDN、NFV、软件定义网络。
- 数据中心网络、光纤、5G/6G、卫星互联网。
- 网络监控、抓包、故障诊断。

## 11.3 网络编程

- Socket、异步 I/O、网络协议设计。
- WebSocket、WebRTC、P2P、实时通信。

**项目入口**

- [Computer Networking: A Top-Down Approach](https://gaia.cs.umass.edu/kurose_ross/index.php)（[学习] 网络教材）
- [Wireshark](https://github.com/wireshark/wireshark)（[工具] 网络协议分析）
- [nmap](https://github.com/nmap/nmap)（[工具] 网络发现与审计）
- [Caddy](https://github.com/caddyserver/caddy)（[工具] Web 服务器）
- [MikroTik RouterOS](https://mikrotik.com/)（[工具] 网络设备生态）

# 12. 网络安全、隐私与数字信任

## 12.1 安全基础

- CIA：机密性、完整性、可用性。
- 威胁建模、攻击面、风险评估、安全开发生命周期。
- 身份认证、授权、MFA、RBAC、ABAC、零信任。
- 密码学：对称/非对称加密、哈希、签名、证书、PKI。

## 12.2 应用与系统安全

- OWASP Top 10、注入、XSS、CSRF、SSRF、越权。
- 安全编码、依赖漏洞、密钥管理、供应链安全。
- 主机安全、容器安全、云安全、终端安全。
- 漏洞研究、渗透测试、数字取证与应急响应（仅在授权环境学习）。

## 12.3 隐私与合规

- 数据最小化、匿名化、脱敏、隐私计算。
- 差分隐私、联邦学习、安全多方计算。
- 软件许可证、数据版权、AI 数据治理。

**项目入口**

- [OWASP Cheat Sheet Series](https://github.com/OWASP/CheatSheetSeries)（[学习] 安全开发指南）
- [OWASP Juice Shop](https://github.com/juice-shop/juice-shop)（[靶场] 安全学习）
- [Metasploit Framework](https://github.com/rapid7/metasploit-framework)（[工具] 授权安全测试）
- [OpenSSL](https://github.com/openssl/openssl)（[源码] 密码学与 TLS）
- [Trivy](https://github.com/aquasecurity/trivy)（[工具] 漏洞与配置扫描）

# 13. 云计算、云原生与基础设施

## 13.1 云计算基础

- IaaS、PaaS、SaaS、FaaS。
- 公有云、私有云、混合云、多云。
- 虚拟化、虚拟机、容器、边缘云。

## 13.2 容器与编排

- Docker、Podman、containerd、OCI。
- Kubernetes、Helm、Kustomize、Operators。
- Service Mesh：Istio、Linkerd。
- 存储编排、网络插件、Ingress、Gateway API。

## 13.3 基础设施自动化

- Terraform、OpenTofu、Ansible、Pulumi。
- GitOps、Argo CD、Flux。
- Serverless、函数计算、边缘计算。

**项目入口**

- [Kubernetes](https://github.com/kubernetes/kubernetes)（[平台] 容器编排）
- [Docker](https://github.com/moby/moby)（[平台] 容器技术）
- [Podman](https://github.com/containers/podman)（[工具] 容器管理）
- [OpenTofu](https://github.com/opentofu/opentofu)（[工具] 基础设施即代码）
- [Ansible](https://github.com/ansible/ansible)（[工具] 自动化运维）
- [Argo CD](https://github.com/argoproj/argo-cd)（[工具] GitOps 部署）
- [K3s](https://github.com/k3s-io/k3s)（[平台] 轻量 Kubernetes）

# 14. DevOps、SRE、测试与质量工程

## 14.1 DevOps 与交付

- CI/CD、流水线、构建、测试、发布、回滚。
- GitHub Actions、GitLab CI、Jenkins、Buildkite。
- 制品库、镜像仓库、版本发布、变更管理。

## 14.2 SRE 与可观测性

- 指标、日志、链路追踪、Profile。
- SLI、SLO、SLA、错误预算、容量规划。
- Prometheus、Grafana、OpenTelemetry、Loki、Jaeger。
- 告警、故障演练、事故复盘、灾备。

## 14.3 软件测试

- 单元、集成、端到端、契约、回归、验收测试。
- 性能、压力、负载、稳定性、安全测试。
- 自动化测试、Mock、测试数据、覆盖率。
- 静态分析、Lint、格式化、代码质量门禁。

**项目入口**

- [GitHub Actions](https://github.com/features/actions)（[平台] CI/CD）
- [Jenkins](https://github.com/jenkinsci/jenkins)（[工具] 自动化流水线）
- [Prometheus](https://github.com/prometheus/prometheus)（[工具] 监控）
- [Grafana](https://github.com/grafana/grafana)（[工具] 可观测性）
- [OpenTelemetry](https://github.com/open-telemetry)（[标准/工具] 遥测）
- [Playwright](https://github.com/microsoft/playwright)（[工具] 浏览器自动化测试）
- [pytest](https://github.com/pytest-dev/pytest)（[工具] Python 测试）

# 15. 移动、桌面、跨平台与应用开发

## 15.1 移动应用

- Android、Kotlin、Jetpack Compose。
- iOS、Swift、SwiftUI。
- Flutter、React Native、.NET MAUI、KMP。
- 小程序、PWA、超级应用生态。

## 15.2 桌面应用

- 原生：WinUI、WPF、AppKit、SwiftUI、GTK、Qt。
- 跨平台：Electron、Tauri、Flutter、Qt。
- 本地服务、嵌入式数据库、自动更新、签名与分发。

## 15.3 应用架构

- 客户端/服务器、离线优先、本地优先、同步冲突处理。
- 插件系统、扩展机制、文件格式适配器。
- 多用户、权限、局域网服务、跨设备同步。

**项目入口**

- [Flutter](https://github.com/flutter/flutter)（[框架] 多端 UI）
- [React Native](https://github.com/facebook/react-native)（[框架] 跨平台移动应用）
- [Tauri](https://github.com/tauri-apps/tauri)（[框架] 桌面应用）
- [Electron](https://github.com/electron/electron)（[框架] 桌面应用）
- [Qt](https://github.com/qt/qtbase)（[框架] 跨平台 UI）
- [Kotlin Multiplatform](https://github.com/JetBrains/kotlin)（[框架] 多端共享代码）

# 16. 游戏开发、图形学与数字内容技术

## 16.1 游戏开发

- 游戏设计、玩法系统、关卡、数值、物理、动画。
- Unity、Unreal Engine、Godot、Bevy。
- 客户端、服务器、联机同步、反作弊。
- 游戏 AI、NPC、程序化生成。

## 16.2 计算机图形学

- 线性代数、几何、光栅化、光线追踪。
- 着色器、材质、纹理、PBR、全局光照。
- OpenGL、Vulkan、DirectX、Metal、WebGPU。
- 3D 模型、骨骼动画、渲染管线。

## 16.3 数字内容生产

- 2D/3D 建模、雕刻、绑定、动画、合成。
- Blender、OpenUSD、glTF、材质与资产管理。
- CAD、CAE、BIM、数字孪生、虚拟制作。

**项目入口**

- [Godot](https://github.com/godotengine/godot)（[引擎] 开源游戏引擎）
- [Bevy](https://github.com/bevyengine/bevy)（[引擎] Rust 游戏引擎）
- [Blender](https://github.com/blender/blender)（[工具] 3D 创作）
- [three.js](https://github.com/mrdoob/three.js)（[框架] Web 3D）
- [OpenUSD](https://github.com/PixarAnimationStudios/OpenUSD)（[标准/工具] 3D 场景描述）
- [Khronos glTF](https://github.com/KhronosGroup/glTF)（[标准] 3D 资产格式）

# 17. 嵌入式、物联网、机器人与边缘计算

## 17.1 嵌入式系统

- MCU、SoC、ARM Cortex-M、RISC-V。
- C/C++/Rust、Bootloader、驱动、RTOS。
- UART、I2C、SPI、CAN、USB、GPIO、PWM。
- STM32、ESP32、Arduino、树莓派。

## 17.2 物联网

- 传感器、执行器、设备管理、边缘网关。
- MQTT、CoAP、OPC UA、Matter、LoRaWAN。
- 设备身份、OTA、遥测、时序数据。

## 17.3 机器人与自动驾驶

- ROS/ROS 2、SLAM、定位、导航、运动规划。
- 机械臂、视觉感知、传感器融合。
- 仿真、数字孪生、边缘 AI 推理。

**项目入口**

- [Zephyr](https://github.com/zephyrproject-rtos/zephyr)（[框架] RTOS）
- [ESP-IDF](https://github.com/espressif/esp-idf)（[工具链] ESP32 开发）
- [Arduino](https://github.com/arduino/Arduino)（[生态] 创客开发）
- [ROS 2](https://github.com/ros2/ros2)（[平台] 机器人软件）
- [MicroPython](https://github.com/micropython/micropython)（[运行时] 微控制器 Python）

# 18. 人工智能总论与数学基础

> **AI 是本知识库的重点主轴。** AI 不应只作为“前沿技术”下的一个小章节，而应拆成从数学、数据、模型、训练、推理、Agent 到产品工程的完整技术生态。

## 18.1 人工智能全景

- 人工智能（AI）：让机器执行感知、推理、学习、决策等任务。
- 符号主义 AI、专家系统、搜索与规划。
- 机器学习（ML）、深度学习（DL）、生成式 AI（GenAI）。
- 判别式模型与生成式模型；专用模型与基础模型。
- 狭义 AI、通用人工智能（AGI）研究与评估。

## 18.2 AI 数学与基础概念

- 线性代数、概率统计、微积分、优化、信息论。
- 向量、张量、损失函数、梯度、反向传播。
- 训练集/验证集/测试集、过拟合、泛化、正则化。
- 参数、超参数、Embedding、Token、上下文窗口。

## 18.3 AI 研究与资源平台

- 论文：arXiv、会议论文、技术报告。
- 模型与数据：Hugging Face、ModelScope、Kaggle。
- 评测：基准数据集、排行榜、人工评估、红队测试。

**入口**

- [Hugging Face](https://github.com/huggingface)（[平台] 模型、数据集、工具生态）
- [Papers with Code](https://github.com/paperswithcode)（[资源] 论文与代码索引）
- [AI for Beginners](https://github.com/microsoft/AI-For-Beginners)（[学习] AI 入门课程）
- [Dive into Deep Learning](https://github.com/d2l-ai/d2l-zh)（[学习] 动手学深度学习中文）
- [Made With ML](https://github.com/GokuMohandas/Made-With-ML)（[学习] 机器学习工程）

# 19. 机器学习与传统 AI

## 19.1 机器学习范式

- 监督学习：分类、回归。
- 无监督学习：聚类、降维、异常检测、关联规则。
- 半监督、自监督、弱监督学习。
- 强化学习：状态、动作、奖励、策略、价值函数。
- 在线学习、迁移学习、元学习、主动学习。

## 19.2 经典算法

- 线性/逻辑回归、决策树、随机森林、梯度提升、XGBoost。
- SVM、KNN、朴素贝叶斯、聚类、PCA。
- Q-Learning、DQN、PPO 等强化学习方法。

## 19.3 机器学习工程流程

- 数据采集、清洗、标注、特征工程。
- 模型训练、交叉验证、超参数搜索。
- 准确率、精确率、召回率、F1、AUC、混淆矩阵。
- 模型解释、偏差、公平性、数据漂移。

**项目入口**

- [scikit-learn](https://github.com/scikit-learn/scikit-learn)（[框架] 传统机器学习）
- [XGBoost](https://github.com/dmlc/xgboost)（[框架] 梯度提升）
- [LightGBM](https://github.com/microsoft/LightGBM)（[框架] 高效 GBDT）
- [CatBoost](https://github.com/catboost/catboost)（[框架] 类别特征学习）
- [Gymnasium](https://github.com/Farama-Foundation/Gymnasium)（[工具] 强化学习环境）
- [Stable-Baselines3](https://github.com/DLR-RM/stable-baselines3)（[框架] 强化学习算法）

# 20. 深度学习与神经网络

## 20.1 神经网络基础

- 感知器、前馈网络、激活函数、损失函数。
- 反向传播、梯度下降、优化器、初始化。
- Batch、Epoch、Learning Rate、Dropout、Normalization。

## 20.2 主要网络结构

- CNN：图像、局部特征。
- RNN、LSTM、GRU：序列建模。
- Transformer：注意力机制与序列建模。
- GNN：图结构数据。
- Diffusion、GAN、VAE：生成模型。
- MoE：混合专家模型。

## 20.3 深度学习工程

- GPU 加速、混合精度、分布式训练。
- 数据并行、模型并行、流水线并行。
- Checkpoint、实验追踪、可复现性。

**项目入口**

- [PyTorch](https://github.com/pytorch/pytorch)（[框架] 深度学习）
- [TensorFlow](https://github.com/tensorflow/tensorflow)（[框架] 深度学习）
- [JAX](https://github.com/jax-ml/jax)（[框架] 高性能数值计算）
- [Keras](https://github.com/keras-team/keras)（[框架] 高层深度学习 API）
- [MindSpore](https://github.com/mindspore-ai/mindspore)（[框架] 深度学习）
- [PaddlePaddle](https://github.com/PaddlePaddle/Paddle)（[框架] 深度学习）

# 21. 大语言模型与生成式 AI

## 21.1 LLM 基础概念

- Token、Tokenizer、Embedding、位置编码。
- Transformer、Attention、Self-Attention、KV Cache。
- Encoder、Decoder、Encoder-Decoder。
- 预训练、指令微调、偏好对齐、推理。
- 上下文窗口、幻觉、涌现能力、模型压缩。

## 21.2 模型类型与架构

- Dense、MoE；Decoder-only、Encoder-only。
- Base、Instruct/Chat、Reasoning、Code、Multimodal。
- 开放权重模型与闭源 API 模型。
- 小语言模型（SLM）、端侧模型、领域模型。

## 21.3 生成式 AI

- 文本生成、摘要、翻译、问答、信息抽取。
- 图像生成：Diffusion、DiT、ControlNet、LoRA。
- 音频生成、音乐生成、语音合成。
- 视频生成、3D 生成、世界模型研究。

## 21.4 模型使用与提示工程

- Prompt、System Prompt、Few-shot、结构化输出。
- JSON Schema、函数调用、约束解码。
- 上下文管理、长文本处理、提示注入防护。

**项目入口**

- [Transformers](https://github.com/huggingface/transformers)（[框架] 模型加载与训练）
- [Llama](https://github.com/meta-llama)（[模型生态] 开放模型）
- [Qwen](https://github.com/QwenLM)（[模型生态] 通义千问）
- [DeepSeek](https://github.com/deepseek-ai)（[模型生态] DeepSeek）
- [llama.cpp](https://github.com/ggml-org/llama.cpp)（[推理] 本地模型推理）
- [Ollama](https://github.com/ollama/ollama)（[工具] 本地模型运行）
- [GPT4All](https://github.com/nomic-ai/gpt4all)（[工具] 本地 LLM 应用）
- [Hugging Face Tokenizers](https://github.com/huggingface/tokenizers)（[工具] Tokenizer）

# 22. AI 数据工程、知识库与 RAG

## 22.1 数据准备

- 文档解析：PDF、Office、HTML、Markdown、代码、图片。
- OCR、版面分析、表格提取、音视频转写。
- 清洗、去重、切分、元数据、权限过滤。
- 多模态数据、合成数据、数据标注。

## 22.2 Embedding 与检索

- 文本向量化、稠密检索、稀疏检索、混合检索。
- 向量索引、ANN、HNSW、IVF、量化。
- BM25、重排序（Reranker）、查询改写。
- 语义搜索、关键词搜索、知识图谱检索。

## 22.3 RAG 架构

- 基础 RAG、Advanced RAG、Agentic RAG。
- 文档摄取、索引构建、召回、重排、生成、引用。
- GraphRAG、知识图谱增强、结构化数据 RAG。
- 多租户、访问控制、增量更新、评估与观测。

## 22.4 知识库产品与解析工具

- RAGFlow、AnythingLLM、Dify、Open WebUI、Khoj。
- Unstructured、Docling、Marker、MinerU 等文档解析生态。

**项目入口**

- [RAGFlow](https://github.com/infiniflow/ragflow)（[平台] 文档理解与 RAG）
- [AnythingLLM](https://github.com/Mintplex-Labs/anything-llm)（[平台] 本地/团队知识库与 LLM 工作区）
- [Dify](https://github.com/langgenius/dify)（[平台] LLM 应用与工作流）
- [LlamaIndex](https://github.com/run-llama/llama_index)（[框架] 数据连接与 RAG）
- [LangChain](https://github.com/langchain-ai/langchain)（[框架] LLM 应用开发）
- [Haystack](https://github.com/deepset-ai/haystack)（[框架] 搜索与 RAG）
- [Qdrant](https://github.com/qdrant/qdrant)（[数据库] 向量检索）
- [Milvus](https://github.com/milvus-io/milvus)（[数据库] 向量数据库）
- [Weaviate](https://github.com/weaviate/weaviate)（[数据库] 向量数据库）
- [Chroma](https://github.com/chroma-core/chroma)（[数据库] 向量数据库）
- [Docling](https://github.com/docling-project/docling)（[工具] 文档解析）
- [Unstructured](https://github.com/Unstructured-IO/unstructured)（[工具] 非结构化数据处理）
- [MinerU](https://github.com/opendatalab/MinerU)（[工具] PDF/文档解析）

# 23. AI Agent、工具调用与多智能体

## 23.1 Agent 基础

- Agent、环境、目标、状态、规划、行动、反馈。
- ReAct、Plan-and-Execute、Reflection。
- 短期记忆、长期记忆、工作记忆、状态管理。
- 工具调用、函数调用、浏览器、代码执行、文件操作。

## 23.2 Agent 系统架构

- 单 Agent、多 Agent、层级 Agent、协作 Agent。
- 路由、任务分解、调度、消息协议、共享状态。
- 人类审批（Human-in-the-loop）、权限边界、沙箱。
- 失败恢复、重试、幂等、轨迹记录、可观测性。

## 23.3 工具与协议生态

- MCP（模型上下文协议）、A2A（Agent 间协作协议）等互操作方向。
- Tool Calling、插件、Skills、工作流、API。
- 浏览器自动化、桌面自动化、计算机使用（Computer Use）。

## 23.4 Agent 评测与安全

- 任务成功率、工具选择准确率、步骤效率、成本。
- 提示注入、工具滥用、越权、数据泄露。
- 沙箱执行、最小权限、操作确认、审计日志。

**项目入口**

- [LangGraph](https://github.com/langchain-ai/langgraph)（[框架] 有状态 Agent 工作流）
- [Microsoft AutoGen](https://github.com/microsoft/autogen)（[框架] 多 Agent）
- [CrewAI](https://github.com/crewAIInc/crewAI)（[框架] 多 Agent 协作）
- [OpenAI Agents SDK](https://github.com/openai/openai-agents-python)（[SDK] Agent 开发）
- [MCP Python SDK](https://github.com/modelcontextprotocol/python-sdk)（[协议 SDK] MCP 服务端）
- [MCP Servers](https://github.com/modelcontextprotocol/servers)（[示例] MCP 服务）
- [Browser Use](https://github.com/browser-use/browser-use)（[工具] 浏览器 Agent）
- [Playwright](https://github.com/microsoft/playwright)（[工具] 浏览器自动化）

# 24. AI 模型训练、微调、评测与对齐

## 24.1 训练流程

- 数据集构建、预训练、继续预训练、监督微调（SFT）。
- LoRA、QLoRA、Adapter、全量微调。
- RLHF、DPO、PPO、GRPO 等对齐/优化路线。
- 分布式训练、检查点、实验追踪。

## 24.2 模型评测

- 通用能力、推理、数学、代码、知识、长上下文。
- 多语言、多模态、安全性、鲁棒性。
- 自动评测、人工评测、基准污染与数据泄漏。
- 领域评测、线上 A/B 测试、回归测试。

## 24.3 模型压缩与优化

- 量化：INT8、INT4、FP8、GGUF 等格式/路线。
- 剪枝、蒸馏、稀疏化、低秩分解。
- 推测解码、缓存优化、批处理。

**项目入口**

- [TRL](https://github.com/huggingface/trl)（[框架] 微调与对齐）
- [PEFT](https://github.com/huggingface/peft)（[工具] 参数高效微调）
- [Axolotl](https://github.com/axolotl-ai-cloud/axolotl)（[工具] LLM 微调）
- [LLaMA-Factory](https://github.com/hiyouga/LLaMA-Factory)（[工具] 模型微调）
- [Unsloth](https://github.com/unslothai/unsloth)（[工具] 高效微调）
- [DeepSpeed](https://github.com/deepspeedai/DeepSpeed)（[框架] 分布式训练优化）
- [ veRL ](https://github.com/volcengine/verl)（[框架] 强化学习训练）
- [lm-evaluation-harness](https://github.com/EleutherAI/lm-evaluation-harness)（[评测] LLM 评估）
- [OpenCompass](https://github.com/open-compass/opencompass)（[评测] 大模型评测）

# 25. AI 推理、部署、服务与算力基础设施

## 25.1 推理引擎

- Transformers、vLLM、SGLang、TensorRT-LLM、llama.cpp。
- Prefill/Decode、KV Cache、Continuous Batching。
- 张量并行、流水线并行、请求调度。

## 25.2 模型服务

- OpenAI-compatible API、模型网关、负载均衡。
- 多模型路由、限流、鉴权、配额、计费。
- GPU 资源调度、弹性扩缩容、推理监控。

## 25.3 本地模型与端侧部署

- Ollama、LM Studio、llama.cpp、MLX。
- GGUF、safetensors、ONNX、Core ML、ExecuTorch。
- Mac Apple Silicon、NVIDIA GPU、AMD GPU、CPU 推理。
- 离线部署、局域网模型服务、隐私与数据隔离。

**项目入口**

- [vLLM](https://github.com/vllm-project/vllm)（[推理引擎] 高吞吐 LLM 服务）
- [SGLang](https://github.com/sgl-project/sglang)（[推理引擎] 结构化生成与服务）
- [TensorRT-LLM](https://github.com/NVIDIA/TensorRT-LLM)（[推理引擎] NVIDIA 优化）
- [llama.cpp](https://github.com/ggml-org/llama.cpp)（[推理引擎] CPU/GPU 本地推理）
- [MLX](https://github.com/ml-explore/mlx)（[框架] Apple Silicon 机器学习）
- [Ollama](https://github.com/ollama/ollama)（[工具] 本地模型管理）
- [LocalAI](https://github.com/mudler/LocalAI)（[平台] 本地兼容 API 服务）
- [Open WebUI](https://github.com/open-webui/open-webui)（[平台] 本地/自托管 AI 界面）

# 26. 多模态 AI：视觉、语音、音频与视频

## 26.1 计算机视觉

- 图像分类、目标检测、分割、OCR、姿态估计。
- ViT、CLIP、视觉语言模型（VLM）。
- 图像理解、图像生成、图像编辑、视频理解。

## 26.2 语音与音频

- ASR 语音识别、TTS 语音合成、说话人识别。
- 声学模型、声码器、语音增强、音乐理解与生成。
- 实时语音、语音对话、音频事件识别。

## 26.3 视频与 3D

- 视频理解、视频生成、动作识别、时序建模。
- NeRF、Gaussian Splatting、点云、3D 资产生成。
- 空间智能、机器人视觉、世界模型。

**项目入口**

- [OpenCV](https://github.com/opencv/opencv)（[工具] 计算机视觉）
- [Ultralytics](https://github.com/ultralytics/ultralytics)（[框架] YOLO 视觉模型）
- [PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR)（[工具] OCR）
- [Whisper](https://github.com/openai/whisper)（[模型] 语音识别）
- [whisper.cpp](https://github.com/ggml-org/whisper.cpp)（[工具] 本地语音识别）
- [Coqui TTS](https://github.com/coqui-ai/TTS)（[工具] 语音合成）
- [ComfyUI](https://github.com/comfyanonymous/ComfyUI)（[工具] 节点式生成工作流）
- [Stable Diffusion WebUI](https://github.com/AUTOMATIC1111/stable-diffusion-webui)（[工具] 图像生成界面）
- [OpenVoice](https://github.com/myshell-ai/OpenVoice)（[项目] 语音克隆/生成研究）

# 27. AI 编程、软件工程智能化与自动化

## 27.1 AI 编程形态

- 代码补全、代码解释、生成、重构、测试生成。
- AI IDE、代码 Agent、终端 Agent、仓库级 Agent。
- Spec-driven Development、Plan/Act、代码审查 Agent。
- 多文件修改、上下文索引、代码库问答。

## 27.2 软件工程自动化

- 需求转代码、设计稿转 UI、API 生成。
- 自动化测试、缺陷定位、依赖升级、迁移改造。
- Issue → 分析 → 修改 → 测试 → PR 的自动化链路。
- 人工审核、沙箱、权限、回滚、审计。

## 27.3 AI 开发工具生态

- IDE：VS Code + AI 扩展、Cursor、Windsurf、各类 AI IDE。
- Agent 编程：OpenHands、SWE-agent、Aider、Cline 等。
- 代码索引、语义搜索、仓库理解、MCP 工具接入。

**项目入口**

- [Continue](https://github.com/continuedev/continue)（[工具] IDE AI 助手）
- [Cline](https://github.com/cline/cline)（[工具] IDE Agent）
- [Aider](https://github.com/Aider-AI/aider)（[工具] 终端结对编程）
- [OpenHands](https://github.com/All-Hands-AI/OpenHands)（[平台] 软件开发 Agent）
- [SWE-agent](https://github.com/SWE-agent/SWE-agent)（[研究/工具] 自动修复 GitHub Issue）
- [Repo-level Code Search](https://github.com/grepai/grepai)（[工具] 代码语义搜索）
- [ aider-chat ](https://github.com/Aider-AI/aider)（[工具] 仓库级 AI 编程）

# 28. AI 应用开发框架与平台生态

## 28.1 应用开发框架

- LangChain、LlamaIndex、Haystack、Semantic Kernel。
- Agent 工作流、可视化编排、提示词管理。
- 模型 API 适配、模型路由、缓存、Fallback。

## 28.2 AI 应用平台

- Dify、Flowise、Langflow、n8n。
- Open WebUI、LibreChat、AnythingLLM。
- 企业知识助手、客服、智能搜索、数据分析助手。

## 28.3 AI 应用工程

- 前后端、鉴权、多租户、日志、成本控制。
- Prompt/模型/数据版本管理。
- 评估、反馈、观测、隐私与安全。

**项目入口**

- [Dify](https://github.com/langgenius/dify)（[平台] AI 应用开发）
- [Flowise](https://github.com/FlowiseAI/Flowise)（[平台] 可视化 LLM 工作流）
- [Langflow](https://github.com/langflow-ai/langflow)（[平台] AI 流程编排）
- [n8n](https://github.com/n8n-io/n8n)（[平台] 自动化工作流）
- [Semantic Kernel](https://github.com/microsoft/semantic-kernel)（[SDK] AI 应用编排）
- [LiteLLM](https://github.com/BerriAI/litellm)（[工具] 多模型 API 网关）
- [Portkey](https://github.com/Portkey-AI/gateway)（[工具] LLM 网关）

# 29. AI 创作工具与内容生产

## 29.1 文本与知识内容

- 写作、翻译、摘要、研究助手、知识整理。
- 演示文稿、表格、报告、营销内容生成。
- 内容审核、事实核查、版权与溯源。

## 29.2 图像与设计

- 文生图、图生图、局部重绘、ControlNet、LoRA。
- UI/UX 设计、图标、插画、海报、品牌视觉。
- 3D 资产生成、纹理生成、材质辅助。

## 29.3 音频、音乐与视频

- TTS、配音、音乐生成、音频编辑。
- 文生视频、图生视频、数字人、视频剪辑。
- 字幕、翻译、配音、多语言本地化。

**项目入口**

- [ComfyUI](https://github.com/comfyanonymous/ComfyUI)（[工具] 生成式 AI 节点工作流）
- [InvokeAI](https://github.com/invoke-ai/InvokeAI)（[工具] 图像生成创作）
- [Fooocus](https://github.com/lllyasviel/Fooocus)（[工具] 简化图像生成）
- [Open-Sora](https://github.com/hpcaitech/Open-Sora)（[研究] 视频生成）
- [Audacity](https://github.com/audacity/audacity)（[工具] 音频编辑）
- [字幕工具 Subtitle Edit](https://github.com/SubtitleEdit/subtitleedit)（[工具] 字幕制作）

# 30. 数据科学、统计分析与商业智能

## 30.1 数据科学

- Python、R、NumPy、Pandas、Polars。
- Jupyter、数据清洗、探索性分析、可视化。
- 统计建模、因果推断、实验设计、时间序列。

## 30.2 商业智能

- 指标体系、数据看板、自助分析、报表。
- Metabase、Superset、Redash、Evidence。
- 数据仓库、语义层、指标治理。

## 30.3 数据应用

- 推荐系统、搜索排序、用户画像、预测分析。
- 数据产品、增长分析、A/B 测试。

**项目入口**

- [Pandas](https://github.com/pandas-dev/pandas)（[工具] 数据分析）
- [Polars](https://github.com/pola-rs/polars)（[工具] 高性能 DataFrame）
- [Jupyter](https://github.com/jupyter/notebook)（[工具] 交互式计算）
- [Apache Superset](https://github.com/apache/superset)（[平台] BI）
- [Metabase](https://github.com/metabase/metabase)（[平台] 自助分析）
- [Evidence](https://github.com/evidence-dev/evidence)（[工具] 数据应用与报告）

# 31. 区块链、密码经济与 Web3

## 31.1 基础原理

- 哈希、数字签名、非对称密码学。
- 分布式账本、共识机制、智能合约。
- 公链、联盟链、Layer 1/Layer 2。

## 31.2 开发生态

- Solidity、Rust 合约开发。
- EVM、钱包、节点、索引器、预言机。
- 去中心化存储、身份、DAO。

## 31.3 风险与治理

- 合约审计、密钥管理、经济攻击。
- 隐私、监管、资产风险与安全教育。

**项目入口**

- [Ethereum](https://github.com/ethereum)（[生态] 以太坊）
- [Bitcoin](https://github.com/bitcoin/bitcoin)（[源码] 比特币核心）
- [Solidity](https://github.com/ethereum/solidity)（[语言] 智能合约）
- [Foundry](https://github.com/foundry-rs/foundry)（[工具] 合约开发测试）
- [Hyperledger Fabric](https://github.com/hyperledger/fabric)（[平台] 企业区块链）

# 32. 量子计算与前沿计算

## 32.1 量子计算

- Qubit、叠加、纠缠、测量、量子门。
- 量子线路、量子算法、量子模拟。
- 量子纠错、噪声中等规模量子设备（NISQ）。

## 32.2 新型计算

- 神经形态计算、光子计算、存算一体。
- DNA 计算、类脑计算、可逆计算。
- 量子机器学习研究。

**项目入口**

- [Qiskit](https://github.com/Qiskit)（[工具] 量子计算）
- [Cirq](https://github.com/quantumlib/Cirq)（[框架] 量子线路）
- [PennyLane](https://github.com/PennyLaneAI/pennylane)（[框架] 量子机器学习）

# 33. 行业信息化与垂直领域技术

## 33.1 企业数字化

- ERP、CRM、SCM、OA、HRM、MES、PLM。
- BPM、低代码/无代码、企业集成、主数据管理。
- 身份治理、审计、数据中台、业务中台。

## 33.2 行业技术

- 金融科技：支付、风控、交易、合规、区块链。
- 医疗健康 IT：医疗信息系统、医学影像、健康数据互操作。
- 工业互联网：工业协议、MES、SCADA、数字孪生。
- 教育科技：LMS、在线教育、智能辅导。
- 智慧城市、交通、能源、农业、零售、物流。
- 科学计算、生命科学、生物信息、天文与地理信息系统（GIS）。

## 33.3 企业开源应用

- 内容管理、协同办公、知识管理、文件管理。
- ERP/CRM、工单、客服、项目管理。
- 身份认证、低代码平台、数据集成。

**项目入口**

- [ERPNext](https://github.com/frappe/erpnext)（[平台] ERP）
- [Odoo](https://github.com/odoo/odoo)（[平台] 企业管理）
- [Moodle](https://github.com/moodle/moodle)（[平台] 学习管理）
- [OpenProject](https://github.com/opf/openproject)（[平台] 项目管理）
- [Nextcloud](https://github.com/nextcloud/server)（[平台] 文件与协作）
- [Keycloak](https://github.com/keycloak/keycloak)（[工具] 身份与访问管理）
- [NocoDB](https://github.com/nocodb/nocodb)（[平台] 无代码数据库界面）

# 34. 开源生态、项目发现与技术情报

## 34.1 开源协作基础

- Git、GitHub/GitLab、Issue、PR、Release、Fork。
- 开源许可证：MIT、Apache-2.0、GPL、AGPL、BSD。
- 贡献指南、行为准则、维护者、社区治理。
- 软件物料清单（SBOM）、依赖与供应链安全。

## 34.2 项目发现与趋势追踪

- GitHub Trending、Topics、Collections、Awesome Lists。
- Papers with Code、Hugging Face、OpenML、Kaggle。
- CNCF Landscape、独立技术博客、技术会议。
- Star/Fork 不能单独代表质量；还需检查活跃度、Issue、Release、文档、许可证。

## 34.3 导航站与项目清单

- [awesome](https://github.com/sindresorhus/awesome)（[导航] Awesome 列表总入口）
- [Awesome Lists](https://github.com/topics/awesome-list)（[导航] 专题清单）
- [public-apis](https://github.com/public-apis/public-apis)（[导航] 公共 API）
- [free-for-dev](https://github.com/ripienaar/free-for-dev)（[导航] 开发者免费资源）
- [EbookFoundation/free-programming-books](https://github.com/EbookFoundation/free-programming-books)（[导航] 编程书籍）
- [CNCF Landscape](https://landscape.cncf.io/)（[导航] 云原生生态地图）
- [GitHub Explore](https://github.com/explore)（[导航] GitHub 项目发现）
- [Hugging Face Spaces](https://huggingface.co/spaces)（[导航] AI Demo 与应用）

# 35. IT 学习资源、课程、教材与知识体系

## 35.1 系统课程

- 计算机科学导论、编程入门、计算机组成、操作系统、网络。
- 数据结构与算法、数据库、编译原理、软件工程。
- AI/ML/DL/LLM、云原生、安全、数据工程。

## 35.2 经典课程与公开课

- MIT OpenCourseWare、Stanford Online、Harvard CS50。
- Berkeley CS、CMU、Princeton、University of Helsinki。
- 国内高校公开课与国家精品课程资源。

## 35.3 学习方式

- 先修路线、课程地图、教材版本、实验、项目、考试。
- 以项目驱动学习：概念 → 小练习 → 可运行项目 → 阅读源码 → 参与贡献。
- 建立术语表、知识卡片、概念关系图、错题与实验记录。

**项目入口**

- [OSSU Computer Science](https://github.com/ossu/computer-science)（[课程地图]）
- [TeachYourselfCS](https://teachyourselfcs.com/)（[学习路线]）
- [freeCodeCamp](https://github.com/freeCodeCamp/freeCodeCamp)（[课程]）
- [The Odin Project](https://github.com/TheOdinProject)（[课程]）
- [Full Stack Open](https://github.com/fullstack-hy2020/fullstack-hy2020.github.io)（[课程] 全栈开发）
- [CS自学指南](https://github.com/PKUFlyingPig/cs-self-learning)（[学习路线] 中文计算机自学指南）
- [CS-Notes](https://github.com/CyC2018/CS-Notes)（[笔记] 计算机基础）
- [Hello 算法](https://github.com/krahets/hello-algo)（[学习] 图解算法）

# 36. 技术职业发展、产品化与商业实践

## 36.1 技术岗位地图

- 前端、后端、全栈、移动端、桌面端。
- 算法工程师、机器学习工程师、LLM 应用工程师、AI Infra。
- 数据工程师、数据科学家、DBA、SRE、DevOps、安全工程师。
- 嵌入式、机器人、游戏、图形学、架构师、技术产品经理。

## 36.2 项目与作品集

- 个人项目、开源贡献、技术博客、作品集。
- 从 Demo 到 MVP、用户验证、部署、监控、迭代。
- 需求、成本、性能、安全、可维护性、商业可行性。

## 36.3 AI 产品与商业化

- AI SaaS、垂直 AI 应用、企业私有化部署。
- API 服务、模型服务、Agent 服务、知识库产品。
- 订阅、按量计费、私有部署、开源商业模式。
- 数据授权、模型许可、内容版权、隐私合规。

## 36.4 创业与运营

- 市场调研、竞品分析、定价、获客、留存。
- 产品指标、成本核算、单位经济模型。
- 开源项目商业化、社区运营、技术支持。

# 37. IT 历史、标准、规范与技术趋势

## 37.1 计算机发展史

- 机械计算、电子计算机、晶体管、集成电路、微处理器。
- 大型机、个人电脑、互联网、移动互联网、云计算。
- 开源运动、Web 2.0、云原生、生成式 AI、Agent 时代。

## 37.2 标准与规范

- ISO/IEC、IEEE、IETF RFC、W3C、WHATWG、ECMA。
- HTTP、TCP/IP、Unicode、POSIX、SQL、OpenAPI。
- OWASP、NIST、CNCF、OCI、OpenTelemetry。
- 文件格式与互操作：PDF、EPUB、Office Open XML、Markdown、JSON、XML、YAML、CSV、Parquet、Arrow、glTF、USD。

## 37.3 技术趋势观察

- AI 原生软件、Agentic Workflow、端侧 AI。
- 多模态、长上下文、模型压缩、推理优化。
- 机器人与具身智能、空间计算、世界模型。
- 隐私计算、可信 AI、AI 安全与治理。
- 云边端协同、异构算力、开源模型生态。

---

# 附录 A：建议的学习主线

## A1. 零基础进入 IT

1. 计算机基础、操作系统与文件管理。
2. 网络基础、命令行、Git。
3. Python 或 JavaScript 入门。
4. 数据结构与算法基础。
5. 数据库与 Web 基础。
6. 做一个完整小项目并部署。

## A2. 成为软件开发者

1. 选定方向：前端、后端、移动、桌面、嵌入式。
2. 掌握一门主语言与主框架。
3. 学习数据库、网络、测试、Git。
4. 学习软件架构、CI/CD、容器。
5. 阅读成熟开源项目并尝试贡献。

## A3. 进入 AI 应用开发

1. Python、数学基础、数据处理。
2. 机器学习与深度学习基本概念。
3. 理解 LLM、Token、Embedding、Prompt、API。
4. 做模型调用、结构化输出、工具调用。
5. 构建 RAG：解析 → 切分 → 向量化 → 检索 → 重排 → 生成。
6. 构建 Agent：工具、状态、记忆、工作流、人类审批。
7. 加入评测、安全、日志、成本控制。
8. 部署应用并形成可复用产品。

## A4. 进入模型训练与 AI Infra

1. 线性代数、概率统计、微积分、Python。
2. PyTorch 与 GPU 编程基础。
3. Transformer 与主流模型架构。
4. 数据集、训练、微调、评测。
5. 量化、推理引擎、批处理、KV Cache。
6. 分布式训练/推理、模型服务、监控与成本优化。

## A5. AI 方向分层

| 路线           | 主要工作        | 重点知识                 |
| ------------ | ----------- | -------------------- |
| AI 使用者       | 用 AI 工具解决任务 | Prompt、工具、工作流、事实核验   |
| AI 应用开发者     | 构建 AI 产品    | API、RAG、Agent、前后端、评测 |
| AI 算法工程师     | 训练/改进模型     | 数学、ML/DL、数据、实验       |
| AI Infra 工程师 | 让模型高效运行     | GPU、分布式、推理、云原生       |
| AI 研究者       | 提出新方法与模型    | 数学、论文、实验、理论          |
| AI 产品/创业者    | 找场景并交付价值    | 行业知识、产品、成本、合规        |

---

# 附录 B：GitHub 项目收录规范

## B1. 每个项目必须记录

| 字段        | 说明                       |
| --------- | ------------------------ |
| 项目名称      | 官方名称                     |
| 所属分类      | 对应本知识树节点，可多选             |
| GitHub 地址 | 官方仓库，不优先收录镜像             |
| 官方网站/文档   | 学习与使用入口                  |
| 项目类型      | 学习/工具/框架/平台/数据/论文/源码     |
| 一句话说明     | 小白可理解的解释                 |
| 适用人群      | 零基础/开发者/研究者/企业           |
| 难度        | 入门/中级/高级                 |
| 语言与技术栈    | Python、Rust、TypeScript 等 |
| 许可证       | MIT、Apache-2.0、GPL 等     |
| 活跃状态      | 活跃/维护中/归档/停止维护           |
| 关联项目      | 上游、替代品、互补工具              |
| 收录日期/复核日期 | 方便持续维护                   |

## B2. 项目质量评估

- 是否官方仓库；是否存在同名仿冒仓库。
- 是否有清晰 README、文档、安装步骤、示例。
- 最近是否有提交、Release、Issue 回复。
- 是否有明确许可证；依赖是否安全。
- 是否适合目标用户；是否有真实使用场景。
- Star 数只作为参考，不作为唯一排序依据。

## B3. 导航组织原则

- **一个项目一个主归属**，其他领域通过标签交叉引用，避免重复维护。
- 每个三级知识节点优先配置：1 个入门资源、1 个实践项目、1 个成熟项目、1 个官方文档。
- 对快速变化的 AI 项目设置“更新频率”和“最后核验日期”。
- 对商业软件、闭源模型和开源项目明确区分；开源代码不代表模型权重、训练数据也开放。
- 区分“开源（Open Source）”“开放权重（Open Weights）”“免费使用（Free）”，不能混为一谈。

---

# 附录 C：原两份知识体系文档的调整说明

结合《IT知识体系详细版.pdf》和《IT知识体系详细版.docx》的现有内容，本版保留了其中平台、操作系统、语言、开发工具、前后端、数据库、网络、运维、AI、技术选型与 IT 历史等主体范围，并做了以下结构性调整：

1. **从“按工具/平台罗列”改为“按知识领域组织”**：操作系统、平台、开发工具不再混在同一层级；平台是运行载体，语言是表达工具，框架是工程工具，彼此通过关联标签连接。
2. **AI 从一个大章节扩展为完整主干**：将原先机器学习、深度学习、LLM、AIGC 的概述拆为 AI 基础、传统 ML、DL、LLM、RAG、Agent、训练评测、推理部署、多模态、AI 编程和应用平台。
3. **补齐计算机科学底座**：增加数学、计算理论、计算机组成、数据结构算法、编译原理、分布式系统等前置知识。
4. **补齐工程化链条**：把软件工程、架构、测试、DevOps、SRE、可观测性、供应链安全单独组织。
5. **补齐新兴与交叉领域**：增加向量数据库、GraphRAG、MCP、Agent 评测、模型服务、端侧 AI、机器人、隐私计算、量子计算等。
6. **把“IT 学习”从附属资源提升为独立导航**：课程、教材、路线、实验、开源贡献和职业路径有独立入口。
7. **避免把厂商/产品名当作知识分类**：例如 Linux、Windows、macOS 是操作系统生态；React、Vue 是前端框架；PyTorch 是深度学习框架；它们应挂在相应概念下。
8. **纠正过时或不严谨的条目**：原文中部分技术定位、版本、市场占比和产品描述可能随时间变化，正式入库前应以官方文档复核；例如不要把已经停止主流维护的技术写成当前主流，也不要把某一厂商产品误写成通用技术标准。
9. **采用“知识树 + 项目导航 + 学习路线”三位一体**：知识树负责分类，项目导航负责落地，学习路线负责告诉用户先学什么、再做什么。
10. **把“AI 生态”作为重点但不把 IT 缩减成 AI**：AI 建立在计算机基础、数据、网络、软件工程和算力之上；完整 IT 知识树能帮助用户理解 AI 的上下游，而不是只会调用模型。

---

## 后续维护建议

本文件是**总目录与第一批项目入口**，不是每个三级节点的最终教材。建议后续按以下顺序深化：

1. 先确认一级目录和分类边界；
2. 再为每个二级、三级节点补充“小白解释 + 前置知识 + 学习路线”；
3. 对每个三级节点补充精选 GitHub 项目（入门、实践、成熟源码）；
4. 再补充中文/英文课程、教材、官方文档和视频；
5. 最后做成可检索的知识库/导航站：支持标签、难度、技术栈、许可证、更新时间和关联知识图谱。

**最终目标**：用户看到一个术语，不仅知道它属于哪个领域，还能沿着“概念解释 → 学习资料 → GitHub 项目 → 实践任务 → 关联知识”一路学下去。

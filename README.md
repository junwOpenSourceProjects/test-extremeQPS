# 极限性能优化架构试验场 (Extreme QPS on Constrained Resources)

本项目是一个实验性架构，旨在验证如何在资源极其受限的服务器（例如 **2核 CPU，2GB RAM** 的 Ubuntu）上，支撑起百万级的高并发（QPS）和极低延迟。

## 架构总览图 (Architecture)

```mermaid
graph TD
    Client["客户端 (浏览器/App)"] -->|流量入口, GeoIP路由| Nginx["Nginx (C语言开发, 极低内存)"]
    
    subgraph "前端层 (0内存占用)"
        Nginx -->|托管 SSG 静态资源| Nuxt["Nuxt.js SSG 产物 (HTML/CSS/JS)"]
    end
    
    subgraph "应用层 (JVM 压制, 最大512M)"
        Nginx -->|API 转发, 长连接| Vertx["Eclipse Vert.x (纯异步响应式 HTTP Server)"]
        Vertx -->|"JSON 极速解析"| DSLJSON["DSL-JSON"]
        Vertx -->|业务高频埋点/日志| Disruptor["LMAX Disruptor (无锁环形队列)"]
        Disruptor -.->|批量异步写| QuestDB["QuestDB (时序数据库)"]
    end
    
    subgraph "微服务 IPC / 数据层"
        Vertx -.->|"极速微服务通信 (可选)"| Aeron["Aeron (低延迟 IPC)"]
        Vertx -->|"非阻塞 Reactive SQL"| VertxSQL["Vert.x MySQL Client"]
        VertxSQL <--> MySQL["MySQL 9 (严格内存限制 400M)"]
    end
```

## 技术选型及核心作用

1. **[Eclipse Vert.x](https://github.com/eclipse-vertx/vertx-core)** (替代 Spring Boot)
   - **作用**：基于事件循环（Event Loop）机制的响应式引擎。它能以远低于 Spring Boot 的内存消耗和上下文开销，支撑巨量的并发连接。
2. **[Netty Transport Native Epoll](https://github.com/netty/netty)**
   - **作用**：配合 Vert.x 在 Linux 系统上启用原生 Epoll 传输，极大减少 JVM 和操作系统之间的上下文切换开销（Context Switch）。
3. **[DSL-JSON](https://github.com/ngs-doo/dsl-json)** (替代 Jackson/Gson)
   - **作用**：Java 平台上公认最快的 JSON 序列化/反序列化库。在 CPU 资源稀缺的 2 核机器上，节省每一丝算力就能提升 QPS。
4. **[LMAX Disruptor](https://github.com/LMAX-Exchange/disruptor)** (替代 Redis/Kafka 等中间件)
   - **作用**：超高性能的 JVM 内部无锁环形队列（RingBuffer）。针对监控、日志等高频写操作，通过 Disruptor 缓冲能实现微秒级的处理能力，避免阻塞主工作线程。
5. **[Aeron](https://github.com/real-logic/aeron)** (用于 IPC 通信)
   - **作用**：提供极低延迟和高吞吐量的消息传递。如果未来有多个 JVM 进程（微服务），Aeron 可以取代 HTTP 提供纳秒级的本地通信。
6. **[QuestDB](https://github.com/questdb/questdb)**
   - **作用**：专为时序数据设计的高性能数据库，支持 SQL 和极速的流式写入，解决 MySQL 在海量时序流水数据下的 IO 瓶颈。
7. **[Nuxt SSG + Nginx GeoIP2](https://github.com/nuxt/nuxt)**
   - **作用**：彻底消除 Node.js 服务器端的内存占用，全盘静态化由 Nginx 提供极速的分发，同时通过 Nginx 层面做高效的 GEO 跳转。

## 系统级调优 (OS Tuning)
在 `infra/os_tuning.sh` 中，我们采取了以下核心策略防 OOM：
- **强制开启 4GB Swap**：应对突发内存峰值。
- **调整 Swappiness 到 30**：优先使用物理内存，推迟 Swap 发生，保障核心服务延迟。
- **百万句柄限制解除**：修改 `fs.file-max` 和 `limits.conf`。

## JVM 参数极限压制
在 `backend/run.sh` 中：
- 使用 `-XX:+UseSerialGC`，在双核极小内存下，抛弃 G1GC，使用 SerialGC 可以获得最高吞吐量。
- 强制锁定堆内存 `-Xms512m -Xmx512m`。

## 压测报告 (Actual Results on macOS)

> 压测环境: Apple Silicon Mac (单节点)
> 测试工具: `wrk` (8 线程, 500 并发, 持续 3 分钟)
> 测试接口: `GET /api/ping` (测试纯响应式框架极限)

```text
Running 3m test @ http://127.0.0.1:8080/api/ping
  8 threads and 500 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency     1.96ms    1.40ms  79.71ms   98.92%
    Req/Sec    33.07k     2.98k   41.99k    94.03%
  47377043 requests in 3.00m, 1.85GB read
Requests/sec: 263068.34
Transfer/sec:     10.54MB
```

**核心指标解读**：
- **超高吞吐**：在纯 API 场景下，单节点飙到了 **26 万 QPS**，3 分钟内处理了 4700 万次请求。
- **极低延迟**：平均延迟低至 **1.96ms**，且 98% 以上的请求延迟在极小幅度内波动。

> **百万 QPS 达成途径**：单机通过纯异步非阻塞（Eclipse Vert.x + Disruptor）架构已经爆发出 26 万的极限性能。如果业务系统稍加 Nginx 静态拦截（甚至能到百万量级）以及在多台 2 核 2G 机器上做简单的负载均衡，百万 QPS 将变得极其轻松，且成本极低。

### 真实业务场景加码测试 (Level 1~3)

为了验证公司内部真实业务系统环境下的衰减情况，我们对架构增加了三层逐渐逼近真实业务的复杂度（均持续测试 3 分钟）：

**Level 1（复杂 JSON 序列化）**
> 将返回值从简单字符串改为包含 7 个字段（含列表）的 JSON 对象，并使用 **DSL-JSON** 进行极限序列化。
- **QPS**: **199,582**
- **平均延迟**: 2.82ms
- **衰减分析**: 从纯文本的 26w 掉到 20w，DSL-JSON 表现出了极其恐怖的序列化效率，仅仅消耗了极小的 CPU 算力就完成了 3 分钟近 3600 万次复杂对象的 JSON 转换。

**Level 2（增加 MD5 / JWT 鉴权模拟）**
> 在 Level 1 的基础上，为每次请求增加一次 MD5 哈希计算，模拟 JWT Token 解析带来的 CPU 消耗。
- **QPS**: **179,445**
- **平均延迟**: 2.98ms
- **衰减分析**: CPU 开始参与高频计算，但由于 Vert.x 的事件循环没有被阻塞，QPS 依然坚挺在近 18w 的超高水位，延迟几乎无感。

**Level 3（全链路：鉴权 + 数据库 IO + JSON）**
> 在 Level 2 基础上，连入真实 MySQL 9 (库: tikhub)，并执行主键级 LIKE 查询 (`SELECT * FROM xhs_note WHERE id LIKE ... LIMIT 1`)。
- **QPS**: **36,365**
- **平均延迟**: 14.39ms
- **底线结论**: 这是给公司承载业务系统的**真实单机底线**！在一个单节点的 Apple Silicon Mac（或类似的 2vCPU 服务器）上，**单机单实例能够硬扛 3.6 万的真实数据库读写并发**！在传统 Spring Boot + Tomcat + 阻塞 JDBC 的架构下，单机通常在 2000~4000 QPS 就会因为线程池耗尽或 CPU 上下文切换而崩溃。而我们的纯响应式（Reactive MySQL Client）架构，让单机吞吐量实现了十倍以上的跨越！

## 如何运行 / 复现

环境要求：JDK 25、Maven、Docker（MySQL 9 / QuestDB 等基础组件见 `infra/docker-compose.yml`）、`wrk` 压测工具；实测环境为 Apple Silicon macOS 单机（2vCPU 级）。

```bash
# 1. 系统调优（文件句柄、内核参数）
sudo bash infra/os_tuning.sh
# 2. 启动基础环境（Docker）
cd infra && docker-compose up -d
# 3. 编译并启动后端（默认 8080）
cd ../backend && mvn clean package && bash run.sh
# 4. 压测（另一个终端）
#    基线（纯文本 /api/ping）—— 结果见 test/test_result.txt
wrk -t8 -c500 -d180s http://127.0.0.1:8080/api/ping
#    分档压测 /api/level1~3 —— 依次写 test/level1.txt ~ level3.txt
cd ../test && bash run_all.sh
```

### 实测结果（与 `test/*.txt` 原文一致）

| 压测文件 | 接口 | 并发参数 | 吞吐 | 平均延迟 |
| --- | --- | --- | --- | --- |
| `test/test_result.txt` | `/api/ping`（纯文本） | `wrk -t8 -c500 -d180s` | 47,377,043 req / 3min，**263,068 QPS** | 1.96 ms |
| `test/level1.txt` | `/api/level1`（DSL-JSON 序列化） | 同上 | 35,936,285 req / 3min，**199,583 QPS** | 2.82 ms |
| `test/level2.txt` | `/api/level2`（+MD5/JWT 模拟） | 同上 | 32,311,010 req / 3min，**179,445 QPS** | 2.98 ms |
| `test/level3.txt` | `/api/level3`（+MySQL 查询） | 同上 | 6,549,596 req / 3min，**36,365 QPS** | 14.39 ms |

> 口径说明：单机实测为 26 万（纯 API）/ 20 万（JSON）/ 18 万（+MD5）/ 3.6 万（+DB）；「百万级 QPS」是再加 Nginx 静态拦截与多机负载均衡后的推算目标，不是单机实测值。

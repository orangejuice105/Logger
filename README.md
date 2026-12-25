# Logger

![C++17](https://img.shields.io/badge/C%2B%2B-17-blue.svg)
![Platform](https://img.shields.io/badge/Platform-Linux%20%2F%20WSL-lightgrey.svg)
![Mode](https://img.shields.io/badge/Mode-Async%20Batch-green.svg)
![Dependencies](https://img.shields.io/badge/Deps-Zero%20External-orange.svg)

**Logger** 是一个约 500 行代码、零第三方运行时依赖的 C++17 **异步文件日志库**。业务线程仅负责轻量入队，独立后台线程按批次格式化、写文件与刷新，内置级别前置过滤、有界队列防积压、按文件大小自动滚动归档，以及文件故障下的 `stderr` 降级通道。

---

## 为什么做 Logger

在多线程 Linux 服务中引入日志模块时，通常面对两类权衡：

- **同步直写文件**：实现简单，但磁盘写入与 `flush` 抖动会直接暴露在业务关键路径上，多线程争抢同一把文件锁也会放大调用延迟。
- **重型第三方日志库**：功能完备但往往引入额外的构建依赖或模板编译成本，对于追求自包含、行为完全可控的轻量网络组件偏重。

**Logger** 仅依赖 C++17 标准库（含 `std::filesystem`）与 POSIX 线程 / `localtime_r`，聚焦三个工程目标：

1. **业务路径低开销**：通过共享有界队列与后台批量消费将磁盘 I/O 移出业务线程，减少锁竞争与高频 `flush`。
2. **内存与磁盘双有界**：队列按条数封顶并记录丢弃与峰值统计；日志文件按字节阈值自动滚动并淘汰最旧归档。
3. **故障行为可预期**：支持重启续写与满阈先滚；遇到写入、刷新或滚动故障时单向切换至 `std::cerr`，避免反复报错或破坏已有归档。

---

## 实际效果

- **9 项自动化功能回归全部通过**（`tests/run_tests.py`，详见 [tests/README.md](tests/README.md)）：覆盖有限归档保留、跨文件无丢数与退出排空、归档倒序移动与淘汰、单归档下边界、超长单条完整写入、重启追加与重启满阈先滚、删除归档失败后的 `stderr` 降级，以及 4 线程并发提交顺序校验。
- **实测性能基线**（2026-10-12，WSL2 Linux 6.6.114.1，AMD Ryzen 9 7940HX，ext4，`g++ 11.4.0 -std=c++17 -O2 -DNDEBUG -pthread`；每轮提交 **100,000 条** 128B ASCII `INFO` 消息，每项预热 10,000 条后取 3 轮中位数；详见 [benchmarks/BASELINE.md](benchmarks/BASELINE.md) 与 [benchmarks/baseline.json](benchmarks/baseline.json)）：

| 测试配置 | 生产线程 | 批次上限 | 队列容量 | 单次调用均值 | 完整耗时 | 完整写入吞吐 | 队列峰值 | 丢弃数 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `single_batch1` | 1 | 1 | 100,000 | 1.511 us | 301.96 ms | 33.12 万条/秒 | 89,638 | 0 |
| `single_batch100` | 1 | 100 | 100,000 | 0.850 us | 89.36 ms | **111.91 万条/秒**（3.38x） | 2,632 | 0 |
| `four_batch1` | 4 | 1 | 100,000 | 5.682 us | 276.66 ms | 36.15 万条/秒 | 79,167 | 0 |
| `four_batch100` | 4 | 100 | 100,000 | 4.469 us | 117.24 ms | **85.29 万条/秒**（2.36x） | 710 | 0 |
| `four_default_queue` | 4 | 100 | 10,000 | 4.340 us | 113.19 ms | **88.34 万条/秒** | 847 | 0 |

> **测量口径说明**：15 轮正式测量与 5 轮预热均在进程退出后校验落盘条数与正文完整性，丢弃数与文件错误均为 0。完整耗时涵盖初始化、提交、后台排空队列与文件关闭；`flush()` 不等于 `fsync()`，结果反映本机文件系统页缓存参与下的短时基线，不代表断电持久化能力。

---

## 核心架构与关键设计

```mermaid
flowchart LR
    P["Producer Threads (LOGGER_INFO / WARN / ERROR)"]
    F["Init & Level Check + localtime_r"]
    Q["Bounded Shared Queue (Mutex + CV / Drop on Full)"]
    B["Background Thread (Batch Pop up to batchSize)"]
    R["Format + Size Check + Reverse Rotation"]
    OUT["Append File Stream (Flush per Batch)"]
    ERR["stderr Fallback (Latch on I/O or Rotation Error)"]

    P --> F --> Q --> B --> R
    R -->|"Normal"| OUT
    R -->|"Write / Flush / Rotate Failed"| ERR
```

### 1. 有界队列、局部批次交换与降频刷新
- **问题**：无界日志队列在磁盘抖动或日志风暴时会持续吃光内存；逐条拿锁写盘和 `flush()` 则会令后台消费远慢于生产提交。
- **方案**：生产端在锁内检查 `queueCapacity`，满队时直接丢弃新消息并递增 `stats_.droppedCount`，绝不阻塞业务线程；后台消费线程被条件变量唤醒后一次性取出最多 `batchSize` 条至局部队列，立即释放互斥锁，随后在锁外完成格式化与写盘，并在每批末尾统一调用一次 `flush()`（批次上限不强制凑满）。
- **收益**：在 10 万条 128B 基准下，将 `batchSize` 从 1 调整为 100 后，单线程完整写入吞吐从 33.12 万条/秒提升至 **111.91 万条/秒（3.38x）**，共享队列峰值积压从 89,638 条降至 2,632 条。

### 2. 重启续写与按文件大小倒序滚动
- **问题**：进程重启直接截断旧日志会丢失历史现场；若归档重命名顺序不当则容易覆盖近期文件。
- **方案**：初始化时以追加模式打开文件并读取已有字节数；写入下一条完整日志前，仅当当前文件非空且追加后会超过 `maxFileSize` 时先触发滚动（删除最旧归档 → 倒序重命名 `.N-1` 至 `.N` → 当前文件归档为 `.1` → 重新打开新文件并归零计数）。
- **收益**：单条超长日志可完整写入空文件，避免拆分消息或产生空归档，且在重启后无缝衔接已有大小触发滚动。

### 3. 单向故障降级至 `stderr`
- **问题**：磁盘满、权限异常或归档目录被占用时，反复重试写文件会导致错误刷屏甚至破坏既有归档。
- **方案**：一旦写入、刷新或滚动操作失败，后台线程立即锁存 `fileOutputFailed_ = true`，停止所有后续文件写与滚动操作，将当前及后续日志按完整格式改写至 `std::cerr`。
- **收益**：故障时仅报告一次错误，既保全已有日志文件不被二次破坏，又保留后续诊断输出渠道。

### 4. 线程安全时间戳与运行统计观测
- **方案**：提交日志时调用线程安全的 POSIX `localtime_r` 捕获秒级本地时间，并记录提交者 `std::thread::id`、`__FILE__` 与 `__LINE__`；通过加锁快照接口 `getStats()` 暴露 `droppedCount`（队列满丢弃数）与 `queuePeak`（共享队列历史峰值），便于压测与运行期排查队列容量是否充足。

<details>
<summary>展开查看：LoggerConfig 默认配置与滚动重命名规则</summary>

#### 启动配置（`LoggerConfig`）

| 字段 | 默认值 | 说明 |
| --- | --- | --- |
| `filePath` | `"server.log"` | 当前日志文件路径（不能为空；父目录需提前存在） |
| `batchSize` | `100` | 每次从共享队列最多取出的条数（须大于 0） |
| `minLevel` | `LogLevel::DEBUG` | 最低输出级别（`DEBUG < INFO < WARN < ERROR`） |
| `queueCapacity` | `10000` | 共享队列允许积压的最大条数（须大于 0） |
| `maxFileSize` | `10485760` | 触发滚动的字节阈值，默认 10 MiB（须大于 0） |
| `maxBackupFiles` | `3` | 最多保留的归档数量，不含当前文件（须大于 0） |

#### 滚动顺序示例（`maxBackupFiles = 3`）

```text
删除 server.log.3
server.log.2 -> server.log.3
server.log.1 -> server.log.2
server.log   -> server.log.1
创建新的 server.log 并写入当前消息
```

</details>

---

## 快速开始

### 环境要求
- Linux / WSL，支持 C++17 `std::filesystem` 的编译器（如 `g++ >= 11`），CMake >= 3.13，POSIX 线程库（运行测试与基准脚本另需 Python 3 标准库）

### 编译并运行内置示例
```bash
git clone https://github.com/orangejuice105/Logger.git
cd Logger

cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j"$(nproc)"
./build/main
```

内置示例（`src/main.cpp`）以 `WARN` 为最低级别启动 3 个并发线程分别写入 `INFO`、`ERROR`、`WARN`（其中 `INFO` 被过滤），结果追加至当前工作目录下的 `test.log`，并在控制台打印队列丢弃数与队列峰值。

### 最小集成示例
将 `include/logger.h` 与 `src/logger.cpp` 加入目标工程并链接线程库（`-pthread` / `Threads::Threads`），在启动业务线程前完成一次性初始化：

```cpp
#include "logger.h"

int main() {
    LoggerConfig config;
    config.filePath = "server.log";
    config.minLevel = LogLevel::INFO;
    config.batchSize = 100;
    config.queueCapacity = 10000;
    config.maxFileSize = 10 * 1024 * 1024;
    config.maxBackupFiles = 3;

    if (!Logger::getInstance().init(config)) {
        return 1;
    }

    LOGGER_DEBUG("filtered by minLevel");
    LOGGER_INFO("server started");
    LOGGER_WARN("connection timeout");
    LOGGER_ERROR("request failed");

    const LoggerStats stats = Logger::getInstance().getStats();
    (void)stats; // stats.droppedCount / stats.queuePeak
    return 0;
}
```

输出格式示例（秒级本地时间、级别、提交线程 ID、源码位置与正文）：

```text
[2026-10-12 10:00:00] [INFO] [thread:140234567890] [/path/main.cpp:17] server started
```

---

## 测试与基准复现

测试和压测脚本均仅依赖 Python 3 标准库与 `g++`，会在独立临时目录中编译并执行，不污染项目目录：

```bash
# 运行全部 9 项自动化功能测试（含滚动、重启与故障降级）
python3 tests/run_tests.py

# 只运行单项测试（如归档顺序）
python3 tests/run_tests.py --case order

# 复现性能基线并保存完整 JSON 报告
python3 benchmarks/run_benchmark.py --output /tmp/logger-benchmark.json
```

---

## 当前边界与非目标

为了保持实现精简与行为可验证，当前版本刻意限定了以下边界：

- **平台与时间接口**：时间戳转换依赖 POSIX `localtime_r`，当前仅面向 Linux / WSL，不支持原生 Windows 构建；时间精度为秒级本地时间。
- **接口与求值语义**：消息正文接收普通 `std::string`，暂不提供 `{}` / `printf` 格式化；`LOGGER_*` 宏参数中的表达式会先求值再进入级别过滤。成功初始化后不支持重复 `init()`、运行期热修改配置或停止后重启，也不自动创建缺失的父目录。
- **落盘与故障边界**：日志队列按条数而非字节数限制内存；正常退出依赖静态单例析构排空队列（暂未公开手动 `flush()` / `shutdown()` 接口），异常终止进程可能丢失队列中尚未消费的消息；`flush()` 不保证断电持久化（未调用 `fsync()`）；触发 `stderr` 降级后不会自动恢复写文件，也不回滚已完成的归档移动。
- **并发与进程归属**：同一组日志文件假定由单个进程独占管理，不支持多进程并发写入或外部工具同时改名。

---

## 文档索引

- [功能测试说明](tests/README.md) — 9 项滚动、并发与降级测试的场景设计与校验口径
- [性能基准方法与局限](benchmarks/README.md) — 压测流程、指标定义与结果解读边界
- [初始性能基线报告](benchmarks/BASELINE.md) — 5 组配置的三轮中位数实测数据（[原始 JSON](benchmarks/baseline.json)）

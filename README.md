# ⏳ 官方流程排程与并发协同套件 (Async, Mutex, Queue & Event Suite)

[![Plugin Version](https://img.shields.io/badge/version-0.56.0-blue.svg)](manifest.json)
[![Group](https://img.shields.io/badge/group-Async-purple.svg)](#)
[![Platform](https://img.shields.io/badge/platform-All-green.svg)](#)
[![License](https://img.shields.io/badge/license-Freeware-brightgreen.svg)](#)
[![Discord](https://img.shields.io/discord/832082456727257118?label=Discord&logo=discord&logoColor=white&color=5865F2)](https://discord.gg/g5Fh3FtfGx)

专为流程编排、自动化脚本、多流程并发协同与定时任务调度设计的高性能协同套件。提供跨流程事件广播通知、共享资源临界区互斥锁保护、并发限流信号量控制、生产者-消费者消息队列、高精度定时循环以及灵活的超时期望控制与降级回退机制。

---

## 📖 简介 (Overview)

`xy_async` 是系统底层的流程协同与异步调度核心组件。通过整合事件驱动与多流程协同机制，支持安全排队访问共享资源（如文件、数据库、界面操作）、按绝对时间预约触发启动流程、发布/订阅式事件通知、高精度周期循环，以及消息管道传递与多任务汇聚等待，保障高并发复杂自动化场景下的系统稳定性与数据一致性。

---

## ✨ 核心特性 (Features)

- **流程排程与预约 (WorkTask)**：支持按未来的绝对日期时间或相对延迟，自动排程预约触发启动指定的自动化流程。
- **跨流程互斥锁 (WorkMutex)**：提供对共享资源临界区的排他性访问保护，内置获取锁、释放锁以及非阻塞尝试加锁，彻底规避冲突。
- **事件信号通知 (WorkEvent)**：支持跨流程的事件通知与数据载荷广播，支持锁存模式（Latching Mode）实现状态持久保留。
- **高精度周期定时器 (WorkTimer)**：按设定时间间隔周期性循环执行，支持限制循环次数、首发立即触发、动态条件中断及计数器变量注入。
- **等待信号与事件 (WorkWait)**：支持等待跨流程事件信号（接收Payload数据）、等待步骤完成或表达式条件成立，内置超时降级默认值机制。
- **流程与任务取消 (WorkCancel)**：支持在主控流程中中途取消或终止指定的自动化流程或后台定时器。
- **并发限流控制 (WorkSemaphore)**：通过计数信号量限制最大许可数量（例如最多允许 N 个流程同时操作浏览器或调用接口）。
- **消息管道与队列 (WorkQueue)**：先进先出 (FIFO) 消息队列，用于跨流程生产者-消费者数据传递与管道协同。
- **多任务汇聚等待 (WorkJoinAll)**：阻塞等待多个子流程或多个信号标记全部完成 (`wait_all`) 或任意一个完成 (`wait_any`)。

---

## 🛠️ 动作指令全景速查 (Action Catalog)

| 动作标识 (Tag) | 功能名称 | 描述 | 输出类型 |
| :--- | :--- | :--- | :--- |
| `WorkEvent` | 发送信号 | 跨流程发送通知信号与携带数据，唤醒等待该信号的流程步骤 | `bool` |
| `WorkMutex` | 互斥锁保护 | 对共享资源操作进行排队加锁，防止多流程并发访问冲突 | `bool` |
| `WorkTask` | 流程排程与预约 | 按未来的绝对时间或相对延时，自动排程预约触发启动指定流程 | `string` |
| `WorkTimer` | 定时器与周期循环 | 启动高精度周期定时器，按设定的时间间隔重复执行步骤 | `bool` |
| `WorkWait` | 等待信号 | 等待跨流程事件信号（接收Payload数据）、步骤完成及条件表达式成立 | `string` |
| `WorkCancel` | 流程与任务取消 | 中途取消或终止指定的流程或后台定时器 | `bool` |
| `WorkSemaphore` | 并发限流控制 | 通过计数信号量控制并发数量（如限制最多允许 N 个流程同时操作） | `bool` |
| `WorkQueue` | 消息管道与队列 | 跨流程的先进先出 (FIFO) 消息队列，用于数据传递 | `string` |
| `WorkJoinAll` | 多任务汇聚等待 | 阻塞等待多个子流程或多个信号标记全部或任意一个完成 | `string` |

---

## 📚 常用跨流程协同范式 (Best Practices)

### 范式 1：主动排程触发模式
主控端通过 `WorkTask` 设置排程时间（如 `2026-01-01 08:00:00`），到达指定时间后直接拉起并启动目标流程。目标流程**无需**在入口添加额外等待动作。

### 范式 2：事件驱动握手模式
当被控流程与主流程并行运行，且被控流程依赖主流程的前置数据（如 Cookie 或 Token）时：
1. 被控流程在入口第 1 步配置 `WorkWait (mode="signal", target="Login_Success")`。
2. 主流程登录完毕后配置 `WorkEvent (name="Login_Success", payload="token_json")`。
3. 被控流程瞬间被唤醒，提取变量并开始顺序执行。

---

## 📄 许可证 (License)

本插件遵循免费专有许可协议 (Freeware)。供 小友+ 用户免费下载与使用，未经官方书面授权，严禁对二进制文件进行逆向工程、反编译或二次打包转售。

# ⏳ 官方异步任务调度、互斥锁与事件协同套件 (Async, Mutex & Event Suite)

[![Plugin Version](https://img.shields.io/badge/version-0.50.5-blue.svg)](manifest.json)
[![Group](https://img.shields.io/badge/group-Async-purple.svg)](#)
[![Platform](https://img.shields.io/badge/platform-All-green.svg)](#)
[![License](https://img.shields.io/badge/license-Freeware-brightgreen.svg)](#)

专为流程编排、自动化脚本、后台并发与微任务管理设计的高性能异步调度套件。提供跨线程/协程事件广播、临界区互斥锁保护、独立后台子线程任务派发、高精度循环定时器及多任务同步等待机制。

---

## 📖 简介 (Overview)

`xy_async` 是系统底层的异步任务协调核心组件。通过整合事件驱动模式与多线程/协程协同机制，支持安全访问共享资源、后台并发派发耗时任务、发布/订阅式信号通信、微秒级精度的周期定时循环，以及灵活的超时期望控制与回退机制，保障高并发复杂自动化场景下的系统稳定性与数据一致性。

---

## ✨ 核心特性 (Features)

- **后台多任务派发 (WorkTask)**：支持 `detach` 分离、`join` 等待以及后台工作线程池并发模型，实现非阻塞的耗时子任务调度。
- **跨线程互斥锁 (WorkMutex)**：提供对共享资源临界区的排他性访问保护，内置 `lock`、`try_lock` 以及超时自动释放机制，彻底规避死锁。
- **事件信号总线 (WorkEvent)**：支持跨线程跨任务的事件通知与数据载荷广播，支持锁存模式（Latching Mode）实现状态保留。
- **高精度周期定时器 (WorkTimer)**：毫秒级精度的循环触发器，支持限制循环次数、首发立即触发、动态条件中断及计数器变量注入。
- **精细化多任务同步 (WorkWait)**：支持 `all`（全部就绪）、`any` / `first`（任意完成）同步等待策略，集成超时异常捕获与回退默认值机制。

---

## 🛠️ 动作指令全景速查 (Action Catalog)

| 动作标识 (Tag) | 功能名称 | 描述 | 输出类型 |
| :--- | :--- | :--- | :--- |
| `WorkTask` | 异步任务派发 | 在后台独立工作线程或异步任务池中派发并执行异步子流程 | `string` |
| `WorkMutex` | 互斥锁保护 | 对共享临界区资源进行跨线程加锁、解锁与尝试加锁保护 | `bool` |
| `WorkEvent` | 事件信号通知 | 触发、等待或重置跨线程跨任务的事件信号与数据载荷广播 | `bool` |
| `WorkTimer` | 定时器与周期循环 | 启动毫秒级高精度定时器，按周期规律执行或延迟执行动作 | `bool` |
| `WorkWait` | 等待任务完成 | 阻塞或非阻塞等待后台异步任务、句柄或特定完成状态并处理超时 | `string` |

---

## 📚 详细参数说明与使用参考 (Detailed Reference)

### 1. `WorkTask` - 异步任务派发
在后台线程中运行耗时操作，不阻塞当前主流程执行。

- **输入参数：**
  | 参数名 (Field) | 显示名称 | 类型 | 默认值 | 预设可选值 | 说明 |
  | :--- | :--- | :--- | :--- | :--- | :--- |
  | `mode` | 派发模式 | `string` | `detach` | `detach`, `join`, `pool` | 任务派发与协同方式：后台独立运行、等待合并或推入线程池 |
  | `schedule` | 调度策略 | `string` | `immediate` | `immediate`, `lazy` | 任务启动调度时机：即时启动或延迟触发 |
  | `wait_until` | 完成等待条件 | `string` | `""` | - | 等待特定的完成信号标识 |
- **输出类型：** `string`（返回派发生成的任务 ID 或句柄标识）

---

### 2. `WorkMutex` - 互斥锁保护
防止多线程或多协程同时读写同一资源引发竞态冲突。

- **输入参数：**
  | 参数名 (Field) | 显示名称 | 类型 | 默认值 | 预设可选值 | 说明 |
  | :--- | :--- | :--- | :--- | :--- | :--- |
  | `name` | 锁标识名称 | `string` | `global_lock` | `global_lock` | 互斥锁的全局唯一标识符 |
  | `action` | 锁操作 | `string` | `lock` | `lock`, `unlock`, `try_lock` | 执行加锁、释放锁或非阻塞式尝试加锁 |
  | `timeout` | 获取超时 (毫秒) | `number` | `5000` | `1000`, `3000`, `5000` | 等待获得锁的最大时长（毫秒） |
- **输出类型：** `bool`（加锁或解锁是否成功）

---

### 3. `WorkEvent` - 事件信号通知
用于线程、流程之间的异步解耦通知与载荷传递。

- **输入参数：**
  | 参数名 (Field) | 显示名称 | 类型 | 默认值 | 预设可选值 | 说明 |
  | :--- | :--- | :--- | :--- | :--- | :--- |
  | `name` | 事件名称 | `string` | `MyEvent` | `MyEvent` | 全局唯一的事件标识符 |
  | `payload` | 事件载荷数据 | `string` | `""` | - | 随事件广播附带的字符串/JSON 数据 |
  | `latching` | 锁存模式 | `string` | `false` | `true`, `false` | 是否在触发后持续保留信号状态（使后续监听者立刻生效） |
- **输出类型：** `bool`（事件触发/通知是否成功）

---

### 4. `WorkTimer` - 定时器与周期循环
用于定时轮询、心跳保活或规律性重复执行。

- **输入参数：**
  | 参数名 (Field) | 显示名称 | 类型 | 默认值 | 预设可选值 | 说明 |
  | :--- | :--- | :--- | :--- | :--- | :--- |
  | `duration` | 定时间隔 (毫秒) | `number` | `1000` | `500`, `1000`, `5000` | 循环执行的时间间隔 |
  | `immediate` | 立即执行首次 | `string` | `false` | `true`, `false` | 启动时是否立刻执行第一次，无需等待首个周期 |
  | `repeat_count` | 循环次数 | `number` | `0` | `0`, `5`, `10` | 重复次数，`0` 表示无限循环 |
  | `stop_condition` | 终止条件表达式 | `string` | `""` | - | 动态求值表达式，计算为 `true` 时自动终止循环 |
  | `iteration_var` | 计数器存储变量 | `string` | `i` | `i`, `idx` | 当前循环执行序号（从 0 开始）写入的变量名 |
- **输出类型：** `bool`

---

### 5. `WorkWait` - 等待任务完成
多任务汇聚节点，支持等待一个或多个异步任务结束。

- **输入参数：**
  | 参数名 (Field) | 显示名称 | 类型 | 默认值 | 预设可选值 | 说明 |
  | :--- | :--- | :--- | :--- | :--- | :--- |
  | `mode` | 等待模式 | `string` | `all` | `all`, `any`, `first` | 等待策略：等待所有完成、任一完成或首个响应 |
  | `target` | 等待目标标识 | `string` | `""` | - | 目标任务 ID、事件名或句柄名称 |
  | `timeout` | 最大等待超时 (毫秒) | `number` | `10000` | `5000`, `10000`, `30000` | 最大阻塞等待时长 |
  | `timeout_policy` | 超时策略 | `string` | `error` | `error`, `ignore`, `fallback` | 超时动作：抛出异常、忽略继续或使用回退值 |
  | `fallback_value` | 超时回退默认值 | `string` | `""` | - | 策略为 `fallback` 时赋予的预设默认值 |
  | `output_var` | 结果存储变量 | `string` | `result` | `result` | 任务返回结果最终写入的上下文变量名 |
- **输出类型：** `string`（任务返回值或回退数据）

---

## 📦 插件清单描述 (Manifest Definition)

```json
{
  "plugin_id": "xy_async",
  "name": "官方异步任务调度、互斥锁与事件协同套件 (Async, Mutex & Event Suite)",
  "version": "0.50.5",
  "group": "Async",
  "group_icon": "⏳",
  "description": "提供异步后台子线程任务调度 (WorkTask)、跨线程互斥锁 (WorkMutex)、跨协程事件信号 (WorkEvent)、高精度循环定时器 (WorkTimer) 与任务异步等待 (WorkWait)",
  "actions": [...]
}
```

---

## 📄 许可证 (License)

本插件遵循免费专有许可协议 (Freeware)。供 小友+ 用户免费下载与使用，未经官方书面授权，严禁对二进制文件进行逆向工程、反编译或二次打包转售。

# 智能等待 (WorkWait)

休眠延迟，或等待跨流程事件信号、流程步骤完成及表达式条件成立。

## 权限要求
> 无要求

## 运行参数

* `mode` (String)：等待模式。可选值：`delay`（延迟休眠毫秒数）、`signal`（等待跨流程事件信号）、`action`（等待特定步骤完成）、`condition`（等待表达式条件成立）。
* `target` (String)：等待目标标识。对应模式下的延迟毫秒数（如 `1000`）、信号名称（如 `MyEvent`）、步骤名称或条件表达式。
* `timeout` (String)：最大等待超时毫秒数（`0` 表示无超时，无限阻塞等待）。
* `timeout_policy` (String)：超时处理策略。可选值：`continue`（超时后忽略并继续向下执行）、`error`（超时抛出错误中断）、`fallback`（超时赋予预设回退默认值）。
* `fallback_value` (String)：超时回退默认值（策略为 `fallback` 时生效）。
* `output_var` (String)：接收结果变量名。收到事件载荷或等待结果时存入该变量。

## 输出
> 接收到的信号载荷数据或等待结果字符串（String）。

## 注意事项
* 在 `signal` 模式下，可以接收跨流程广播的 Payload 载荷数据并自动保存至指定变量。

# 等待信号 (WorkWait)

等待跨流程事件信号（接收 Payload 数据）、等待步骤/动作完成或表达式条件成立，支持超时后赋予回退默认值。

## 权限要求
> 无要求

## 运行参数

* `mode` (String)：等待模式。决定当前等待的机制与目标类型。可选值：
  * `Delay`：相对延迟休眠模式，根据 `target` 指定的毫秒数进行线程安全休眠。
  * `Signal`：跨流程/跨 Tab 事件信号等待模式，阻塞监听指定名称的广播事件，并接收附带的 Payload 数据。
  * `Action`：动作/步骤完成等待模式，阻塞监听指定动作或步骤的完成状态，并提取其返回值。
  * `Condition`：条件表达式等待模式，轮询计算 `target` 表达式，直至计算结果为 `true` 或超时。
* `target` (String)：等待目标标识。根据 `mode` 模式的不同赋予不同含义：
  * 在 `Delay` 模式下：表示延迟休眠的毫秒数（如 `1000`）。
  * 在 `Signal` 模式下：表示跨流程事件信号名称（如 `order_ready`）。
  * 在 `Action` 模式下：表示目标动作或步骤的 Tag/标识符（如 `Step_1`）。
  * 在 `Condition` 模式下：表示逻辑计算表达式（如 `${count} >= 10`）。
* `timeout` (String)：最大等待超时毫秒数。设置 `0` 表示无超时限制（无限阻塞等待）；大于 `0` 时为最大等待时长。
* `timeout_policy` (String)：超时处理策略。超时到达后的处理方式。可选值：
  * `Continue`：超时后忽略超时状态并继续向下执行流程。
  * `Error`：超时后抛出异常并中断当前流程。
  * `Fallback`：超时后自动将 `fallback_value` 中的预设值写入 `output_var` 并继续向下执行。
* `fallback_value` (String)：超时回退默认值。仅在 `timeout_policy` 设置为 `Fallback` 时生效，支持填入固定文本或变量引用（如 `default_result`）。
* `output_var` (String)：接收结果变量名。配置将等待结果写入流程执行上下文（`ExecutionContext.variables`）中的变量名称。在 `Signal` 模式下接收 Payload 数据，在 `Action` 模式下接收步骤返回值，在 `Fallback` 超时降级时接收回退默认值。

## 输出
> 接收到的信号载荷数据 (Payload)、动作返回值或回退默认值字符串/对象。

## 注意事项
* 在 `Signal` 模式下，可以跨流程、跨 Tab 接收广播的 Payload 数据，并自动保存至 `output_var` 变量中，后续步骤可通过 `${变量名}` 随时引用。
* 在 `Condition` 模式下，系统会以 50ms 为间隔轮询计算条件表达式，满足条件时即刻返回，不会过度占用 CPU。
* 建议配合 `timeout` 与 `timeout_policy="Fallback"` 使用，为关键等待动作提供安全容错兜底机制，避免无限阻塞影响自动化流程的稳定性。

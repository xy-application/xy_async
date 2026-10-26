# 定时器与周期循环 (WorkTimer)

启动高精度周期定时器，按设定的时间间隔重复执行步骤。

## 权限要求
> 无要求

## 运行参数

* `duration` (String)：定时间隔毫秒数（如 `1000`）。
* `immediate` (String)：立即执行首次。可选值：`true`（启动时立刻执行第一次，无需等待首个周期）、`false`（首个周期到达后再触发）。
* `repeat_count` (String)：循环次数（`-1` 表示无限循环）。
* `stop_condition` (String)：终止条件表达式（计算结果为 `true` 时自动中断定时循环）。
* `iteration_var` (String)：计数器存储变量名（保存当前已循环执行的序号，默认 `timer_index`）。

## 输出
> 当前循环序号或触发状态（Boolean/Number）。

## 注意事项
* 可配置 `stop_condition` 表达式，在满足业务业务条件时动态退出周期循环。

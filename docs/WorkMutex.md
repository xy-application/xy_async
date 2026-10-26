# 互斥锁保护 (WorkMutex)

对重要共享资源（文件、数据库、界面操作）进行排队加锁，防止多流程并发访问造成冲突。

## 权限要求
> 无要求

## 运行参数

* `name` (String)：锁标识名称。互斥锁全局唯一名称（如 `global_lock`、`excel_lock`）。
* `action` (String)：锁操作类型。可选值：`acquire`（加锁）、`release`（解锁）、`try_lock`（非阻塞尝试加锁）。
* `timeout` (String)：获取超时毫秒数（`0` 表示无限等待）。

## 输出
> 加锁或解锁操作是否成功（Boolean）。

## 注意事项
* 对共享资源完成读写操作后，务必在后续步骤中配置 `action="release"` 释放锁，以便其他排队流程获得访问权。

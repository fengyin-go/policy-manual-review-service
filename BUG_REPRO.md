# BUG_REPRO

## Bug 是什么

内存 store 的部分列表读取没有持有读锁，并发创建/删除制度条目时会和 map 遍历冲突，race 检查能稳定报错。

## 如何触发

运行 store 包里的并发制度列表读写测试，并打开 race 检查。

## 错误信息

`fatal error: concurrent map iteration and map write`

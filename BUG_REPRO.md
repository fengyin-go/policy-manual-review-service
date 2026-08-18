# BUG_REPRO

## Bug 是什么

删除制度条目后，关联版本、评论和收藏没有完整清理，列表里还能看到关联数据。

## 如何触发

运行 service 包里的级联删除测试，先创建条目、评论和收藏，再删除条目并检查关联列表。

## 错误信息

`service_test.go:217: comments should be empty`

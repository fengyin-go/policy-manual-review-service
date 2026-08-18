# BUG_REPRO

## Bug 是什么

制度条目的分类标签在创建、统计和导出链路里被转成小写，按原始分类名过滤时返回空结果。

## 如何触发

运行 service 包里的标签过滤测试，创建带 `Go` 分类的条目后再按 `Go` 查询。

## 错误信息

`service_test.go:354: filter by Go tag: total=0`

# BUG_REPRO

## Bug 是什么

制度手册条目发布后停在 `checking` 状态，搜索、热门条目和统计都没有把它当作已发布内容。

## 如何触发

运行 service 包里覆盖条目生命周期、搜索和统计的测试，发布后状态与下游查询会一起失败。

## 错误信息

`service_test.go:58: publish: <nil> status=checking`

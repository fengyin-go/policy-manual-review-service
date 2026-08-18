# BUG_REPRO

## Bug 是什么

查询不存在的维护人、目录、条目或标签时，store 层的缺失错误不能被 handler 识别，HTTP 接口返回 500。

## 如何触发

运行 handler 包中覆盖维护人接口的测试，缺失维护人查询会进入内部错误响应。

## 错误信息

`server_test.go:73: missing status = 500`

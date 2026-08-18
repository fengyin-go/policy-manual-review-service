# 制度手册系统（knowledge-base）

一个纯 Go 标准库（`net/http`，零第三方依赖）实现的企业制度手册后端服务。采用 `cmd/internal/pkg` 标准工程分层，内置鉴权/限流中间件，可编译、可测试、可运行。

## 功能特性

- 维护人与目录管理：目录支持父子层级，删除前校验子目录/条目引用。
- 条目管理：条目状态机 `draft → published ⇄ archived`，标签自动归一化。
- 版本控制：每次创建/更新自动建立历史版本，支持回滚到任意版本。
- 全文搜索：按标题/内容关键词搜索已发布条目，按浏览量排序。
- 评论与收藏：条目评论、用户收藏。
- 目录树：按父子关系构建完整目录树（含每目录条目数）。
- 批量操作：批量归档、批量删除条目。
- 鉴权中间件：Bearer Token 校验（`AUTH_TOKEN`，为空则放行）。
- 限流中间件：按客户端 IP 固定窗口限流（`RATE_LIMIT`）。
- 请求日志、panic 恢复中间件。
- 多维度统计：条目状态/目录/维护人分布、标签统计、热门条目、按月趋势、总览。
- 导入导出：条目 JSON 导入与导出。

## 目录结构

```
origin/
├── cmd/server/main.go
├── internal/
│   ├── app/          # 依赖装配
│   ├── config/       # 环境变量配置
│   ├── middleware/   # 鉴权/限流中间件
│   ├── model/        # 领域模型 + 校验 + 状态机
│   ├── store/        # 数据访问接口 + 内存实现
│   ├── service/      # 业务逻辑（版本/搜索/树/统计）
│   └── handler/      # HTTP 路由 + 处理器
└── pkg/
    ├── httpx/        # 统一响应/分页/JSON
    ├── idgen/        # ID 与短码生成
    └── logger/       # 分级日志
```

## 运行

```bash
cd origin
go run ./cmd/server
```

环境变量：

| 变量 | 默认 | 说明 |
|------|------|------|
| `PORT` | 8080 | 监听端口 |
| `ADDR` | `:8080` | 监听地址（优先于 PORT） |
| `MAX_PAGE_SIZE` | 100 | 分页最大每页条数 |
| `AUTH_TOKEN` | 空 | 鉴权令牌（为空则放行） |
| `RATE_LIMIT` | 0 | 每客户端每分钟最大请求数（0 不限流） |
| `LOG_LEVEL` | info | debug / info / warn / error |

## API 一览

| 方法 | 路径 | 说明 |
|------|------|------|
| POST/GET/PUT/DELETE | `/api/authors` | 维护人 CRUD |
| POST/GET/PUT/DELETE | `/api/directories` | 目录 CRUD |
| GET | `/api/directories/tree` | 目录树 |
| POST/GET/PUT/DELETE | `/api/documents` | 条目 CRUD |
| POST | `/api/documents/{id}/publish` | 发布 |
| POST | `/api/documents/{id}/archive` | 归档 |
| GET | `/api/documents/{id}/versions` | 版本列表 |
| POST | `/api/documents/{id}/rollback` | 回滚版本 |
| POST | `/api/documents/batch-archive` | 批量归档 |
| POST | `/api/documents/batch-delete` | 批量删除 |
| GET | `/api/search/documents?q=` | 全文搜索 |
| POST/GET/DELETE | `/api/tags` | 标签管理 |
| POST/GET/DELETE | `/api/comments` | 评论管理 |
| POST/GET/DELETE | `/api/favorites` | 收藏管理 |
| GET | `/api/stats/documents` | 条目统计 |
| GET | `/api/stats/tags` | 标签统计 |
| GET | `/api/stats/authors` | 维护人统计 |
| GET | `/api/stats/popular` | 热门条目 |
| GET | `/api/stats/monthly` | 按月趋势 |
| GET | `/api/stats/overview` | 总览 |
| GET | `/api/export/documents` | 导出条目 |
| POST | `/api/import/documents` | 导入条目 |

## 业务闭环示例

```bash
# 1. 建维护人 + 目录
curl -s -X POST localhost:8080/api/authors -d '{"name":"张三","email":"z@x.com"}'
curl -s -X POST localhost:8080/api/directories -d '{"name":"技术条目"}'

# 2. 创建条目（带标签）
curl -s -X POST localhost:8080/api/documents -d '{"title":"Go 入门","content":"Go 是编程语言","directory_id":"<dir>","author_id":"<author>","tags":["Go"]}'

# 3. 发布 + 更新（自动建版本）
curl -s -X POST localhost:8080/api/documents/<doc>/publish
curl -s -X PUT localhost:8080/api/documents/<doc> -d '{"content":"Go 是编译型语言"}'

# 4. 查看版本 + 回滚
curl -s localhost:8080/api/documents/<doc>/versions
curl -s -X POST localhost:8080/api/documents/<doc>/rollback -d '{"version_id":"<version_id>"}'

# 5. 搜索
curl -s "localhost:8080/api/search/documents?q=编程"
```

## 测试

```bash
go test ./...
```

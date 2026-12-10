<h1 align="center">luckyruan</h1>

<p align="center">Go 后端 · 任务调度 · 数据库事务 · 异步处理</p>

## 精选项目

| 项目 | 核心实现 | 运行与验证 |
| --- | --- | --- |
| **[分布式任务调度平台](https://github.com/luckyruan/go-cloud-scheduler)** | Go、PostgreSQL、Cron。支持多 Worker 领取、心跳续租、超时接管和有限重试。 | [运行说明](https://github.com/luckyruan/go-cloud-scheduler#快速启动) · [测试记录](https://github.com/luckyruan/go-cloud-scheduler/actions/workflows/ci.yml) |
| **[订单库存与可靠事件平台](https://github.com/luckyruan/go-order-outbox)** | Go、PostgreSQL。库存变更与 Outbox 事件在同一事务提交，接收端用 Inbox 去重。 | [运行说明](https://github.com/luckyruan/go-order-outbox#readme) · [测试记录](https://github.com/luckyruan/go-order-outbox/actions/workflows/ci.yml) |
| **[大文件分片上传与断点续传](https://github.com/luckyruan/go-resumable-upload)** | Go、PostgreSQL。支持补传缺失分片、流式合并、SHA-256 校验和 HTTP Range 下载。 | [运行说明](https://github.com/luckyruan/go-resumable-upload#readme) · [测试记录](https://github.com/luckyruan/go-resumable-upload/actions/workflows/ci.yml) |

## Java 后端项目

- 基于 Redis Lua 预扣库存，使用 RabbitMQ 异步处理预约和订单超时取消。 [秒杀预约系统](https://github.com/luckyruan/flash-sale-platform)
- 实现短码生成、缓存查询、访问统计和创建限流。 [短链接平台](https://github.com/luckyruan/shortlink-platform)

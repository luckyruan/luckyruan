# luckyruan

关注 Go 后端和 Agent 应用开发。下面的项目包含源码、测试和本地运行说明。

## Go 与 Agent

| 项目 | 核心实现 |
| --- | --- |
| [模型网关与工具调用 Agent](https://github.com/luckyruan/go-ai-gateway) | 两轮 Tool Calling、白名单工具、Mock 模型、SSE 对话转发与多上游切换 |
| [订单库存与可靠事件平台](https://github.com/luckyruan/go-order-outbox) | 库存与 Outbox 同事务提交、HTTP 事件投递、Inbox 去重和版本化投影 |
| [分布式任务调度平台](https://github.com/luckyruan/go-cloud-scheduler) | Cron 调度、Worker 并发领取、心跳续租、超时接管和有限重试 |
| [大文件分片上传与断点续传](https://github.com/luckyruan/go-resumable-upload) | 缺片续传、流式合并、SHA-256 校验与 HTTP Range 下载 |

## Java 后端

- [秒杀预约系统](https://github.com/luckyruan/flash-sale-platform) · Redis Lua 原子预扣、RabbitMQ 异步预约、订单超时取消。
- [短链接平台](https://github.com/luckyruan/shortlink-platform) · Cache-Aside、Base62 短码、Redis 访问计数与限流。


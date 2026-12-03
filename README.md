<h1 align="center">luckyruan</h1>

<p align="center">Go 后端 · Agent 工具调用 · C++ 并发执行</p>

## 精选项目

| 项目 | 实现与验证 |
| --- | --- |
| **[Go AI Gateway 与工具调用 Agent](https://github.com/luckyruan/go-ai-gateway)**<br>Go · Redis · PostgreSQL · SSE | 两轮工具调用、模型网关限流、多上游切换。<br>[本地 Mock 演示](https://github.com/luckyruan/go-ai-gateway#快速启动) · [核心实现](https://github.com/luckyruan/go-ai-gateway/blob/main/internal/api/server.go) · [![Go checks](https://github.com/luckyruan/go-ai-gateway/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/luckyruan/go-ai-gateway/actions/workflows/ci.yml) |
| **[C++ Agent 工具工作流执行器](https://github.com/luckyruan/cpp-agent-workflow)**<br>C++20 · DAG · CMake | 并发执行 JSON 工具计划，校验依赖、回填结果并隔离分支故障。<br>[示例计划](https://github.com/luckyruan/cpp-agent-workflow/blob/main/examples/workflow.json) · [复现步骤](https://github.com/luckyruan/cpp-agent-workflow#运行) · [![C++ checks](https://github.com/luckyruan/cpp-agent-workflow/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/luckyruan/cpp-agent-workflow/actions/workflows/ci.yml) |

## 更多项目

- [订单库存与可靠事件平台](https://github.com/luckyruan/go-order-outbox) · 库存事务与 Outbox/Inbox
- [分布式任务调度平台](https://github.com/luckyruan/go-cloud-scheduler) · Cron、Worker 续租与重试
- [大文件断点续传](https://github.com/luckyruan/go-resumable-upload) · 分片、流式合并与 Range 下载
- [秒杀预约系统](https://github.com/luckyruan/flash-sale-platform) · Redis Lua 与 RabbitMQ
- [短链接平台](https://github.com/luckyruan/shortlink-platform) · Cache-Aside、访问统计与限流

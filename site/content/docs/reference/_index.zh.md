---
title: 参考手册
linkTitle: 参考手册
weight: 6
description: >-
  API、配置、命令与错误码速查。
---

## API 概览

本仓库不提供业务 API；对外契约是脚本入口、`.env` 配置与 stack 端口。

| 分组 | 路径 | 鉴权 | 说明 |
|---|---|---|---|
| 安装 | `bin/install-step1.sh` | root | F0~F8 幂等安装 |
| 门禁 | `bin/verify-step1.sh` | root | 九项健康门禁，退出码 0/1 |
| 停止 | `bin/teardown-step1.sh` | root | 逆序停止，数据保留 |
| 证书 | `bin/gen-certs.sh` | root | 平台 CA 与入口证书 |
| 备份 | `bin/backup-prod.sh` | root | 生产数据与配置备份 |

## 配置项

| 键 | 默认值 | 说明 |
|---|---|---|
| `BASE_DOMAIN` | `example.com` | 产品域名后缀 |
| `NATS_CLIENT_PORT` | `4222` | NATS 客户端端口 |
| `NATS_MONITOR_PORT` | `8222` | NATS 监控端口 |
| `TEMPORAL_GRPC_PORT` | `7233` | Temporal gRPC |
| `TEMPORAL_UI_PORT` | `8233` | Temporal Web UI |
| `TRAEFIK_WEB_PORT` | `80` | HTTP 入口 |
| `TRAEFIK_WEBSECURE_PORT` | `443` | HTTPS 入口 |
| `TRAEFIK_DASHBOARD_PORT` | `8088` | Traefik dashboard（仅排障） |
| `HARBOR_HTTP_PORT` | `18700` | Harbor 宿主端口 |
| `ZITADEL_API_PORT` | `18082` | ZITADEL API |
| `CASDOOR_HTTP_PORT` | `8000` | Casdoor |
| `PG_PORT` | `5432` | PostgreSQL 端口语义（多处消费，勿随意改） |

## 常用命令

| 命令 | 说明 |
|---|---|
| `bin/install-step1.sh` | 全量安装；支持 `<stack>` 与 `--no-registry` |
| `bin/verify-step1.sh` | 九项门禁；可随时重跑 |
| `bin/teardown-step1.sh` | 逆序停止，保留数据 |
| `bin/gen-env.sh` | 生成 `.env` 与合规口令 |
| `bin/gen-certs.sh` | 生成平台 CA 与入口证书 |
| `bin/backup-prod.sh` | 生产备份 |
| `offline-kit/pack.sh` | 打包离线介质 |
| `offline-kit/install.sh` | 消费离线介质 |

## 错误码

| 码 | 含义 | 处置 |
|---|---|---|
| `0` | 门禁全部通过 | 无需处理 |
| `1` | 存在 FAIL 门禁 | 按输出逐项定位；warn 不计失败 |
| `2` | 参数或前置条件错误 | 检查用法、root 权限与依赖工具 |
| `130` | 用户中断 | 清理半完成状态后重跑（安装器幂等） |

## 目录结构

```text
bin/               安装、门禁、停止、证书、备份
stacks/            每个组件一个 compose stack
  database/        PostgreSQL
  redis/           Redis
  traefik/         入口
  zero-trust/      ZITADEL
  casdoor/         租户 IdP
  registry/        Harbor
  nats/            NATS + JetStream
  temporal/        Temporal + PG + UI
observability/     Grafana / vmalert / file-sd
offline-kit/       离线介质打包与安装
docs/              深度文档（顺序、生产方案、运维）
site/              OINK 文档站
```

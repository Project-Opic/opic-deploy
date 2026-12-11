---
title: 运维手册
linkTitle: 运维手册
weight: 5
description: >-
  健康检查、日常操作、备份与故障速查。
---

## 健康检查

| 检查 | 命令 / 端点 | 期望 |
|---|---|---|
| `九项门禁` | `bash bin/verify-step1.sh` | 退出码 0；无 FAIL |
| `NATS` | `curl -fsS http://127.0.0.1:8222/varz` | 返回 JetStream 状态 |
| `Temporal UI` | `curl -fsS http://127.0.0.1:8233/` | HTTP 200 |
| `Traefik dashboard` | `http://127.0.0.1:8088` | 仅排障网络可达 |

## 日常运维

### 日常启停

```bash
bash bin/install-step1.sh          # 正序启动（幂等）
bash bin/teardown-step1.sh         # 逆序停止，保留数据
```
### 证书续期

```bash
bash bin/gen-certs.sh
# 将新证书同步到 Traefik / Harbor / 各入口
```
证书更新后重跑 `verify-step1.sh`，确认 TLS 链与 SAN 正确。
### 备份

```bash
bash bin/backup-prod.sh
```
备份范围：PostgreSQL、Redis RDB/AOF、Harbor 数据、NATS JetStream、Temporal 数据库与配置。
备份文件带时间戳，异地保存；每季度做一次恢复演练。
### 日志

- 容器日志：`docker compose logs -f <service>`（在对应 stack 目录）。
- 平台日志：按 `.env` 中日志目录配置落盘，按大小轮转。
- 审计：能力中心负责业务审计；本仓库只保留运行日志。

## 故障速查

| 现象 | 可能原因 | 处置 |
|---|---|---|
| 容器 Up 但门禁红 | 只看容器状态，未验证业务身份 | 跑 `verify-step1.sh`，按产品域名与 CA 校验 |
| 门禁借 Harbor 绿 | 入口 Host 路由重叠，响应带 Harbor 指纹 | 检查 Host 规则；门禁断言响应身份 |
| PG 连接失败 | 端口/口令/网络别名不一致 | 核对 `.env` 与 compose；用容器内 `pg_isready` 验证 |
| Temporal 起不来 | PG 未就绪或 schema 未建 | 先验证 database stack，再重启 temporal |
| 离线导入失败 | 镜像架构不匹配或介质不完整 | 核对 `docker image inspect` 架构与校验和 |
| 磁盘写满 | 镜像与数据未做容量护栏 | 清理悬空镜像；扩容或迁移数据目录 |

## 备份与恢复

- 数据面：PostgreSQL 逻辑/物理备份、Redis RDB、Harbor registry 数据、NATS JetStream、Temporal 库。
- 配置面：`.env`（加密保管）、`configs/`、证书与私钥。
- 恢复顺序：数据面 → 身份 → 中间件 → 能力中心；与启动顺序一致。
- 备份与恢复都必须记录命令、时间、校验和与执行人。

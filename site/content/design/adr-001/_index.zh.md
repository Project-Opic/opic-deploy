---
title: ADR-001：单一 .env 配置源
linkTitle: ADR-001
weight: 1
description: >-
  所有组件参数只从唯一 .env 取值，禁止第二份真相。
---

- 状态：已接受（2026-12）
- 决策者：OPIC Platform
- 相关模块：配置面

## 上下文

平台包含 PostgreSQL、Redis、Traefik、ZITADEL、Casdoor、Harbor、NATS、Temporal 等
多个 stack，每个 stack 都有端口、口令、数据目录、域名等参数。早期每个 stack 各自维护
`.env` 或 compose override，导致同一口令在不同文件中不一致，排障时无法判断哪份生效。

## 决策

建立唯一的仓库根 `.env` 作为配置源：

- `bin/gen-env.sh` 生成并填充复杂度合规的口令；
- 所有 `stacks/*/docker-compose.yml` 通过 `${VAR}` 引用根 `.env`；
- 派生变量由 `derive_env` 统一计算，禁止在 stack 内二次定义；
- `.env.example` 只作为键名与默认值说明，不含真实凭据。

## 后果

- ✅ 改一处即可全站生效；排障时只需看一个文件。
- ✅ 口令轮换有明确入口，避免漏改。
- ⚠ `.env` 成为高敏感文件，必须 `chmod 600` 且不入 git。
- ⚠ 多环境（DEV/生产）通过不同 `.env` 文件切换，不靠改代码。

## 被否决的备选

| 方案 | 否决理由 |
|---|---|
| 每个 stack 独立 .env | 制造多份真相，口令漂移无法审计 |
| Consul/etcd 配置中心 | 为单机 compose 引入额外运行时依赖，复杂度不匹配 |
| Kubernetes ConfigMap/Secret | 本仓库面向 Docker Compose 现场，K8s 不是默认运行面 |

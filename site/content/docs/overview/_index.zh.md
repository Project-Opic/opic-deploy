---
title: 项目定位
linkTitle: 定位
weight: 1
description: OPIC Deploy 解决什么问题、核心能力、组件关系与职责边界。
---

## 一句话

`opic-deploy` 是 OPIC 开放智能算力平台的**统一部署与运维仓库**：用一个 `.env` 收敛全部配置，
每个组件一个 `stacks/<name>/`，并提供带健康门禁的第一步安装器、离线介质与可观测套件。

## 它解决什么问题

分布式平台在现场起不来，通常不是单个组件的问题，而是：

- 端口、口令、数据目录散落在多份配置里，改一处漏三处；
- 启动顺序靠记忆，依赖未就绪导致首轮脏数据；
- 在线拉镜像失败，离线现场没有可复制的介质；
- 健康检查只看容器 `Up`，不看真实业务身份与 TLS 链。

本仓库把这些问题收敛为四条纪律：**单一配置源、拓扑序编排、离线可交付、门禁可重跑**。

## 核心能力

| 能力 | 说明 |
|---|---|
| 事件总线堆栈 | NATS Server + JetStream，强制 user/password 鉴权；客户端 4222、监控 8222 |
| 流程引擎堆栈 | Temporal Server + PostgreSQL 16 + Web UI + admin-tools；首启自动建表与命名空间 |
| 基础设施堆栈 | database / redis / traefik / zero-trust（ZITADEL）/ casdoor / registry（Harbor） |
| 第一步安装器 | F0~F8 一键编排、幂等；`--no-registry` 适配拿不到 Harbor 安装包的现场 |
| 九项健康门禁 | 统一入口 + 产品域名 + 平台 CA 真实校验；可随时重跑 |
| 离线介质 | `offline-kit/pack.sh` 打包、`install.sh` 消费，含 demo SSO compose |
| 可观测套件 | Grafana 看板、vmalert 规则、file-sd 目标与安装脚本 |

## 与其他组件的关系

| 层次 | 组件 | 关系 |
|---|---|---|
| 入口 | Traefik | 统一 80/443 入口、TLS 终止与子域路由 |
| 身份 | ZITADEL、Casdoor | 运维侧与租户侧双 IdP；本仓库只负责运行堆栈 |
| 数据面 | PostgreSQL、Redis | 本地 compose 可独立起；生产档由 Pigsty 供给 |
| 事件 / 流程 | NATS、Temporal | 第 3 层执行器；语义定义归能力中心 |
| 镜像 | Harbor | registry stack 独立安装，可跳过 |
| 能力中心 | opic-ops / opic-clc / opic-ign 等 | 消费本仓库提供的运行时就绪环境 |

## 职责边界（重要）

本仓库只提供**执行器**。事件编目、订阅关系、编排结构合法性等语义权威归能力中心
（见 `docs/O-SYS-集成说明.md`）。因此：

- 不在本仓库定义事件类型、流程 DSL 或业务规则；
- 组件版本可以升级，但语义契约由能力中心先行发布；
- 部署顺序的判据是拓扑依赖，不是业务优先级。

## 快速导航

- 第一次部署：阅读[快速开始](../quickstart/)。
- 需要理解为什么这样排序：阅读[部署顺序](../domain/)。
- 现场故障：直接查[运维手册](../operations/)的故障速查表。

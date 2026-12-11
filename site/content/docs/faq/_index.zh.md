---
title: FAQ
linkTitle: FAQ
weight: 9
description: >-
  常见问题与实战踩坑速查。
---

### `verify-step1.sh` 报 PG 红，但数据库正常？

门禁按部署档位选择判据：裸 compose 档走容器内 `pg_isready`；HA 档走本机 LB 口 + `PG_CONTAINER_PREFIX*` 容器。先确认档位与 `PG_LB_PORT` / `PG_CONTAINER_PREFIX` 配置，再看红的是「连不上」还是「归属不对」。

### 为什么门禁会「借 Harbor 绿」？

入口里为排障保留了 `Host(localhost)` / `Host(127.0.0.1)` 到 Harbor 的路由。门禁若只看 HTTP 200，未部署的组件会命中 Harbor。正确做法是断言响应身份：出现 Harbor 粘滞 cookie 或 `server: nginx` 即判红。

### 可以跳过 Harbor 安装吗？

可以。`bash bin/install-step1.sh --no-registry` 会跳过 registry stack；其余组件仍按顺序安装。离线现场拿不到 Harbor 安装包时使用。

### 停止后数据还在吗？

在。`teardown-step1.sh` 只逆序停止容器，不删除数据目录与卷。除非明确执行 `down -v` 或手工删除。

### 为什么不能改 `PG_PORT` 的 5432 语义？

同一个键名被多处消费（门禁、compose、运维脚本）；改它等于改三处，容易造成「看起来改了其实没改」。需要换端口时用 `PG_LB_PORT` 等专用键。

### 生产环境也要用本仓库的 compose 数据库吗？

不需要。生产档的数据面由 Pigsty 供给（PG HA、Redis、etcd、pgBackRest），本仓库只负责应用面与入口；详见 `docs/生产部署方案.md`。

### 升级顺序是什么？

与启动顺序一致；回滚相反。升级前先跑门禁建立基线，升级后逐项对比。数据迁移必须先确认向后兼容并做全量备份。

### 如何做离线安装？

在联网环境执行 `offline-kit/pack.sh` 生成带版本与校验和的介质，拷贝到现场后执行 `offline-kit/install.sh`，再跑 `verify-step1.sh`。

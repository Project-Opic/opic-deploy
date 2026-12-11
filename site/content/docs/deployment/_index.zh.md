---
title: 部署指南
linkTitle: 部署指南
weight: 4
description: >-
  构建、部署、迁移与回滚的完整路径。
---

## 构建矩阵

| 产物 | 命令 | 说明 |
|---|---|---|
| 运行环境 | `bash bin/install-step1.sh` | 按 F0~F8 拉起全部基础 stack |
| 单栈 | `bash bin/install-step1.sh <stack>` | 绕过 F0~F1，仅重装指定 stack |
| 离线介质 | `bash offline-kit/pack.sh` | 打包镜像与 compose 资产 |
| 离线安装 | `bash offline-kit/install.sh` | 在目标机导入介质并安装 |
| 生产备份 | `bash bin/backup-prod.sh` | 备份数据面与配置 |

## 部署步骤

### 1. 选择部署档位

- **DEV / 单机**：本仓库 compose 全量拉起，适合验证与培训。
- **生产档**：数据面由 Pigsty 供给（PostgreSQL HA、Redis、etcd、pgBackRest），
  本仓库只负责应用面与入口，详见 `docs/生产部署方案.md`。
### 2. 生产前置检查

1. 主机名、DNS、NTP 与防火墙策略就绪；
2. `opic-net` 网络已创建；
3. 数据目录位于本地 SSD，容量与 inode 满足要求；
4. 平台 CA 与入口证书已替换为生产证书；
5. 离线现场已导入介质并校验校验和。
### 3. 执行安装并验收

```bash
bash bin/install-step1.sh
bash bin/verify-step1.sh
```

验收以统一入口 + 产品域名 + 平台 CA 为准；直连宿主端口只能作为排障第二证据。
### 4. 升级与回滚

1. 升级前跑一次 `verify-step1.sh`，保存基线；
2. 修改对应 stack 的镜像 tag，执行 `docker compose up -d`；
3. 升级后重跑门禁，逐项对比；
4. 回滚 = 改回旧 tag 并 `docker compose up -d`；数据迁移需先确认向后兼容。

## 升级与回滚

- 停止：`bash bin/teardown-step1.sh`（逆序、保留数据）。
- 单栈回滚：恢复旧镜像 tag 后 `docker compose up -d`。
- 数据回滚：使用 `backup-prod.sh` 的备份恢复；恢复前先停止写入面。
- 迁移不可逆时，必须先做全量备份并在维护窗口执行。

## 注意事项

- 禁止在生产使用 `docker compose down -v`，除非已确认数据可丢弃。
- 升级顺序与启动顺序一致；回滚顺序相反。
- 离线介质必须带版本号与校验和，禁止无版本裸包。

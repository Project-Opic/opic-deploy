---
title: 快速开始
linkTitle: 快速开始
weight: 2
description: >-
  主机前置、生成配置、一键安装与最小验证。
---

## 前置条件

| 工具 / 资源 | 版本 | 用途 |
|---|---|---|
| Docker Engine | 24+ | 容器运行时 |
| Docker Compose | v2 | stack 编排 |
| yq | 4.x | 读取/改写 YAML |
| curl / openssl | 系统自带 | 健康检查与证书 |
| 磁盘 | ≥ 20 GiB | 镜像 + 数据护栏 |

## 首次启动

### 1. 获取仓库并生成配置

```bash
git clone https://github.com/Project-Opic/opic-deploy.git
cd opic-deploy
cp .env.example .env
bash bin/gen-env.sh          # 生成复杂度合规的口令，写入 .env
chmod 600 .env
```
### 2. 一键安装（推荐）

```bash
bash bin/install-step1.sh
# 离线现场拿不到 Harbor 安装包时：
bash bin/install-step1.sh --no-registry
# 只重装某个 stack：
bash bin/install-step1.sh nats
```

安装器会依次执行 F0~F8；任一 stack 的 `post-install.sh` 失败即停止，不继续后续 stack。
### 3. 运行健康门禁

```bash
bash bin/verify-step1.sh
```

退出码 0 表示无 FAIL；未部署的 stack 记 warn 跳过。门禁走统一入口与平台 CA，
不使用 `-k`。
### 4. 停止与保留数据

```bash
bash bin/teardown-step1.sh
```

严格逆序停止；数据目录与卷保留，便于下次启动继续使用。

## 验证

- `bash bin/verify-step1.sh # 退出码 0，无 FAIL`
- `curl -fsS http://127.0.0.1:8222/varz # NATS 监控端口`
- `curl -fsS http://127.0.0.1:8233/ # Temporal UI`
- `docker compose ls # 各 stack 处于 running`

## 注意

- 首次安装会生成平台 CA 与入口自签证书；生产环境请替换为受信证书。
- 所有口令只写入 `.env`（权限 600），不要提交到 git，也不要写进文档。
- `--no-registry` 只跳过 Harbor；其余 stack 仍按顺序安装。

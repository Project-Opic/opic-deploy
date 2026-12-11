---
title: 架构
linkTitle: 架构
weight: 3
description: 单一配置源、stack 分层、目录结构与编排模型。
---

## 组织模型

```
opic-deploy/
├── .env                     # 唯一配置源（生成，chmod 600）
├── bin/
│   ├── gen-env.sh           # 生成 .env，填充复杂度合规口令
│   ├── install-step1.sh     # F0~F8 幂等安装
│   ├── verify-step1.sh      # 九项健康门禁
│   ├── teardown-step1.sh    # 逆序停止，数据保留
│   ├── gen-certs.sh         # 平台 CA 与入口证书
│   └── backup-prod.sh       # 生产备份
├── stacks/
│   ├── database/            # PostgreSQL
│   ├── redis/
│   ├── traefik/
│   ├── zero-trust/          # ZITADEL
│   ├── casdoor/
│   ├── registry/            # Harbor
│   ├── nats/
│   └── temporal/
├── observability/           # Grafana / vmalert / file-sd
└── offline-kit/             # pack.sh / install.sh
```

## 四个平面

| 平面 | 内容 | 纪律 |
|---|---|---|
| 配置面 | `.env`、`configs/`、证书 | 单一真相；密钥 600；不入 git |
| 运行面 | Docker Engine、Compose v2、`opic-net` | external 网络先于任何 `compose up` |
| 数据面 | PostgreSQL、Redis、Harbor 数据、NATS JetStream | 本地 SSD，不放 NFS；备份独立 |
| 观测面 | Grafana、vmalert、file-sd、门禁脚本 | 采集早准备、告警晚收口 |

## 编排模型

`install-step1.sh` 把部署拆成固定阶段：

```text
F0 主机与运行时前置
F1 凭据与密钥
F2 数据目录与入口证书
F3~F7 逐栈部署（database → redis → traefik → zero-trust → casdoor → nats → temporal）
      └─ registry 特例：安装器自管，可 --no-registry 跳过
F8 验证收口（verify-step1.sh）
```

每个 stack 可以带 `pre-install.sh` / `post-install.sh`：前者准备前置，后者校验组件并打印接入信息。
**前一栈门禁未过，不进入下一栈**——这是把"顺序"从文档约定变成可执行约束的关键。

## 入口与网络

- `opic-net` 为 external bridge 网络；所有 stack 通过服务名互相访问。
- Traefik 监听 80/443，按 `Host()` 路由到各产品域名；dashboard 仅排障用。
- 门户型门禁必须断言**响应身份**：只要响应带 Harbor 指纹（粘滞 cookie 或 `server: nginx`），
  该门禁不得算绿，避免未部署的组件「借 Harbor 绿」。

## 版本与漂移

- 组件版本在 `stacks/*/docker-compose.yml` 中锁定镜像 tag，不使用 `latest`。
- `manifests/versions.yaml`（如存在）是组件顺序与版本的单一来源；`stack_registry` 从它派生。
- 升级前先跑 `verify-step1.sh` 建立基线，升级后逐项对比，不接受"容器起来了"作为验收。

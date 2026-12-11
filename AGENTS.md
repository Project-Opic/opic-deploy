# AGENTS.md — OPIC Deploy 工作记忆索引（Agent 开工先读本文件）

> 本文件是工作记忆的**索引层**（第二层）。原始记录见 `docs/sessions/`（编年体，只增不改）。
> 维护规则见站点 [工作记忆规范](https://project-opic.github.io/opic-deploy/contribute/session-log/)。

## 项目一句话

OPIC 平台的统一部署与运维仓库：一个 `.env`、每个组件一个 `stacks/<name>/`、一套离线介质；启动正序、停止逆序。

## 必读顺序（新会话开工前）

1. 本文件（索引）
2. 相关 ADR：`site/content/design/adr-00*/`
3. 相关 SPEC/DESIGN：`docs/specs/`
4. 手册：`site/content/docs/`（架构、快速开始、部署、运维、参考）

## 当前状态（2026-12-11 更新）

- ✅ 文档站上线（OINK 主题，GitHub Pages）：https://project-opic.github.io/opic-deploy/
- ✅ 浏览器回归 17/17 通过（含卡片点击与全站链接巡检）：`docs/test-reports/2026-12-11-site/report.md`
- ✅ SDD 流程生效：SPEC 模板、active 队列、Session Log、AGENTS.md 索引
- ✅ 8 个 stack、F0~F8 安装器、九项健康门禁与离线介质可用

## 关键取舍速查

| 主题 | 结论 | 出处 |
|---|---|---|
| 配置源 | 所有组件参数只从唯一 `.env` 取值 | ADR-001 |
| 部署顺序 | 启动正序、停止逆序；J1~J7 判据 | ADR-002 |
| 职责边界 | 只做第 3 层执行器，语义权威归能力中心 | ADR-003 |

## 已否决方案（勿重复提议）

- 每个 stack 各自维护 `.env` 或 `docker-compose.override.env`（制造第二份真相）
- 依赖 Docker Compose 默认网络而非显式 external `opic-net`
- 按字母序或并行拉起全部 stack（破坏拓扑序与故障定位）
- 把事件编目、订阅关系、流程定义写进本仓库（越权成为语义权威）
- 用 `curl -k` 跳过 TLS 校验做健康门禁

## 下一步方向（按优先级）

1. 生产档 HA：Pigsty 数据面 + 多节点入口的现场演练
2. 离线介质版本化：介质清单、校验和与升级包
3. 观测规则与 runbook 联动：告警项直接链接排障章节

## 会话索引

| 日期 | 主题 | 记录 |
|---|---|---|
| 2026-12-11 | 文档站上线 + SDD 流程建立 | `docs/sessions/2026-12-11-docs-bootstrap.md` |
| 2026-12-11 | 栏目卡片链接 404 排查与修复（OINK v1.7.0 尾斜杠根路径） | `docs/sessions/2026-12-11-card-links-fix.md` |

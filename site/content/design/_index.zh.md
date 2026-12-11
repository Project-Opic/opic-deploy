---
title: 设计
linkTitle: 设计
weight: 20
description: >-
  架构决策记录（ADR）：关键取舍、边界与被否决方案。
---

架构决策记录（Architecture Decision Record）记录"为什么这样做"，与代码同等重要。

{{< cards >}}
{{< card link="/design/adr-001/" title="ADR-001">}}所有组件参数只从唯一 .env 取值，禁止第二份真相。{{< /card >}}
{{< card link="/design/adr-002/" title="ADR-002">}}用拓扑序编排 stack，并把顺序从文档约定变成可执行约束。{{< /card >}}
{{< card link="/design/adr-003/" title="ADR-003">}}部署仓库不承载事件编目、订阅关系与流程定义。{{< /card >}}
{{< /cards >}}

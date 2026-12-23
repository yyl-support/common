# CI 调度测试体系 · 完整架构图

**定位**：面向多集群联邦调度的分层 CI 测试体系。从上到下依次是：输入 → 知识与 AI → 测试服务 → 测试保真层 → 被测对象 → 闭环。

```mermaid
flowchart TB
  S1["1. 输入<br/>团队：事故 / 告警 / 复盘 / CI 失败<br/>生产观测（只读）：Karmada 控制面 + 成员集群<br/>生产漂移：Cluster / Node / 容量 / 版本变化"]

  S2["2. 知识与 AI<br/>错误库 / 场景目录 / 断言库 / 快照索引（Git，版本化，PR）<br/>AI Skills：sched-test / incident-to-scenario / coverage-gap / failure-triage<br/>AI 产出候选 → 人工审核 → 场景晋级"]

  S3["3. 测试服务（独立于生产 Karmada）<br/>入口：API / Portal / CLI；RBAC / 配额 / 审批<br/>编排：队列 / 并发 / TTL / 清理<br/>能力：快照服务 · 环境服务 · 执行引擎 · 断言与证据（Run Ledger）"]

  S4["4. 测试保真层（按问题路由）<br/>P1 仿真回归：Karmada + KWOK + 快照；集群间 / 集群内调度<br/>P1.5 影子预演：只读真实输入，候选策略 shadow，不写回<br/>P2 真实灰度：Canary + ChaosBlade；观测 / 晋级 / 回滚<br/>L2/L3 真实运行时：真实 kubelet · 真 NPU/GPU · CNI/CSI"]

  S5["5. 被测对象<br/>Karmada：scheduler / controller-manager / estimator / webhook<br/>arc-fedsched：dispatcher / reservation / accounting<br/>resource-api / 自定义调度器 · 节点运行时 / 设备"]

  S6["6. 闭环 · 门禁 · 治理<br/>结果回流：Run Ledger / 报告 / 失败分类 / 复盘 → 错误库<br/>漂移驱动：生产变化 → 快照刷新 → 重跑相关场景<br/>CI/CD 门禁：PR → nightly → release → canary 晋级 / 回滚<br/>治理：RBAC · 审批 · 脱敏 · 影响范围控制 · Kill Switch · TTL · 审计"]

  S1 -->|提交 / 脱敏 / 只读采集| S2
  S2 -->|场景 / 快照 / 候选| S3
  S3 -->|编排 / 分配环境| S4
  S4 -->|下发 / 注入 / 观测| S5
  S5 -->|运行结果 / 证据| S6
  S6 -.->|复盘 / 漂移 / 门禁反馈| S1
```

## 分层说明

| 层 | 作用 |
|---|---|
| **1. 输入** | 团队提交事故 / 告警 / 复盘 / CI 失败；只读观测生产 Karmada 与成员集群；捕获生产漂移 |
| **2. 知识与 AI** | 错误库、场景目录、断言库、快照索引版本化；AI Skills 读取知识、生成候选场景、分析覆盖度与失败分诊 |
| **3. 测试服务** | 统一入口、RBAC / 配额 / 审批；编排任务；提供快照、环境、执行、断言与证据能力 |
| **4. 测试保真层** | 按问题选择 P1 仿真、P1.5 影子、P2 真实灰度、L2/L3 真实运行时 |
| **5. 被测对象** | Karmada、arc-fedsched、resource-api / 自定义调度器、节点运行时与设备 |
| **6. 闭环** | 结果回流错误库；生产漂移驱动快照刷新与重跑；CI/CD 门禁与治理 |

**边界**：P1 仿真不替代真实运行时；AI 只生成候选，人工审核后晋级；P2 的 Canary / ChaosBlade 需要审批、观测与回滚。

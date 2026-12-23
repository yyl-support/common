# CI 调度测试体系 · 完整架构图

**定位**：面向多集群联邦调度的分层 CI 测试体系：P1 仿真回归、P1.5 影子预演、P2 真实灰度、L2/L3 真实运行时，并用测试服务、知识库和 CI/CD 门禁形成持续闭环。

```mermaid
flowchart TB
  subgraph L1["① 输入与知识资产"]
    direction LR
    A["团队 / 成员<br/>事故 · 告警 · 复盘 · CI 失败"]
    B["生产观测（只读）<br/>Karmada 控制面 · 成员集群"]
    C["知识库（Git，版本化）<br/>错误库 · 场景目录 · 断言库"]
    D["AI Skills<br/>sched-test · incident-to-scenario<br/>coverage-gap · failure-triage"]
    A -->|PR / 脱敏| C
    B -->|只读观测| C
    C -->|读取| D
    D -.->|候选场景 / 人工审核| C
  end

  subgraph L2["② 测试服务（独立于生产 Karmada）"]
    direction LR
    E["入口 / 自助<br/>API · Portal · CLI<br/>RBAC · 配额 · 审批"]
    F["编排器<br/>队列 · 并发 · TTL · 清理"]
    G["快照服务<br/>采集 · 脱敏 · 版本 · 校验"]
    H["环境服务<br/>测试 Karmada + 成员<br/>KWOK / 轻量成员 / 真 kubelet"]
    I["执行引擎<br/>场景步骤 · clusterloader2<br/>ChaosBlade / canary 编排"]
    J["断言 & 证据<br/>不变量 · 调度结果<br/>Run Ledger · 报告"]
    E --> F
    F --> G
    F --> H
    F --> I
    I --> J
  end

  subgraph L3["③ 测试保真层（按问题路由）"]
    direction LR
    K["P1 仿真回归<br/>Karmada + KWOK + 快照<br/>集群间 / 集群内调度"]
    L["P1.5 影子预演<br/>真实输入只读复制<br/>候选策略 shadow"]
    M["P2 真实灰度<br/>Canary + ChaosBlade<br/>观测 · 晋级 · 回滚"]
    N["L2 / L3 真实运行时<br/>真实 kubelet · 真 NPU/GPU<br/>CNI/CSI · 设备插件"]
  end

  subgraph L4["④ 被测对象（SUT）"]
    direction LR
    O["Karmada<br/>scheduler · controller-manager<br/>estimator · webhook"]
    P["arc-fedsched<br/>dispatcher · reservation<br/>accounting"]
    Q["resource-api / 自定义调度器"]
    R["节点运行时 / 设备<br/>kubelet · 设备插件 · CNI/CSI"]
  end

  subgraph L5["⑤ 闭环 · 门禁 · 治理"]
    direction LR
    S["结果回流<br/>报告 / 失败分类 / 复盘<br/>→ 错误库（人工审核）"]
    T["漂移驱动<br/>生产 Cluster / Node 变化<br/>→ 快照刷新 → 重跑"]
    U["CI/CD 门禁<br/>PR → nightly → release<br/>→ canary 晋级 / 回滚"]
    V["指标与审计<br/>调度 / 收敛 / 覆盖度<br/>成本 · 配额 · 审计"]
  end

  L1 -->|提交 / 触发 / 查询| L2
  L2 -->|编排 / 环境 / 快照| L3
  L3 -->|下发 / 注入 / 观测| L4
  L2 -->|运行结果 / 证据| L5
  L5 -.->|复盘 / 漂移 / 门禁反馈| L1
  L5 -.->|门禁 / 重跑| L2
```

## 五层说明

| 层 | 作用 | 关键内容 |
|---|---|---|
| **① 输入与知识资产** | 真实问题、生产状态和 AI 能力进入测试体系 | 团队提交事故/告警/复盘/CI 失败；只读观测生产 Karmada 与成员集群；错误库、场景目录、断言库版本化；AI Skills 读取知识、生成候选场景 |
| **② 测试服务** | 让大家“既取即用”，统一执行与留痕 | API/Portal/CLI、RBAC/配额/审批；编排器；快照服务；环境服务；执行引擎；断言与证据/Run Ledger |
| **③ 测试保真层** | 按问题类型选择最合适的验证环境 | P1 仿真回归（Karmada + KWOK + 快照）、P1.5 影子预演（只读真实输入、不写回）、P2 真实灰度（Canary + ChaosBlade）、L2/L3 真实运行时（真 kubelet/真 NPU/GPU） |
| **④ 被测对象** | 被验证的调度与运行时组件 | Karmada、arc-fedsched、resource-api / 自定义调度器、节点运行时与设备 |
| **⑤ 闭环 · 门禁 · 治理** | 把每次测试变成下一次测试的输入 | 结果回流错误库；生产漂移驱动快照刷新与重跑；CI/CD 门禁；指标、审计、配额 |

**贯穿治理**：RBAC · 审批 · 脱敏 · 最小权限 · 影响范围控制（blast radius）· Kill Switch · TTL · 审计 · 成本与配额。

**边界说明**

- P1 仿真验证调度与控制面语义，不替代真实运行时；真实 kubelet、镜像、CNI/CSI、NPU/GPU 设备由 L2/L3 承接。
- AI 只负责读取、聚类、生成候选场景与分诊；场景是否进入基础回归、是否执行 P2 真实灰度，必须经过人工审核和安全门禁。
- P2 的 Canary 与 ChaosBlade 需要审批、观测指标、回滚预案和影响范围控制；不在生产环境无审批执行。

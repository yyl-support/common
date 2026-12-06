flowchart TB
  classDef in fill:#eef3f8,stroke:#7b93ad
  classDef proc fill:#ffffff,stroke:#5b8cba
  classDef core fill:#fff6e0,stroke:#d99a00,stroke-width:2px
  classDef noti fill:#e9f7ee,stroke:#3f9d5c
  classDef ext fill:#f2f2f2,stroke:#8c8c8c
  classDef out fill:#e8eef7,stroke:#5b8cba

  subgraph L1["① 输入层 · 拿数据、定口径"]
    direction TB
    T1["触发<br/>定时多点 / 手动单次 / 常驻"]:::in
    S1["GitHub Issues 适配器<br/>Issue 列表 + 评论 · 时间线 · 指派事件"]:::in
    S2["表格适配器<br/>Issue 跟踪表 + 轮值计划表"]:::in
    S3["映射表适配器<br/>工号 · 标签负责人"]:::in
    CFG["配置与列定义<br/>仓库 · 筛选口径 · 列位置 · 接收人"]:::in
    CACHE["本地缓存<br/>源不可用时沿用上次快照"]:::in
    NORM["归一化<br/>统一 Issue 记录 + 人员 / 轮值上下文"]:::in
  end

  subgraph L2["② 信息处理层 · 算清谁负责、说清楚"]
    direction TB
    P1["解析与字段映射<br/>不同来源收敛为同一模型"]:::proc
    P2["筛选<br/>未关闭 / 已 triaged 未处理 / 超期阈值"]:::proc
    P3["责任人归属<br/>直接取值 · 指派链回溯 · 轮值兜底"]:::core
    P4["聚合统计<br/>按责任人 / 标签 / 状态 / 超期天数"]:::proc
    P5["渲染<br/>结构化报告 + 播报文案"]:::proc
    P6["落盘归档<br/>按日期存档，可回溯排障"]:::proc
  end

  subgraph L3["③ 消息通知层 · 送到人"]
    direction TB
    N1["消息组装<br/>汇总一条 + 按人切片 @"]:::noti
    N2["通道适配器<br/>WeLink / 小鲁班"]:::noti
    N3["发送策略<br/>无凭证仅落盘 · 失败重试 · 降级"]:::noti
    N4["发送回执<br/>成功 / 失败回写"]:::noti
  end

  subgraph EXT["外部系统"]
    direction LR
    X1["GitHub"]:::ext
    X2["Google Sheets"]:::ext
    X3["WeLink"]:::ext
    X4["小鲁班"]:::ext
  end

  F1["产物<br/>报告 JSON + 播报 TXT"]:::out

  T1 --> S1
  T1 --> S2
  T1 --> S3

  X1 --> S1
  X2 --> S2
  X2 --> S3

  S1 --> NORM
  S2 --> NORM
  S3 --> NORM
  S1 -.->|"落缓存"| CACHE
  S2 -.->|"落缓存"| CACHE
  CACHE -.->|"降级快照"| NORM
  CFG -.->|"列定义 / 筛选口径 / 接收人"| P1

  NORM --> P1
  P1 --> P2
  P2 --> P3
  P3 --> P4
  P4 --> P5
  P5 --> P6
  P5 --> N1

  P6 --> F1

  N1 --> N2
  N2 --> N3
  N3 --> N4
  N3 --> X3
  N3 --> X4
  N4 -.->|"回写状态"| F1

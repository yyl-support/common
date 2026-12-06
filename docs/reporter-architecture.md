# 两个 Issue Reporter 的系统架构图

两套实现用同一套分层画法（数据源 → 触发 → 处理 → 产出 → 通知），方便对照。只画架构层面的组件与流向，不展开到模块内部。

---

## 一、WeLink Issue Reporter（GitHub 源）

```mermaid
flowchart TB
  classDef src fill:#eef3f8,stroke:#7b93ad
  classDef proc fill:#ffffff,stroke:#5b8cba
  classDef core fill:#fff6e0,stroke:#d99a00,stroke-width:2px
  classDef out fill:#e9f7ee,stroke:#3f9d5c
  classDef sup fill:#f7f7f7,stroke:#9a9a9a

  subgraph S1["数据源"]
    direction LR
    A1["GitHub<br/>Issue · 评论 · 事件流"]:::src
    A2["Google Sheets<br/>人员 / 标签映射"]:::src
  end

  subgraph S2["触发"]
    B1["定时 · 每日三次<br/>或手动执行"]:::proc
  end

  subgraph S3["处理"]
    direction LR
    C1["筛选<br/>已 triaged 且未处理"]:::proc
    C2["采集详情<br/>评论 / 时间线 / 指派"]:::proc
    C3["责任归属<br/>指派链回溯 · 轮值兜底"]:::core
    C4["生成<br/>报告 + 通知文案"]:::proc
  end

  subgraph S4["产出"]
    direction LR
    D1["分析报告 JSON"]:::out
    D2["通知文案"]:::out
  end

  subgraph S5["通知"]
    E1["WeLink<br/>汇总 + 个人提醒"]:::out
  end

  F1["配置 · 本地缓存 · 网络代理"]:::sup

  B1 --> C1
  A1 --> C1
  A1 --> C2
  A2 --> C3
  C1 --> C2
  C2 --> C3
  C3 --> C4
  C4 --> D1
  C4 --> D2
  D2 --> E1
  F1 -.-> C2
  F1 -.-> E1
```

要点：数据是「生的」，所以要现场采证据、自己算责任人；缓存与代理是它的两根拐杖。

---

## 二、Issue Reporter（表格源）

```mermaid
flowchart TB
  classDef src fill:#eef3f8,stroke:#7b93ad
  classDef proc fill:#ffffff,stroke:#5b8cba
  classDef core fill:#fff6e0,stroke:#d99a00,stroke-width:2px
  classDef out fill:#e9f7ee,stroke:#3f9d5c
  classDef sup fill:#f7f7f7,stroke:#9a9a9a

  subgraph S1["数据源"]
    direction LR
    A1["Issue 跟踪表<br/>明细 · 是否关闭 · 责任人"]:::src
    A2["轮值计划表<br/>当周值班"]:::src
  end

  subgraph S2["触发"]
    B1["定时 · 每日一次<br/>或手动执行"]:::proc
  end

  subgraph S3["处理"]
    direction LR
    C1["下载并解析<br/>按列定义读取"]:::proc
    C2["过滤<br/>仅保留未关闭"]:::proc
    C3["拆分<br/>已分配 / 未分配"]:::core
    C4["汇总渲染<br/>统计 + 按人明细"]:::proc
  end

  subgraph S4["产出"]
    D1["按日期文本文件"]:::out
  end

  subgraph S5["通知"]
    E1["小鲁班<br/>群播报 + @责任人"]:::out
  end

  F1["配置 · 列定义 · 运行日志"]:::sup

  B1 --> C1
  A1 --> C1
  A2 --> C4
  C1 --> C2
  C2 --> C3
  C3 --> C4
  C4 --> D1
  C4 --> E1
  F1 -.-> C1
```

要点：数据是「熟的」，表格本身就是整理结果，所以没有采集与责任回溯，处理集中在解析、拆分与渲染。

---

## 三、两张图的对位关系

| 位置 | WeLink 版 | 表格版 |
|---|---|---|
| 数据源 | GitHub + 映射表 | Issue 跟踪表 + 轮值表 |
| 触发 | 每日三次 | 每日一次 |
| 处理核心 | 责任归属（回溯 + 兜底） | 拆分与汇总（值已现成） |
| 产出 | 报告 + 文案 | 单一日志文本 |
| 通知 | WeLink 汇总 + 个人 | 小鲁班群播报 |

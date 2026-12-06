# WeLink Issue Reporter 架构概览

## 一句话定位

定时拉取 GitHub 上已打 `triaged` 标签但长期未处理的 Issue，分析其责任归属，生成提醒清单并通过 WeLink 通知相关责任人。

## 整体架构

```mermaid
flowchart LR
    subgraph 外部数据源
        GH[GitHub 仓库<br/>vllm-ascend]
        GS[Google Sheets<br/>工号/标签映射]
    end

    subgraph 调度层
        SCH[定时调度器<br/>每天 08:00 / 14:00 / 19:00]
    end

    subgraph 核心处理层
        P[流程编排 Pipeline]
        P0[数据同步]
        P1[Issue 筛选]
        P2[详情采集]
        P3[责任归属分析]
        P4[报告生成]
        P5[通知文案生成]
        P6[消息发送]
    end

    subgraph 输出
        F1[分析报告 JSON]
        F2[通知文案 TXT]
        WL[WeLink 消息<br/>汇总 + 个人]
    end

    SCH --> P
    P --> P0 --> GS
    P --> P1 --> GH
    P --> P2 --> GH
    P --> P3
    P --> P4 --> F1
    P --> P5 --> F2
    P --> P6 --> WL
```

## 处理流程

```mermaid
flowchart TD
    A[开始] --> B[同步人员与标签映射]
    B --> C[拉取近期已 triaged 的 Issue]
    C --> D{有符合条件的 Issue?}
    D -- 否 --> Z[结束]
    D -- 是 --> E[采集评论 / 时间线 / 指派事件]
    E --> F[分析指派链<br/>确定最终负责人]
    F --> G[生成分析报告]
    G --> H[生成 WeLink 通知文案]
    H --> I[发送汇总消息与个人提醒]
    I --> Z
```

## 模块职责

| 模块 | 职责 |
| --- | --- |
| 调度器 | 按固定时间点触发完整流程，或手动执行一次 |
| 流程编排 | 串联各步骤，处理异常与缓存降级 |
| 数据同步 | 从 Google Sheets 同步工号、标签负责人等映射 |
| Issue 筛选 | 找出近期已 triaged 且未关闭的 Issue |
| 详情采集 | 获取评论、时间线、指派与提及记录 |
| 责任归属分析 | 沿指派链回溯，结合标签与轮值规则确定负责人 |
| 报告生成 | 输出结构化的分析结果 |
| 通知生成 | 按责任人汇总成提醒文案 |
| 消息发送 | 通过 WeLink 推送汇总与个人消息 |

## 数据与配置

- **配置**：仓库、筛选条件、代理、表格地址、通知接收人等统一放在 `config.yaml`。
- **本地数据**：人员映射、标签映射、采集结果、分析报告、通知文案均落盘到 `data/`，用于缓存与排障。
- **运行环境**：需公司网络代理访问 GitHub 与 Google Sheets。

## 关键设计点

- **缓存降级**：表格同步失败时沿用本地缓存，流程不中断。
- **责任链分析**：不是简单取当前 assignee，而是回溯历史指派与标签规则。
- **轮值兜底**：无人认领的 Issue 按创建时间分配给当日轮值 maintainer。
- **发送可选**：未提供 WeLink 凭证时仅生成报告与文案，不发送消息。

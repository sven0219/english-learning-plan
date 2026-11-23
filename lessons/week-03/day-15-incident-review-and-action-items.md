# Day 15 — Incident Review and Action Items

## 1. Daily Passage

> At today’s incident review, we discussed a short application interruption in the test environment. The service recovered after the team restored the previous configuration. Our SLA, or service level agreement, was not affected, but the interruption showed a gap in the rollback instructions. I understand the request to try the change again today, but I have one concern: the cause is not confirmed. From a business perspective, a clear recovery plan is more important than saving one day. The next change time is TBD, or to be determined, after another test. Are we aligned on this approach? Let me summarize the action items. The development team will review the change, the infrastructure team will improve the rollback steps, and the service owner will approve the next test. We will circle back on Monday and make a decision.

## 2. Key Meeting and Business Phrases

- `I understand the request, but I have one concern.` — 我理解这个请求，但我有一个担忧。（用于会议中礼貌表达不同意见。）
- `From a business perspective, ...` — 从业务角度看……（适合会议和邮件中说明建议的业务理由。）
- `Are we aligned on this approach?` — 我们是否对这个方案达成一致？（用于确认团队共识。）
- `Let me summarize the action items.` — 我来总结一下行动项。（主要用于会议结尾。）
- `We will circle back on ...` — 我们将在……再次讨论。（适合会议和邮件；应给出明确的日期或触发条件。）

## 3. Abbreviations in Context

| Abbreviation | Full form | 中文含义 | Usage note |
|---|---|---|---|
| SLA | Service level agreement | 服务级别协议 | 常用于服务目标、响应时间和责任讨论，口语和文档中都常见；具体要求应以约定内容为准。 |
| TBD | To be determined | 待决定 | 常见于计划和状态表；表示尚未作出决定，与已有初步安排但待确认的TBC不同。 |

## 4. Replace and Practice

- `a short application interruption` → `a failed deployment check` / `a slow response`
- `restored the previous configuration` → `restarted the test service` / `used the earlier version`
- `improve the rollback steps` → `add another test` / `update the recovery notes`
- `circle back on Monday` → `review the result by EOD` / `make a decision on Friday`

## 5. Questions

1. How did the service recover?
2. What gap did the interruption show?
3. Why does the speaker disagree with trying the change again today?
4. What are the three action items?

## 6. Retelling Challenge

不看原文，复盘一个完全虚构的服务中断，说明恢复方式、SLA状态、风险、TBD决定、三个行动项和下次讨论时间。

## 7. Review Checklist

- Day 1 — Read and repeat: [ ]
- Day 2 — Replace the interruption and recovery action: [ ]
- Day 4 — Retell and raise one concern: [ ]
- Day 7 — Summarize the decision and action items without notes: [ ]

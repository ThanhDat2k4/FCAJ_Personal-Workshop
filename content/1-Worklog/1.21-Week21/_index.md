---
title: "Week 21 Worklog"
date: 2024-01-01
weight: 11
chapter: false
pre: " <b> 1.21. </b> "
---

### Week 21 Objectives:

* Keep the input screen and ledger in sync.
* Check monthly and weekly transaction grouping.
* Identify what remains available offline.

### Tasks to be carried out this week:

**[Proposed — to confirm]** Event dates are confirmed. Project tasks are provisionally assigned to the other dates.

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Monday | Explore integrating Tailwind CSS with Vite. Trace how React shares session state, switches views and refreshes the ledger after a save. | 16/11/2026 | 16/11/2026 | [Vite – Build](https://vite.dev/guide/build.html) · [Tailwind CSS – Vite](https://tailwindcss.com/docs/installation/using-vite) · [React – Shared state](https://react.dev/learn/sharing-state-between-components) |
| Tuesday | Compare history filters with dashboard totals. Calculate net cash flow for an illustrative 120,000 VND income and 20,000 VND expense total. | 17/11/2026 | 17/11/2026 | [React – Shared state](https://react.dev/learn/sharing-state-between-components) · [DynamoDB – Query filters](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Query.FilterExpression.html) |
| Wednesday | Read the monthly projection formula and identify when rounding occurs. Check how the comparison handles a zero prior-month expense total. | 18/11/2026 | 18/11/2026 | [Python – Decimal](https://docs.python.org/3.12/library/decimal.html) · [Python – Calendar](https://docs.python.org/3.12/library/calendar.html) |
| Thursday | Trace GET /trends/weekly to the Recharts stacked bars. Compare empty weeks, an unfinished week and entries close to midnight on Sunday. | 19/11/2026 | 19/11/2026 | [Recharts – Stacked bars](https://recharts.github.io/examples/StackedBarChartWithHorizontalLine/) · [Python – datetime](https://docs.python.org/3.12/library/datetime.html) · [DynamoDB – Key conditions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Query.KeyConditionExpressions.html) |
| Friday | Review CSV output with a UTF-8 BOM and protection for formula-like cells. Distinguish the service worker from the IndexedDB outbox during a connection loss. | 20/11/2026 | 20/11/2026 | [Python – CSV](https://docs.python.org/3.12/library/csv.html) · [MDN – IndexedDB](https://developer.mozilla.org/en-US/docs/Web/API/IndexedDB_API/Using_IndexedDB) · [MDN – Service workers](https://developer.mozilla.org/en-US/docs/Web/API/Service_Worker_API/Using_Service_Workers) |
| Saturday | I attended AWS Student Community Day Vietnam 2026 at Bitexco. The Student Builders’ talks gave me an idea for presenting a student project through a small example before discussing the technology. | 21/11/2026 | 21/11/2026 | [Event 5](../../4-eventparticipated/4.5-event5/) |

### Achievements in Week 21:

* I get a net inflow of 100,000 VND in the example. It describes the selected period and cannot establish a bank balance.
* I keep empty weeks on the chart for continuity and exclude unfinished weeks from the average.
* If a manual save loses its response, I’d check history before retrying. The outbox can retain a pending entry even if the first request reached the server.

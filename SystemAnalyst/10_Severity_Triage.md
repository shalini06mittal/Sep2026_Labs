# Defect Severity and Triage

## Table of Contents

- [1. Triage Outcomes Other Than "Fix"](#1-triage-outcomes-other-than-fix)
- [2. Triage Metrics for Stakeholders](#2-triage-metrics-for-stakeholders)
  - [2.1 Open Defects by Severity and Trend Over Time](#21-open-defects-by-severity-and-trend-over-time)
  - [2.2 Defects Found per Test Cycle Versus Fixed](#22-defects-found-per-test-cycle-versus-fixed)
  - [2.3 Age of the Oldest Open Critical and Major Defects](#23-age-of-the-oldest-open-critical-and-major-defects)
  - [2.4 Defect Leakage](#24-defect-leakage)
  - [2.5 Summary: What to Communicate to Stakeholders](#25-summary-what-to-communicate-to-stakeholders)
- [3. Assigning Severity](#3-assigning-severity)
  - [3.1 Worked Examples](#31-worked-examples)
  - [3.2 Major vs Critical](#32-major-vs-critical)
  - [3.3 Example 1: Stale Cash Balance](#33-example-1-stale-cash-balance)
  - [3.4 Example 2: SQL Fragment on the Error Page](#34-example-2-sql-fragment-on-the-error-page)
  - [3.5 Quick Severity Check](#35-quick-severity-check)

---

## 1. Triage Outcomes Other Than "Fix"

Not every reported defect will result in a code fix. Sometimes the issue is already known, sometimes the application is behaving correctly, and sometimes the requirement itself needs to change.

| Outcome | What it means | When is it used? | Example |
| --- | --- | --- | --- |
| **Duplicate** | The same defect has already been reported. | Another tester reports an issue that is already logged. | Two testers report that the portfolio status is stuck on NEW. The second report is marked Duplicate and linked to the first defect. |
| **Not a defect** | The application is behaving as expected. | The tester misunderstood the requirement or expected different behaviour. | A tester reports that selling 2.5 units is rejected. However, the requirement says only whole units can be sold. The application is correct. |
| **Change request** | The reported behaviour is not covered by the existing requirement, but someone wants the functionality changed or enhanced. | A stakeholder requests new or modified functionality. | A client asks for a confirmation message whenever a large order is placed. This was never part of the original requirement. |
| **Deferred** | The defect is accepted as genuine, but fixing it is postponed. | The team decides to fix it in a future release rather than the current one. | Average cost displays unnecessary decimal places. It is a genuine cosmetic issue, but the team decides to fix it in the next release. |

---

## 2. Triage Metrics for Stakeholders

**Triage metrics** are measurements that help project managers, business stakeholders, product owners and technical leads understand the quality of an application and the progress of defect resolution.

Stakeholders may not want to know every individual defect. They want to know:

- How many problems exist?
- How serious are they?
- Is the team fixing them?
- Are critical issues remaining unresolved?
- Are we discovering problems too late in the testing process?

Each metric is explained below with a banking application example.

### 2.1 Open Defects by Severity and Trend Over Time

**What does it mean?** It tells stakeholders:

- How many defects are currently unresolved?
- How serious are these defects?
- Is the number of open defects increasing or decreasing over time?

Severity indicates the impact of a defect on the application. For example:

| Severity | Open defects |
| --- | --- |
| Critical | 2 |
| Major | 8 |
| Medium | 15 |
| Minor | 10 |
| **Total** | **35** |

**Trend over time** (open defects at the end of each week, as shown in the source chart):

| Severity | Week 1 | Week 2 | Week 3 | Week 4 |
| --- | ---: | ---: | ---: | ---: |
| Critical | 8 | 6 | 4 | 2 |
| Major | 15 | 13 | 10 | 8 |
| Medium | 20 | 19 | 17 | 15 |

**How should stakeholders interpret this?** The number of open defects is decreasing, including critical defects. This suggests that the team is making progress. However, even two unresolved critical defects may prevent the application from going live.

**What does this help decide?** Whether the application is becoming stable enough for release.

### 2.2 Defects Found per Test Cycle Versus Fixed

**What does it mean?** It compares:

- How many new defects testers discover during a testing cycle.
- How many defects developers fix during that cycle.

| Test cycle | New defects found | Defects fixed |
| --- | ---: | ---: |
| Cycle 1 | 30 | 10 |
| Cycle 2 | 20 | 25 |
| Cycle 3 | 12 | 20 |
| Cycle 4 | 5 | 15 |

**How should stakeholders interpret this?**

- **Cycle 1:** Many defects are being discovered, but fewer are being fixed.
- **Cycle 2:** The development team is fixing more defects than testers are finding.
- **Cycles 3 and 4:** The number of newly discovered defects is reducing, while fixes continue.

This is generally a positive trend. However, a defect marked as fixed is not necessarily verified as resolved. Testers must retest it.

**What does this help decide?** Whether the development team is keeping up with the defects discovered by testing.

### 2.3 Age of the Oldest Open Critical and Major Defects

**What does it mean?** It measures how long the most serious unresolved defects have remained open.

| Defect ID | Severity | Description | Age |
| --- | --- | --- | --- |
| BUG-101 | Critical | Money transferred twice | 8 days |
| BUG-108 | Critical | Login unavailable | 2 days |
| BUG-115 | Major | Incorrect portfolio valuation | 15 days |
| BUG-120 | Major | Transaction history not loading | 5 days |

- The oldest Critical defect is 8 days old.
- The oldest Major defect is 15 days old.

**Why is this important?** Imagine a defect involving duplicate money transfers has remained unresolved for eight days. Even if the team has fixed 50 other defects, this one issue could create serious financial consequences.

The age of a defect helps stakeholders identify issues that may be stuck because of:

- Technical complexity.
- Lack of resources.
- Dependencies on another team.
- Difficulty reproducing the issue.
- Delayed prioritisation.

**What does this help decide?** Whether an unresolved high-impact defect needs escalation or additional resources.

### 2.4 Defect Leakage

This is a particularly important metric.

**What is defect leakage?** Defect leakage refers to defects that escape one testing phase and are discovered in a later phase.

**Example:** We are developing an online banking application.

1. During **System Testing**, testers verify that customers can transfer money successfully. However, they don't test what happens when the same transfer request is submitted twice due to a network timeout.
2. During **UAT**, a business user discovers that retrying the transaction results in duplicate money transfers.

This is defect leakage: the defect escaped System Testing and was discovered during UAT.

**How do we measure it?** A commonly used calculation is:

```text
Leakage % = (Defects found in UAT that escaped System Testing
             ÷ (Total defects found in System Testing + UAT)) × 100
```

**Example:**

- Defects found during System Testing = 80
- Defects found during UAT that System Testing missed = 20

```text
Leakage = 20 ÷ (80 + 20) × 100 = 20%
```

This means 20% of the defects discovered across these two phases were missed during System Testing.

**What does this help decide?** Whether the testing process is effective enough or whether the team needs:

- Better test scenarios.
- More realistic test data.
- Improved requirement coverage.
- Additional integration testing.
- Better collaboration with business users.

### 2.5 Summary: What to Communicate to Stakeholders

A System Analyst should be ready to answer the following stakeholder questions:

| Metric | Stakeholder's key question |
| --- | --- |
| Open defects by severity | How many unresolved problems do we have, and how serious are they? |
| Trend over time | Are things improving or getting worse? |
| Defects found vs fixed | Is the team resolving defects fast enough? |
| Age of oldest Critical/Major defects | Are serious issues remaining unresolved for too long? |
| Defect leakage | Are we missing defects during earlier testing phases? |

---

## 3. Assigning Severity

> Severity is not determined by how irritating a defect is, how difficult it is to fix, or how much code it affects. **It is determined by the consequences of the defect.**

### 3.1 Worked Examples

| # | Defect summary | Severity | Priority | Reason |
| --- | --- | --- | --- | --- |
| 1 | Cash balance shows old value until sign-out and sign-in | Major | High | Users see outdated financial information. This can lead to incorrect decisions, even though signing in again refreshes the balance. |
| 2 | Error page shows a SQL fragment when quantity is 2.5 | Major | High | Exposes internal database information, potentially revealing implementation details to attackers. Also indicates poor input handling. |
| 3 | Submit button focus outline invisible | Minor (potentially Major) | Medium | Creates an accessibility issue for keyboard users who cannot easily identify which element has focus. |
| 4 | Order history sorted oldest first | Minor (assuming newest-first is required) | Low | Makes recent transactions harder to find, but users can still access the transaction history. |
| 5 | SUSPENDED account order accepted on the desk channel | Critical | Critical | Violates an important business rule and allows prohibited trading activity. Could cause serious financial and regulatory consequences. |

### 3.2 Major vs Critical

| Criteria | Major | Critical |
| --- | --- | --- |
| Business impact | Significant impact on business operations | Severe impact on business or business continuity |
| Functionality | Important functionality is impaired, but some workaround may exist | Essential functionality is broken or a critical business control is bypassed |
| Users affected | May affect a group of users or an important feature | May affect many users or create serious consequences for even one user |
| Workaround | Usually some workaround exists | Often no acceptable workaround |
| Release impact | May prevent release depending on circumstances | Usually a release blocker |

**An easy way to explain it:**

- **Major:** The application has an important problem, but the business can potentially continue operating.
- **Critical:** The application has a problem that creates an unacceptable business, financial, security or regulatory risk.

### 3.3 Example 1: Stale Cash Balance

**Why not automatically Critical?**

- The transaction itself succeeded.
- The actual account balance is correct.
- The user can refresh the information by signing in again.
- The problem is with displaying stale information, not necessarily incorrect financial processing.

**When could it become Critical?** Consider another situation: the customer sees $10,000 and places another order assuming that they have $10,000 available, when the actual available cash is different. If the stale balance causes incorrect trading decisions, rejected orders, overspending or financial loss, the impact could justify Critical severity.

> **Teaching point:** A stale balance is not automatically Critical. We need to understand whether it is merely a display issue or whether it affects financial decisions and transactions.

### 3.4 Example 2: SQL Fragment on the Error Page

Suppose the application displays:

```sql
SELECT * FROM orders WHERE quantity = 2.5
```

**Likely Major – potentially Critical.**

**Why not automatically Critical?**

- It exposes internal implementation details.
- It may help an attacker understand the database structure.
- But displaying a SQL fragment alone does not prove that the database is compromised or that an attack is possible.

**When could it become Critical?** Suppose the error message exposes:

- Database credentials.
- Sensitive customer information.
- Internal infrastructure details that enable exploitation.
- SQL statements that can be manipulated to access or modify unauthorised data.

Now the business and security impact could be Critical.

> **Teaching point:** A security-related defect is not automatically Critical. Assess what information is exposed and what an attacker could actually do with it.

### 3.5 Quick Severity Check

When a defect is reported, ask:

| Question | If yes |
| --- | --- |
| Could this cause serious financial loss, security compromise, regulatory violation, or failure of a critical business operation? | **Critical** candidate |
| Does it significantly impair an important business function, but the business can still operate with a workaround? | **Major** candidate |
| Does it cause limited inconvenience without significantly affecting business operations? | **Minor** candidate |

> Severity is not determined by how irritating a defect is, how difficult it is to fix, or how much code it affects. It is determined by the consequences of the defect.

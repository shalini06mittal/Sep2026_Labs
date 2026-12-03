# Defect Life Cycle in JIRA

## Table of Contents

- [1. Overview](#1-overview)
- [2. The Five Stages](#2-the-five-stages)
  - [2.1 New](#21-new)
  - [2.2 Triaged](#22-triaged)
  - [2.3 In Progress](#23-in-progress)
  - [2.4 Ready for Retest](#24-ready-for-retest)
  - [2.5 Close](#25-close)
- [3. Exercise: Rewrite the Report](#3-exercise-rewrite-the-report)
  - [3.1 Part 1: What Is Missing from This Report?](#31-part-1-what-is-missing-from-this-report)
  - [3.2 Part 2: Additional Information from the Tester](#32-part-2-additional-information-from-the-tester)
  - [3.3 Part 3: Rewrite Using a Defect Report Template](#33-part-3-rewrite-using-a-defect-report-template)
  - [3.4 Part 4: What Makes This Report Actionable?](#34-part-4-what-makes-this-report-actionable)
  - [3.5 Part 5: Conducting the 10-Minute Pair Exercise](#35-part-5-conducting-the-10-minute-pair-exercise)
  - [3.6 Part 6: Evaluating the Answers](#36-part-6-evaluating-the-answers)
- [4. Key Lesson](#4-key-lesson)

---

## 1. Overview

The **Defect Life Cycle** describes the journey of a defect from the moment a tester discovers it until it is fixed, verified and closed.

The stages are explained below using a practical example from an online banking application.

> **Scenario:** A customer tries to transfer $500 from Account A to Account B. The application displays a success message, but the money is not credited to Account B.
>
> The tester identifies this as a defect and logs it in JIRA.

---

## 2. The Five Stages

```text
New  →  Triaged  →  In Progress  →  Ready for Retest  →  Close
```

### 2.1 New

**Defect reported.** The tester discovers a problem and creates a defect in JIRA.

The defect record typically contains:

- Defect summary/title
- Description of the problem
- Steps to reproduce
- Expected result
- Actual result
- Screenshots or other evidence
- Environment and test data

**Example:** "Successful transfer debits Account A but does not credit Account B."

### 2.2 Triaged

**Defect evaluated.** The defect is reviewed by the QA lead, developer, business analyst or defect triage team.

They decide:

- Is this actually a defect?
- Is it reproducible?
- How severe is it?
- How urgently must it be fixed?
- Who should fix it?
- Should it be fixed in this release?

**Example:** The team confirms that this is a genuine financial transaction defect and assigns it High priority.

### 2.3 In Progress

**Fix being developed.** The developer investigates the issue, identifies the root cause and implements a fix.

**Example:** The developer discovers that the application updates the debit account but fails to complete the corresponding credit operation due to a transaction-handling problem.

### 2.4 Ready for Retest

**Fix available for QA.** The developer has completed the fix and deployed it to the appropriate testing environment. The defect is assigned back to the tester.

The tester:

- Repeats the original steps.
- Checks whether the expected result now occurs.
- Verifies that the fix has not introduced other problems.
- Records the test result.

**Example:** The tester repeats the $500 transfer and verifies that Account A is debited and Account B is credited correctly.

### 2.5 Close

**Defect resolved.** The tester confirms that the defect has been fixed and the expected behaviour is now working. The defect is marked as Closed in JIRA.

**Example:** The $500 transfer works correctly, both account balances are updated, and the tester closes the defect.

---

## 3. Exercise: Rewrite the Report

| | |
|---|---|
| **Report received** | "Portfolio wrong after selling, please fix ASAP" |
| **Task 1** | List the questions you need answered |
| **Task 2** | Rewrite it as an actionable defect report using the template |
| **Format** | 10 minutes, in pairs |

This exercise teaches testers that **a defect report should describe an observable problem clearly enough for a developer to reproduce, investigate and fix it.**

The exercise is solved step by step below, using a banking/investment application scenario.

**Original report (poor quality):**

> *"Portfolio wrong after selling, please fix ASAP"*

### 3.1 Part 1: What Is Missing from This Report?

Imagine you are a developer receiving this defect. Could you fix it with the information provided?

**No.** You do not even know what "wrong" means. These are the questions that need answers.

#### A. Questions to understand the problem

| No. | Question to ask | Why do we need this information? |
| --- | --- | --- |
| 1 | Which portfolio or investment account is affected? | To identify the affected account and test data. |
| 2 | Which stock or asset was sold? | To identify the specific transaction. |
| 3 | How many shares were sold? | To understand the quantity involved. |
| 4 | What was the selling price? | To calculate the expected proceeds. |
| 5 | What exactly is wrong with the portfolio after selling? | "Wrong" is vague. We need the actual problem. |
| 6 | What was the portfolio value before selling? | To establish the initial state. |
| 7 | What should the portfolio value be after selling? | To establish the expected result. |
| 8 | What value is actually displayed? | To identify the discrepancy. |
| 9 | Does the issue happen every time or intermittently? | To understand reproducibility. |
| 10 | When did this happen? | To correlate the issue with logs and transactions. |

#### B. Questions about reproducing the defect

| No. | Question | Why? |
| --- | --- | --- |
| 11 | What steps did you follow before and after selling? | Developers need steps to reproduce the issue. |
| 12 | Which application environment was used? | Development, QA, UAT or Production may behave differently. |
| 13 | Which browser/device was used? | Helps investigate environment-specific problems. |
| 14 | Does refreshing the portfolio page change the displayed value? | Helps identify whether the issue is related to stale data or incorrect calculations. |
| 15 | Does the transaction history show the correct sale? | Helps narrow down whether the problem is in transaction processing or portfolio display. |

#### C. Questions about impact and urgency

| No. | Question | Why? |
| --- | --- | --- |
| 16 | Is the incorrect value affecting one customer or multiple customers? | Helps understand the scope. |
| 17 | Is the actual transaction incorrect, or only the displayed portfolio value? | Financial data integrity and display issues have different implications. |
| 18 | Is the customer unable to perform further transactions? | Helps assess business impact. |
| 19 | Is there any financial loss or risk of incorrect investment decisions? | Helps determine severity and priority. |

> **Teaching point:** We are not immediately asking the developer to fix something. We are first trying to understand the problem.

### 3.2 Part 2: Additional Information from the Tester

For the exercise, give students the following additional information. This makes it possible to construct a complete defect report.

- **Application:** Investment Portfolio Management System
- **Environment:** UAT
- **User:** Test customer with portfolio ID PF1001
- **Stock:** ABC Technologies
- **Shares held before sale:** 100
- **Shares sold:** 40
- **Selling price:** $50 per share
- **Portfolio value before sale:** $10,000
- **Expected remaining shares:** 60
- **Expected cash proceeds:** $2,000
- **Actual remaining shares displayed:** 100
- **Actual portfolio value:** $10,000
- **Transaction history:** Shows the sale of 40 shares successfully
- **Issue:** Still occurs after refreshing the page
- **Reproducibility:** Occurs every time with the same test scenario

We now have enough information to write an actionable defect report.

### 3.3 Part 3: Rewrite Using a Defect Report Template

**Suggested template:**

| Field | What should be captured? |
| --- | --- |
| Defect ID | Unique identifier generated by JIRA |
| Summary | Short description of the problem |
| Module | Application area affected |
| Environment | Where the defect occurred |
| Preconditions | Conditions required before testing |
| Steps to reproduce | Exact actions performed |
| Expected result | What should happen |
| Actual result | What actually happened |
| Severity | How seriously the defect affects the system |
| Priority | How urgently it needs to be fixed |
| Evidence | Screenshots, logs, transaction references |

#### Completed actionable defect report

*Illustrative – High severity*

**Summary**

Portfolio holdings and portfolio value are not updated after selling shares.

**Module**

Investment Portfolio – Sell Shares

**Environment**

UAT – Web application

**Preconditions**

- Customer is logged into the investment application.
- Customer has portfolio PF1001.
- Portfolio contains 100 shares of ABC Technologies.
- Initial portfolio value is $10,000.

**Steps to Reproduce**

1. Log in using the test customer account.
2. Navigate to Investment Portfolio.
3. Select portfolio PF1001.
4. Select ABC Technologies.
5. Initiate a sale of 40 shares at $50 per share.
6. Confirm the sale.
7. Navigate back to the portfolio summary.
8. Refresh the page.
9. Observe the remaining share quantity and portfolio value.

**Expected Result**

- Remaining shares should be updated from 100 to 60.
- Sale proceeds of $2,000 should be reflected in the appropriate cash balance.
- Portfolio holdings and valuation should reflect the completed sale, based on the application's valuation rules.

**Actual Result**

- Portfolio still displays 100 shares of ABC Technologies.
- Portfolio value remains unchanged at $10,000.
- Transaction history correctly displays the sale of 40 shares.
- Issue persists even after refreshing the page.

**Severity and Priority**

- Severity: High (provisional – requires impact assessment).
- Priority: High (provisional – requires triage).

**Evidence to Attach**

- Screenshot before the sale.
- Screenshot of the successful sale confirmation.
- Screenshot of transaction history.
- Screenshot of the incorrect portfolio after refreshing.
- Relevant transaction reference and timestamp.

> **Important:** The $10,000 portfolio value is assumed to be unchanged in the supplied scenario. In a real investment application, the expected portfolio valuation must account for market price movements, fees and the cash component. We should not assume the portfolio's total value simply decreases by $2,000.

### 3.4 Part 4: What Makes This Report Actionable?

| Original report | Improved report |
| --- | --- |
| Portfolio wrong | Holdings and valuation not updated |
| After selling | After selling 40 shares of ABC Technologies |
| No expected result | Expected remaining quantity is 60 shares |
| No actual result | Application still displays 100 shares |
| No reproduction steps | Nine clear steps to reproduce |
| No evidence | Screenshots and transaction reference requested |
| Fix ASAP | Severity and priority assessed separately |

The developer can now investigate the issue. For example, the transaction history shows the sale was successful, but the portfolio holdings remain unchanged. This gives the developer a useful starting point: investigate whether the portfolio summary is being updated correctly after a successful sale.

We should not jump to the conclusion that the frontend is at fault. The issue could be in the backend calculation, data update, caching or API response.

### 3.5 Part 5: Conducting the 10-Minute Pair Exercise

**10-minute activity (pair work):**

| Time | Activity | Description |
| --- | --- | --- |
| Minutes 0–3 | Ask questions | Students list all the questions they would ask the person who reported the defect. |
| Minutes 3–5 | Identify missing information | Students identify what information is needed to reproduce the defect and determine expected versus actual behaviour. |
| Minutes 5–9 | Rewrite the report | Students prepare a structured defect report using the template. |
| Minutes 9–10 | Discuss | Ask two pairs to share their reports. Discuss what makes one report more useful than another. |

### 3.6 Part 6: Evaluating the Answers

Use this simple evaluation checklist:

| Evaluation criterion | Marks |
| --- | --- |
| Identified relevant clarification questions | 2 |
| Captured preconditions and test data | 2 |
| Wrote clear reproduction steps | 2 |
| Distinguished expected and actual results | 2 |
| Identified severity, priority and evidence | 2 |
| **Total** | **10** |

---

## 4. Key Lesson

A defect report is not merely a complaint about something that isn't working. It is a communication document between the tester, developer, business analyst and other stakeholders.

A good defect report should allow someone who has never seen the problem to understand:

- **What went wrong?**
- **Where did it go wrong?**
- **How can I reproduce it?**
- **What should have happened?**
- **What actually happened?**
- **How seriously does it affect the business?**

**Suggested closing line for the class:**

> "A good tester doesn't just find defects. A good tester provides enough information for the team to understand, reproduce, investigate and resolve them."

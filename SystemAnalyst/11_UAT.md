# User Acceptance Testing (UAT)

## Table of Contents

- [1. System Testing vs UAT](#1-system-testing-vs-uat)
  - [1.1 System Testing](#11-system-testing)
  - [1.2 User Acceptance Testing (UAT)](#12-user-acceptance-testing-uat)
  - [1.3 Comparison](#13-comparison)
  - [1.4 How Defects Escape System Testing](#14-how-defects-escape-system-testing)
- [2. Types of Acceptance Testing](#2-types-of-acceptance-testing)
- [3. Planning a UAT Cycle](#3-planning-a-uat-cycle)
  - [3.1 Agree Scope](#31-agree-scope)
  - [3.2 Write Scenarios](#32-write-scenarios)
  - [3.3 Prepare Environment and Data](#33-prepare-environment-and-data)
  - [3.4 Brief Users](#34-brief-users)
  - [3.5 Execute](#35-execute)
  - [3.6 Decide (Acceptance / Sign-off)](#36-decide-acceptance--sign-off)
- [4. UAT Readiness Checklist](#4-uat-readiness-checklist)
  - [4.1 Stable Environment with a Frozen Build](#41-stable-environment-with-a-frozen-build)
  - [4.2 Test Accounts and Masked Data Ready Before Users Arrive](#42-test-accounts-and-masked-data-ready-before-users-arrive)
  - [4.3 A Room or Call with Screen Sharing](#43-a-room-or-call-with-screen-sharing)
  - [4.4 Defect Route Agreed](#44-defect-route-agreed)
  - [4.5 Daily Status Note to the Sponsor](#45-daily-status-note-to-the-sponsor)
- [5. Common UAT Failures](#5-common-uat-failures)
  - [5.1 Starting Before System Testing Is Complete](#51-starting-before-system-testing-is-complete)
  - [5.2 Users Given Technical Scripts They Cannot Follow](#52-users-given-technical-scripts-they-cannot-follow)
  - [5.3 No Time Booked for Defect Fixes and Retest](#53-no-time-booked-for-defect-fixes-and-retest)
  - [5.4 Scope Creep: New Wishes Logged as Defects](#54-scope-creep-new-wishes-logged-as-defects)
  - [5.5 Sign-off Treated as a Formality](#55-sign-off-treated-as-a-formality)
- [6. Sample UAT Plan](#6-sample-uat-plan)

---

## 1. System Testing vs UAT

### 1.1 System Testing

- **Who performs it?** QA testers / testing team.
- **Objective:** Verify that the complete application works as expected against the documented requirements.

The testers validate the application's functionality, integrations, business rules, error handling and performance.

### 1.2 User Acceptance Testing (UAT)

- **Who performs it?** Business users, client representatives, operations teams or designated end users.
- **Objective:** Confirm that the application supports real business processes and is fit for its intended use.

Here, users are not simply checking individual fields or buttons. They are validating whether they can perform their actual business activities.

**Example: Online share trading.** A dealer or business user performs a realistic workflow:

1. Log in to the trading application.
2. Select a customer's investment account.
3. Check the available cash balance.
4. Place an order to buy 100 shares.
5. Verify that the order is accepted.
6. Check whether the order appears in the order book.
7. Verify the resulting transaction and account information.

The business user asks:

- Does this workflow support how we actually trade?
- Is the information displayed meaningful?
- Are the business rules correctly implemented?
- Can I perform my daily responsibilities using this application?

The focus is on **business suitability and acceptance**.

### 1.3 Comparison

| Criteria | System Testing | UAT |
| --- | --- | --- |
| Performed by | QA / Testing team | Business users / Clients |
| Main objective | Verify application against requirements | Validate business needs |
| Focus | Functional correctness, integrations, performance, etc. | Real business workflows |
| Test scenarios | Derived from requirements and specifications | Derived from business processes and real-world usage |
| Environment | System testing environment | UAT environment, usually configured to resemble production |
| Defect identification | Functional and technical defects | Business process and usability issues, as well as missed functional defects |
| Outcome | System is ready for business acceptance testing | Business accepts or rejects the solution |

### 1.4 How Defects Escape System Testing

This connects directly to the concept of **defect leakage**.

Imagine the requirement says:

> "A suspended investment account must not be allowed to place a new order."

**During System Testing:** The QA tester tests the order submission through the normal web application.

- Active account → Order accepted.
- Suspended account → Order rejected.

Both tests pass.

**During UAT:** A business dealer uses a different channel, the **Desk Channel**, to place an order. The dealer selects a suspended account and submits an order. Surprisingly, the order is accepted. **Defect discovered in UAT.**

**Why did this happen?** The QA team tested the normal web application but missed the Desk Channel workflow. The defect existed during System Testing but was not detected there. It was discovered during UAT.

This is an example of **defect leakage**.

---

## 2. Types of Acceptance Testing

| # | Type | Performed by | Description | Example |
| --- | --- | --- | --- | --- |
| 1 | **User Acceptance Testing (UAT)** | Business users | Validates whether the application supports actual business processes. | A bank employee verifies that customers can transfer money, view balances and download statements as required. |
| 2 | **Alpha Testing** | Internal staff | Performed within the organisation before the product is released to external users. | Internal employees test a new banking application in a controlled environment and identify usability and functional issues. |
| 3 | **Beta Testing** | Selected external users | A near-final version is released to selected real users to gather feedback in real-world conditions. | A bank invites 500 selected customers to use its new mobile banking application before the public launch. |
| 4 | **Regulatory / Compliance Acceptance Testing** | Regulatory stakeholders | Validates whether the system complies with applicable laws, regulations and industry requirements. | Checking whether banking transactions meet applicable regulatory reporting and audit requirements. |
| 5 | **Operational Acceptance Testing (OAT)** | IT / Operations team | Checks whether the application is ready to be operated and maintained in production. | Checking backups, recovery procedures, monitoring, access controls, deployment and incident-handling processes. |
| 6 | **Contractual Acceptance Testing** | Client and vendor | Verifies whether the delivered software satisfies the acceptance conditions agreed upon in the contract. | A bank hires a vendor to develop a trading platform. The contract requires processing 10,000 orders per hour. The client verifies that this condition is met. |

---

## 3. Planning a UAT Cycle

**Planning a UAT cycle** means organising the User Acceptance Testing process so that business users can systematically validate the application before it is released into production.

```text
Agree Scope → Write Scenarios → Prepare Environment & Data → Brief Users → Execute → Decide
```

Each step is explained below using a banking / investment application example.

### 3.1 Agree Scope

**What should be tested, and what is outside the scope of UAT?**

Before starting UAT, the System Analyst, business stakeholders and project team agree on which business functionalities need validation.

For example, for an online trading application, the UAT scope may include:

- Customer login and account access.
- Checking cash balances.
- Buying and selling shares.
- Viewing order history.
- Cancelling orders.

Out of scope might be:

- Testing the internal database structure.
- Testing individual API responses.
- Developer unit tests.

> **System Analyst's responsibility:** Ensure that all important business processes are covered and stakeholders agree on the scope.

### 3.2 Write Scenarios

**What real-world activities should business users perform?**

Create business-oriented scenarios rather than focusing only on individual fields and buttons.

| Scenario ID | Business scenario | Expected outcome |
| --- | --- | --- |
| UAT-01 | Customer buys shares with sufficient funds | Order accepted |
| UAT-02 | Customer attempts to buy shares with insufficient funds | Order rejected |
| UAT-03 | Customer attempts to trade using a suspended account | Order rejected |
| UAT-04 | Customer sells shares already owned | Order accepted |
| UAT-05 | Customer views previous transactions | Correct transaction history displayed |

The scenarios should represent actual business workflows.

> **System Analyst's responsibility:** Translate business requirements into clear, testable scenarios and expected outcomes.

### 3.3 Prepare Environment and Data

**Where will users test, and what information will they use?**

UAT should happen in a dedicated UAT environment, ideally configured similarly to production. The team must prepare realistic test data.

| Test account | Account status | Available cash | Purpose |
| --- | --- | ---: | --- |
| ACC101 | Active | $10,000 | Successful purchase |
| ACC102 | Active | $100 | Insufficient funds |
| ACC103 | Suspended | $20,000 | Verify trading restriction |
| ACC104 | Active | $5,000 | Sell existing shares |

The team should also ensure:

- Test users have the correct access permissions.
- Test data is available and appropriate.
- External integrations required for testing are working.
- No actual customer transactions are accidentally triggered.

> **System Analyst's responsibility:** Coordinate with QA, developers and business teams to ensure the environment and data are ready.

### 3.4 Brief Users

**Do business users know what they need to do and how to report problems?**

Business users may be experts in banking operations, but they may not know how to execute a structured UAT cycle. Before testing, conduct a briefing covering:

- What functionalities are being tested?
- What are the expected outcomes?
- Which test accounts should be used?
- How should results be recorded?
- How should defects be reported?
- Whom should they contact if they need help?

For example, explain that if an order is rejected unexpectedly, users should capture the account ID, order details, steps performed and actual error message.

> **System Analyst's responsibility:** Ensure users understand the scenarios, expectations and defect-reporting process.

### 3.5 Execute

**Users perform the scenarios and record the results.**

For each scenario, they record:

| Scenario | Expected result | Actual result | Status |
| --- | --- | --- | --- |
| Buy shares with sufficient funds | Order accepted | Order accepted | Pass |
| Buy shares with insufficient funds | Order rejected | Order rejected | Pass |
| Trade using suspended account | Order rejected | Order accepted | **Fail** |
| View transaction history | Correct history displayed | Correct history displayed | Pass |

The third scenario has failed. The suspended account was able to place an order, violating a business rule. A defect should be logged with sufficient evidence.

> **System Analyst's responsibility:** Support business users, clarify requirements, analyse failures and coordinate defect resolution.

### 3.6 Decide (Acceptance / Sign-off)

**Is the application ready to be accepted by the business?**

After UAT execution, the team reviews the results and outstanding defects. Imagine the following results:

| Metric | Result |
| --- | ---: |
| Total scenarios | 20 |
| Passed | 17 |
| Failed | 3 |
| Critical defects | 1 |
| Major defects | 2 |

The business stakeholders must decide whether the application is acceptable. Possible decisions:

- **Accepted:** Business approves the application for release.
- **Accepted with conditions:** Business approves subject to agreed limitations or outstanding issues.
- **Rejected:** Significant issues remain and the application is not ready for release.

For example, if a suspended account can place an order, the business may reject the release until the issue is resolved and retested. The final decision should be documented, usually through UAT sign-off.

> **System Analyst's responsibility:** Consolidate UAT results, communicate outstanding risks, facilitate the acceptance decision and document sign-off.

---

## 4. UAT Readiness Checklist

### 4.1 Stable Environment with a Frozen Build

**What does it mean?** The application environment used for UAT should be stable, and the software version being tested should not keep changing.

Say the development team has delivered version 2.5 of an online trading application, and business users start testing it on Monday. On Tuesday, a developer deploys a new version containing changes to the order-processing functionality. Now a business user reports that an order was accepted incorrectly. The team may not know whether:

- The defect existed in version 2.5.
- The new deployment introduced the defect.
- The behaviour changed because of another modification.

This makes defect investigation difficult.

**What is a frozen build?** The team agrees that a particular version of the application will be used for UAT, and no unapproved code changes will be introduced during the testing cycle. For example:

- UAT starts with build 2.5.
- All users test the same build.
- Developers do not introduce unrelated changes.
- If a critical defect needs fixing, the fix follows an agreed deployment and retesting process.

**Why is this important?** Everyone should test the same version so that results are consistent and defects can be reproduced.

### 4.2 Test Accounts and Masked Data Ready Before Users Arrive

**What does it mean?** Business users should not waste their UAT time waiting for login credentials, account creation or test data. The required accounts and data should be prepared in advance.

| Test account | Status | Available balance | Purpose |
| --- | --- | ---: | --- |
| ACC101 | Active | $10,000 | Successful purchase |
| ACC102 | Active | $100 | Insufficient funds |
| ACC103 | Suspended | $20,000 | Verify trading restrictions |
| ACC104 | Active | $5,000 | Test order history |

The team should prepare:

- Usernames and passwords.
- Appropriate user roles and permissions.
- Test customer accounts.
- Test transaction history.
- Different account statuses.
- Data required for positive and negative scenarios.

**What is masked data?** Sometimes the organisation wants to use realistic customer data for testing, but actual customer information must not be exposed. Data masking replaces sensitive information with fictional or anonymised values.

| Actual customer data | Masked test data |
| --- | --- |
| Rahul Sharma | Customer 001 |
| Account: 1234567890 | Account: 9876543210 |
| rahul@gmail.com | customer001@example.com |

The data should preserve the characteristics needed for testing without exposing real customer identities.

**Why is this important?** It protects customer privacy and ensures business users can start testing immediately.

### 4.3 A Room or Call with Screen Sharing

**What does it mean?** UAT requires coordination between business users, testers, System Analysts and developers. They may be sitting in different locations, so a dedicated meeting room or online call should be available.

For example, a business user is testing a share purchase and receives an unexpected error. Instead of sending multiple emails explaining the issue:

1. The user shares their screen.
2. The System Analyst observes the steps.
3. The tester tries to reproduce the issue.
4. The developer investigates the error.
5. The team agrees on the next action.

**Why is this important?** Screen sharing helps everyone see the same problem. It reduces misunderstandings, speeds up defect investigation and makes collaboration easier.

### 4.4 Defect Route Agreed

**Who logs, who triages, how fast?** This is one of the most important points.

**What does it mean?** Before UAT starts, everyone should know exactly what happens when a business user discovers a problem. For example, a business user discovers that a suspended account can place an order. What happens next?

**UAT defect reporting process:**

1. **Business user identifies the issue.** Records the steps performed, account details, expected result, actual result and supporting screenshots.
2. **Defect is logged.** The designated person (business user, tester or UAT coordinator) creates a defect in JIRA.
3. **Defect triage.** The System Analyst, QA lead, developer and relevant business representative review the issue. They decide whether it is a genuine defect, duplicate, change request or expected behaviour.
4. **Severity and priority assigned.** For example, suspended account trading may be classified as Critical.
5. **Developer investigates and fixes.** The development team resolves the defect.
6. **Retesting.** QA or the business user verifies that the issue is resolved.

**What does "how fast" mean?** The team should agree on response expectations.

| Defect severity | Example | Illustrative response expectation |
| --- | --- | --- |
| Critical | Suspended account can trade | Immediate escalation |
| Major | Incorrect cash balance | Same business day |
| Minor | Misaligned screen element | Within 1–2 business days |

> These are sample expectations, not universal industry standards. Each project should agree on its own timelines.

**Why is this important?** Without an agreed defect process, business users may report issues through emails, phone calls or informal conversations, and some problems may never be tracked or resolved.

### 4.5 Daily Status Note to the Sponsor

**Who is a sponsor?** A project sponsor is a senior stakeholder who provides business direction, support and oversight for the project. For example, the Head of Trading or Head of Technology might sponsor the banking application implementation.

The sponsor usually does not need to attend every UAT session or read every defect report. They need a concise daily summary of progress and risks.

**Example: UAT Daily Status – Day 3**

**Overall status: At risk**

| Scenarios passed | Scenarios failed | Critical defects | Major defects |
| :---: | :---: | :---: | :---: |
| 18 | 4 | 1 | 2 |

**Key observations**

- Most purchase and sale scenarios are passing.
- Suspended account trading restriction is not working.
- Two major defects are awaiting fixes.

**Risks:** Critical business-rule defect may delay UAT sign-off.

**Action required:** Development team to investigate the suspended-account issue immediately.

**Why is this important?** The sponsor can:

- Understand whether UAT is progressing.
- Identify major business risks.
- Arrange additional resources if needed.
- Escalate unresolved issues.
- Make informed release decisions.

---

## 5. Common UAT Failures

UAT is where business users verify whether the application actually supports their day-to-day business needs. However, UAT can fail, not necessarily because the application is bad, but because the UAT process is poorly planned or executed.

### 5.1 Starting Before System Testing Is Complete

**What happens?** UAT begins while the QA team is still finding major defects during System Testing. The application may have:

- Basic functionality that is not working.
- Incomplete integrations.
- Unstable screens or workflows.
- Known critical defects.

**Why is this a problem?**

- Business users waste time testing unstable functionality.
- They may report defects that QA already knows about.
- UAT feedback becomes unreliable.
- Business users lose confidence in the application.

**What should happen instead?** Complete System Testing first, resolve critical defects, and ensure the application is sufficiently stable before inviting business users for UAT.

### 5.2 Users Given Technical Scripts They Cannot Follow

**What happens?** Testers prepare scripts using technical language, database terminology, API details, or internal implementation steps instead of describing business activities.

| | Instruction |
| --- | --- |
| **Poor UAT instruction** | "Execute POST /api/v1/orders with accountId 123, instrumentId 456 and validate HTTP response code 201." |
| **Better UAT instruction** | "Log in as an investment dealer, select the customer's investment account, choose a stock, enter the quantity, and place a buy order. Verify that the order confirmation displays the correct stock, quantity and order status." |

**Why is this a problem?** Business users understand their business processes, not necessarily APIs, database queries or HTTP status codes. If they cannot understand the instructions, they may:

- Execute the test incorrectly.
- Miss important business validations.
- Depend on technical team members to complete every test.

**What should happen instead?** Write UAT scenarios in business language. Let business users perform the activities they would normally perform in their jobs.

### 5.3 No Time Booked for Defect Fixes and Retest

**What happens?** The project plan allocates time for executing UAT but does not reserve sufficient time for developers to fix defects and testers or business users to retest them.

**Example:** Suppose UAT is planned for five days.

- **Days 1–3:** Business users execute test scenarios.
- **Day 3:** They discover that selling shares does not correctly update the available balance.
- **Days 4–5:** Developers investigate and fix the issue.
- There is no time left to retest the fix.

The team has a fix, but nobody has confirmed that it works.

**Why is this a problem?** A defect marked as fixed is not necessarily a verified defect. The fix could:

- Fail to resolve the original problem.
- Introduce another issue.
- Work in one scenario but fail in another.

**What should happen instead?** Plan time for the complete defect cycle: fixing, retesting and verification.

### 5.4 Scope Creep: New Wishes Logged as Defects

**What happens?** During UAT, users request additional features or changes and report them as defects, even though the application is behaving according to the agreed requirements.

**Example:** The agreed requirement says:

> "When a customer places an order, the system should display an order confirmation."

During UAT, a business user says:

> "I would also like the confirmation screen to display the stock's 52-week high and low prices."

Is this a defect? **No.** The application is meeting the agreed requirement. The user is requesting additional functionality. This should be recorded as a **Change Request**, not a defect.

| Situation | Classification |
| --- | --- |
| Order confirmation does not appear, although required | Defect |
| Confirmation displays the wrong order quantity | Defect |
| User wants additional stock information on the confirmation screen | Change Request |
| User wants a new export-to-Excel feature not in the requirements | Change Request |

**Why is this a problem?**

- UAT scope keeps expanding.
- Developers get distracted by new requests.
- Delivery timelines and costs increase.
- Genuine defects may receive less attention.

**What should happen instead?** The team should distinguish between:

- **A defect:** The application does not meet an agreed requirement.
- **A change request:** The user wants something beyond the agreed requirement.

New requests can be evaluated and prioritised for a future release.

### 5.5 Sign-off Treated as a Formality

**What happens?** Business stakeholders sign the UAT approval document simply because the project deadline is approaching or someone asks them to approve it. They may not have:

- Executed all critical business scenarios.
- Reviewed outstanding defects.
- Assessed business risks.
- Confirmed that acceptance criteria are met.

---

## 6. Sample UAT Plan

**Online Investment Trading Application**

Project: InvestPro | Release: 1.0 | UAT period: 4–15 January 2027

| UAT Plan Section | Example: What it contains |
| --- | --- |
| **1. Scope** | In scope: Login, view portfolio, view available balance, place buy orders, place sell orders, view order history. Out of scope: Mutual fund investments, international trading, tax reporting. Each requirement is mapped to one or more UAT scenarios. |
| **2. Approach** | Business users will execute scenario-based tests using realistic business workflows. QA and the System Analyst will facilitate the sessions. Two UAT cycles are planned: Cycle 1 for initial testing and Cycle 2 for retesting fixes and validating outstanding scenarios. |
| **3. Participants** | Priya Sharma – Investment Dealer; John Smith – Relationship Manager; Sarah Lee – Operations Representative; David Brown – Business Product Owner; QA Lead and System Analyst – facilitators. Each participant has defined responsibilities and confirmed availability. |
| **4. Environment and Data** | UAT URL: `https://uat.investpro.example.com`; Build: Release 1.0, Build 105; test accounts with different roles; masked customer data; sample portfolios with different balances and stock holdings. Database and test data reset procedure will be documented. |
| **5. Entry Criteria** | System Testing completed; all Critical defects resolved; no known blocker preventing UAT; UAT environment deployed and stable; test accounts and data prepared; UAT scenarios reviewed and approved; business users briefed. |
| **6. Exit Criteria** | All critical business scenarios executed; all mandatory acceptance criteria met; no open Critical defects; outstanding Major and Minor defects reviewed and accepted or assigned an agreed resolution plan; UAT results documented; business approval obtained. |
| **7. Defect Handling** | Users log defects in JIRA with steps to reproduce, expected result, actual result, screenshots and severity. QA and the System Analyst facilitate triage with developers and business representatives. Fixes are deployed in agreed windows, followed by retesting and regression testing. |
| **8. Schedule and Sign-off** | 4–8 January: UAT Cycle 1; 11–13 January: fixes and retesting; 14 January: final validation; 15 January: sign-off. Business Product Owner and Head of Investment Operations are the designated approvers. Daily progress reports go to the project sponsor. |

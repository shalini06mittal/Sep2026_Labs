# What the Business Analyst Owns in Quality: A Banking Walkthrough

## Introduction

Testers test and developers build, but a lot of what decides whether a project succeeds happens **before a single test is run**, and again **after testing ends**. That space belongs largely to the **Business Analyst (BA)**.

A BA is the bridge between what the business *needs* and what the team *builds and tests*. In quality terms, the analyst owns five things:

| # | What the Analyst Owns | In one line |
|---|---|---|
| 1 | **Testable requirements and acceptance criteria** | Writing requirements clear enough that "done" can be proven |
| 2 | **Traceability from BR to test case** | Showing that every business need is covered by a test |
| 3 | **Test data needs and business test scenarios** | Defining *what situations* and *what data* must be tested |
| 4 | **UAT planning and facilitation** | Organizing the business users' final check |
| 5 | **The quality status story for stakeholders** | Explaining, in plain language, whether we are ready |

> **A note on "owns":** the analyst *owns* these outcomes, but does not do everything alone. Testers write detailed test cases, developers fix defects, and business users run UAT. The analyst makes sure each of these things is *clear, complete, and connected*.

---

## The Running Scenario: A Mobile Banking Transfer Feature

Throughout this guide, we follow one simple project at a fictional bank, **Maple Trust Bank**.

> **Business Request (BR-01):**
> *"Our customers want to move money between their own checking and savings accounts instantly from the mobile app, without calling or visiting a branch."*

The sponsor also says: *"But we must protect customers and the bank, so there should be a daily limit, and customers should always know what happened."*

Priya, the Business Analyst, now has to turn that sentence into something the team can build, test, and sign off. Let's follow her through each of the five responsibilities.

---

## Part 1: Testable Requirements and Acceptance Criteria

### What does "testable" mean?

A requirement is **testable** if two different people could read it, run a check, and **agree on whether it passed or failed**. If the requirement can be argued either way, it is not testable.

### Weak vs. Strong Requirements

| Weak (not testable) | Why it fails | Strong (testable) |
|---|---|---|
| "The transfer should be fast." | "Fast" means different things to different people | "A transfer between the customer's own accounts shall complete and update both balances within **5 seconds**." |
| "Customers should be notified." | Notified how? When? About what? | "After a successful transfer, the customer shall receive a **push notification** within **30 seconds** showing the amount, accounts, and new balances." |
| "There should be a reasonable limit." | "Reasonable" is an opinion | "A customer shall not transfer more than **$5,000 per day** in total between their own accounts." |
| "The app should handle errors properly." | "Properly" is not measurable | "If the checking balance is below the transfer amount, the app shall display: *'Insufficient funds. Your available balance is $X.'* and no money shall move." |

### The Qualities of a Testable Requirement

- **Specific:** one clear meaning
- **Measurable:** includes numbers, limits, or exact messages where relevant
- **Unambiguous:** avoids words like "quick," "easy," "user-friendly," "reasonable," "etc."
- **Complete:** covers the normal case *and* the failure cases
- **Consistent:** doesn't contradict another requirement
- **Traceable:** has an ID so it can be linked to tests (see Part 2)

### Acceptance Criteria: Defining "Done"

Acceptance criteria are the specific conditions a requirement must meet to be accepted. A popular format is **Given / When / Then**:

- **Given** a starting situation
- **When** the customer does something
- **Then** an expected result happens

**Priya's acceptance criteria for the transfer feature:**

**AC-1 (Successful transfer)**
- **Given** a customer has $2,000 in checking and $500 in savings
- **When** they transfer $300 from checking to savings
- **Then** checking shows $1,700, savings shows $800, and a confirmation screen displays a reference number

**AC-2 (Insufficient funds)**
- **Given** a customer has $100 in checking
- **When** they try to transfer $300 to savings
- **Then** the transfer is rejected, a message shows the available balance, and neither balance changes

**AC-3 (Daily limit)**
- **Given** a customer has already transferred $4,800 today
- **When** they try to transfer another $500
- **Then** the transfer is rejected and the message explains the $5,000 daily limit and the remaining $200 allowance

**AC-4 (Notification)**
- **Given** a transfer has completed successfully
- **When** the system finishes processing
- **Then** a push notification is sent within 30 seconds with the amount and new balances

### Why this matters

Without clear acceptance criteria, developers build what *they think* was meant, testers test what *they think* was meant, and the business discovers the gap at the worst time: **in production**.

> **Connection to V&V:** reviewing requirements for clarity and testability is a **verification** activity. It catches defects before any code exists, which is when they are cheapest to fix.

---

## Part 2: Traceability from BR to Test Case

### What is traceability?

**Traceability** is the ability to follow a thread from a **business need** all the way down to the **tests that prove it works**, and back again.

```
Business Requirement (BR)
        |
        v
Functional Requirement (FR)
        |
        v
Acceptance Criteria (AC)
        |
        v
Test Case (TC)
        |
        v
Test Result / Defect
```

The tool that records this is the **Requirements Traceability Matrix (RTM)**.

### Priya's Traceability Matrix

| BR | Requirement | Acceptance Criteria | Test Cases | Status |
|---|---|---|---|---|
| BR-01 | Customer can transfer between own accounts | AC-1 | TC-01, TC-02 | Passed |
| BR-01 | Reject if insufficient funds | AC-2 | TC-03, TC-04 | Passed |
| BR-01 | Enforce $5,000 daily limit | AC-3 | TC-05, TC-06, TC-07 | **1 Failed** |
| BR-01 | Send confirmation notification | AC-4 | TC-08 | Passed |
| BR-02 | Transfer history visible for 90 days | AC-5 | *(none yet)* | **Gap** |

### What the matrix reveals

1. **Coverage gaps:** BR-02 has *no test case*. Without the matrix, nobody would notice until after launch.
2. **Impact analysis:** if the daily limit changes from $5,000 to $2,500, Priya can instantly see that AC-3 and TC-05 to TC-07 must be updated.
3. **Proof of completeness:** auditors and regulators in banking often ask, "Show me that this rule was tested." The RTM is the answer.
4. **Unnecessary work:** a test case linked to *no* requirement may be testing something nobody asked for.

### Two directions of traceability

| Direction | Question it answers |
|---|---|
| **Forward** (BR to Test) | "Is every business need covered by at least one test?" |
| **Backward** (Test to BR) | "Why does this test exist? What need does it protect?" |

---

## Part 3: Test Data Needs and Business Test Scenarios

### Business Test Scenarios

A **business test scenario** describes a real-world situation *in the language of the business*, not in technical steps. Testers later turn scenarios into detailed test cases.

**Priya's business scenarios for the transfer feature:**

| ID | Business Scenario | Type |
|---|---|---|
| S-01 | A customer moves money from checking to savings with enough balance | Happy path |
| S-02 | A customer moves money from savings to checking | Happy path |
| S-03 | A customer tries to move more than their available balance | Negative |
| S-04 | A customer reaches the daily limit through several smaller transfers | Boundary |
| S-05 | A customer transfers *exactly* the daily limit ($5,000) | Boundary |
| S-06 | A customer transfers $0.01, the smallest allowed amount | Boundary |
| S-07 | A customer tries to transfer from an account that has been frozen | Negative |
| S-08 | A customer loses internet connection during the transfer | Exception |
| S-09 | A customer taps "Transfer" twice quickly | Exception |
| S-10 | A customer with only one account tries to use the transfer feature | Edge case |

> Notice that scenarios cover more than the happy path. In banking, the **unusual cases** (frozen accounts, double taps, lost connections) are often where the real risk is.

### Test Data Needs

A scenario can't be tested without the right **data in place**. Priya must define what data is needed, *before* testing begins.

| Data Needed | Purpose | Linked Scenarios |
|---|---|---|
| Customer A: checking $2,000, savings $500 | Normal transfer | S-01, S-02 |
| Customer B: checking $100, savings $0 | Insufficient funds | S-03 |
| Customer C: has transferred $4,800 today | Daily limit | S-04 |
| Customer D: checking $10,000 and no prior transfers today | Exact-limit test | S-05 |
| Customer E: frozen checking account | Blocked account | S-07 |
| Customer F: only a savings account | Single-account case | S-10 |
| Customers with a registered mobile device and notifications turned on *and* off | Notification checks | AC-4 |

### Important data rules in banking

- **Never use real customer data.** Names, account numbers, and balances are sensitive. Use **synthetic** (made-up) or **masked** (scrambled) data.
- **Data must be repeatable.** If a test moves $300 and the data isn't reset, the next run will start with different balances.
- **Data must cover the edges.** Zero, minimum, maximum, and "one cent over the limit" all matter.
- **Data may be time-sensitive.** "Already transferred $4,800 *today*" must be set up fresh each day.

---

## Part 4: UAT Planning and Facilitation

### What is UAT?

**User Acceptance Testing (UAT)** is the final check in which **real business users** confirm the solution works for their actual needs, before it goes live.

> **Connection to V&V:** UAT is a classic **validation** activity. It answers, "Did we build the *right* thing?"

### How UAT differs from system testing

| | System Testing | UAT |
|---|---|---|
| **Done by** | Testers / QA team | Business users and stakeholders |
| **Compared against** | Technical and functional specs | Business needs and real workflows |
| **Question** | Does it work as specified? | Does it work for us? |
| **Environment** | Test environment | Production-like environment |

### The Analyst's Role: Plan, Prepare, Facilitate

#### 1. Plan

- **Scope:** which scenarios will UAT cover? (Priya picks S-01, S-03, S-04, S-05, S-07, S-08.)
- **Participants:** who should test? Branch tellers, a call-center agent, a risk officer, and a few friendly customers.
- **Schedule:** two weeks, with a daily check-in.
- **Entry criteria:** what must be true before UAT starts?
  - System testing complete
  - No open critical or high-severity defects
  - Test data loaded
  - UAT environment stable
- **Exit criteria:** what must be true to finish?
  - All critical scenarios executed
  - No open critical defects; high-severity items resolved or formally accepted
  - Business sponsor signs off

#### 2. Prepare

- Turn business scenarios into **plain-language UAT scripts** the business users can follow.
- Set up user accounts, access, and the test data from Part 3.
- Brief and train the testers: *"Here's how to run a script and how to log a problem."*

#### 3. Facilitate

- Hold a **kickoff** to explain the goals and rules.
- Be **available daily** to answer questions, since business users aren't testers.
- Run **defect triage** meetings: is this really a defect, a misunderstanding, or a new request?
- Track progress: scripts planned vs. executed vs. passed.
- Keep scope under control: UAT is for confirming, not for designing new features.

#### 4. Close

- Collect results and open issues.
- Get formal **sign-off** from the business sponsor.
- Record any **accepted risks** (known issues the business decides to live with).

### Sample UAT script (plain language)

| Step | What the tester does | What they should see | Pass / Fail |
|---|---|---|---|
| 1 | Log in as "UAT Customer A" | Home screen shows checking $2,000 and savings $500 | |
| 2 | Tap "Transfer," choose Checking to Savings, enter $300 | Review screen shows the amounts | |
| 3 | Tap "Confirm" | Confirmation with a reference number appears | |
| 4 | Return to the home screen | Checking $1,700 and savings $800 | |
| 5 | Check notifications | Push notification arrives within 30 seconds | |

---

## Part 5: The Quality Status Story for Stakeholders

### Why a "story"?

Executives and business sponsors don't want raw test logs. They want to know: **"Are we ready? If not, why not? What are the risks? What do you recommend?"**

A **quality status story** takes the numbers and turns them into a clear message that supports a decision.

### Numbers vs. Story

| Numbers only | Numbers plus story |
|---|---|
| "94 of 100 tests passed." | "94% of tests passed. The 6 failures are all in the daily-limit rule, which means a customer **could move more than $5,000 in a day**. This is a financial and compliance risk." |
| "3 open defects." | "3 open defects: 1 high severity (limit not enforced for rapid back-to-back transfers) and 2 low severity (spelling on the confirmation screen)." |
| "UAT 80% done." | "UAT is 80% complete and on schedule. Remaining scripts cover double-tap and lost-connection scenarios, which are the highest-risk ones." |

### What a good status report includes

1. **Overall status:** a simple Red / Amber / Green with one sentence
2. **Progress:** scenarios planned vs. executed vs. passed
3. **Coverage:** requirements covered by tests (from the RTM)
4. **Defects:** open items by severity, with *business impact* described in plain words
5. **Risks and decisions needed:** what could go wrong, and what the stakeholders must decide
6. **Recommendation:** go, no-go, or go with conditions

### Priya's status report for Maple Trust Bank

> **Overall status: AMBER**
>
> **Progress:** 38 of 40 planned test cases executed; 34 passed. UAT starts Monday.
>
> **Coverage:** 4 of 5 requirements have passing tests. **BR-02 (90-day transfer history) has no test cases yet** and will be covered by Thursday.
>
> **Key issue:** When a customer taps "Transfer" twice in quick succession near the $5,000 limit, the system can allow **a total slightly above the limit**. A fix is in progress.
>
> **Business impact:** Limits exist to reduce fraud and meet policy. If this reached production, customers could exceed the allowed daily total.
>
> **Risk:** The release date of the 15th is at risk if the fix slips past Friday.
>
> **Recommendation:** **Do not release** until the limit defect is fixed and retested. A one-week delay is preferable to a limit control that doesn't work. The remaining low-severity items can ship and be fixed in the next release.

### The principles behind a good status story

- **Be honest:** don't hide bad news or round up.
- **Translate to business impact:** say what the defect means for customers, money, and compliance.
- **Be concise:** one page beats ten.
- **Give a recommendation:** don't just report; help the decision.
- **Stay consistent:** use the same measures each time so people can see trends.

---

## Part 6: Putting It All Together

### How the five responsibilities connect

```
 Business need (BR-01)
        |
        v
 1. Testable requirements + acceptance criteria   "What does done look like?"
        |
        v
 2. Traceability (BR to test case)                "Is everything covered?"
        |
        v
 3. Test scenarios + test data                    "What situations and data do we need?"
        |
        v
 4. UAT planning and facilitation                 "Do real users accept it?"
        |
        v
 5. Quality status story                          "Are we ready, and what are the risks?"
```

### Who does what?

| Activity | Business Analyst | Tester | Developer | Business Users |
|---|---|---|---|---|
| Testable requirements and acceptance criteria | **Owns** | Reviews | Reviews | Confirms |
| Traceability matrix | **Owns** | Contributes | | |
| Business scenarios and data needs | **Owns** | Contributes (builds data, writes detailed cases) | Supports | Advises |
| Detailed test cases and system testing | Reviews | **Owns** | Supports | |
| UAT planning and facilitation | **Owns** | Supports | Fixes defects | **Executes** |
| Quality status story | **Owns** (business view) | Provides results | Provides fix status | Receives |

### Link to Verification and Validation

| Analyst Activity | Verification or Validation? |
|---|---|
| Reviewing requirements for clarity and testability | Verification |
| Checking traceability for coverage gaps | Verification |
| Confirming test cases match acceptance criteria | Verification |
| UAT with real business users | Validation |
| Quality status story and go/no-go recommendation | Supports both |

---

## Key Takeaways

1. **Testable requirements come first.** If a requirement can't be tested, it can't be proven done.
2. **Traceability connects the dots.** It shows coverage gaps, supports change impact analysis, and gives auditors the proof they need.
3. **Scenarios and data are the raw material of testing.** Plan them early, cover unusual cases, and never use real customer data.
4. **UAT belongs to the business.** The analyst plans and facilitates; business users execute and accept.
5. **Numbers need a story.** A good status report explains business impact and recommends a decision.

> **Memory trick: the analyst's five questions**
> 1. *Can we prove it's done?* (Testable requirements)
> 2. *Is everything covered?* (Traceability)
> 3. *What situations and data do we need?* (Scenarios and test data)
> 4. *Do the users accept it?* (UAT)
> 5. *Are we ready, and why?* (Status story)

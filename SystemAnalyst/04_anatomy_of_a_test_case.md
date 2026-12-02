# The Anatomy of a Test Case

## Part 1: What Is a Test Case?

A **test case** is a documented set of conditions, inputs, and steps, along with the **expected result**, used to check whether one specific behavior of a system works correctly.

Think of it like a recipe card for testing. Anyone should be able to pick it up, follow it, and reach the same pass or fail conclusion.

> **Why write them down?**
> - Different people can run the same test and get consistent results
> - Tests can be repeated (for regression) after every change
> - They show what was covered, which supports traceability to requirements
> - They are evidence for auditors, sponsors, and future teammates

### Test Scenario vs. Test Case

| | **Test Scenario** | **Test Case** |
|---|---|---|
| **Level** | What to test (high level) | How to test it (detailed) |
| **Example** | "Customer transfers more than their available balance" | A specific set of steps, data, and expected results for that situation |
| **Written by** | Often the business analyst or test lead | Usually the tester |
| **Count** | One scenario can lead to many test cases | Each is specific and repeatable |

---

## Part 2: The Parts of a Test Case

### The Anatomy at a Glance

```
+----------------------------------------------------------+
|  TEST CASE                                               |
|----------------------------------------------------------|
|  1. ID                  TC-TRF-003                       |
|  2. Title               Reject transfer > balance        |
|  3. Objective           What is this proving?            |
|  4. Requirement link    BR-01 / AC-2                     |
|  5. Priority / Type     High / Negative                  |
|  6. Preconditions       What must be true BEFORE         |
|  7. Test data           Exact values to use              |
|  8. Steps               Numbered actions                 |
|  9. Expected results    What SHOULD happen               |
| 10. Postconditions      State AFTER the test             |
| 11. Actual result       What DID happen (filled in)      |
| 12. Status              Pass / Fail / Blocked            |
+----------------------------------------------------------+
```

### Each Part Explained

| # | Part | What It Is | Tips |
|---|---|---|---|
| 1 | **Test Case ID** | A unique identifier | Use a consistent pattern, such as `TC-<area>-<number>` |
| 2 | **Title** | A short, clear name | Say what is tested and the expected behavior |
| 3 | **Objective / Description** | Why this test exists | One or two sentences |
| 4 | **Requirement Link** | The requirement or acceptance criterion it covers | Enables traceability (BR to test case) |
| 5 | **Priority and Type** | How important it is, and what kind (positive, negative, boundary) | Helps decide what to run first when time is short |
| 6 | **Preconditions** | What must already be true before step 1 | Accounts exist, user is logged in, environment is ready |
| 7 | **Test Data** | The exact inputs | Specific values, not "some amount" |
| 8 | **Steps** | Numbered actions the tester performs | One action per step, written in order |
| 9 | **Expected Result** | What the system should do | Specific and observable; ideally per step or at the end |
| 10 | **Postconditions** | The state of the system after the test | Needed for cleanup, or for tests that depend on it |
| 11 | **Actual Result** | What really happened | Filled in during execution |
| 12 | **Status** | Pass, Fail, Blocked, or Not Run | Pass only if actual matches expected |

Optional extras: environment/build version, tester name, execution date, linked defect ID, attachments or screenshots, and notes.

---

## Part 3: A Complete Example

**Scenario:** Maple Trust Bank lets customers transfer money between their own accounts. If the amount is more than the available balance, the transfer must be rejected.

| Field | Content |
|---|---|
| **Test Case ID** | TC-TRF-003 |
| **Title** | Transfer is rejected when the amount exceeds the available balance |
| **Objective** | Verify that the system blocks a transfer larger than the available checking balance and leaves both balances unchanged |
| **Requirement Link** | BR-01, AC-2 |
| **Priority / Type** | High / Negative |
| **Preconditions** | 1. Test customer "UAT-Cust-B" exists. 2. Checking balance is $100.00; savings balance is $0.00. 3. Customer is logged in to the mobile app. 4. Transfer feature is enabled. |
| **Test Data** | From: Checking. To: Savings. Amount: $300.00 |

**Steps and expected results**

| Step | Action | Expected Result |
|---|---|---|
| 1 | Tap **Transfer** on the home screen | Transfer screen opens |
| 2 | Select **From: Checking** and **To: Savings** | Both accounts show as selected |
| 3 | Enter amount **$300.00** | Amount field shows $300.00 |
| 4 | Tap **Continue**, then **Confirm** | Transfer is **rejected**. Message reads: "Insufficient funds. Your available balance is $100.00." No confirmation reference number is shown. |
| 5 | Return to the home screen | Checking shows **$100.00**; savings shows **$0.00** |

| Field | Content |
|---|---|
| **Postconditions** | No transfer record created; balances unchanged |
| **Actual Result** | *(filled in during execution)* |
| **Status** | *(Pass / Fail / Blocked / Not Run)* |

---

## Part 4: What Makes a Test Case Good?

| Quality | What it means | Bad example | Good example |
|---|---|---|---|
| **Clear** | Anyone can follow it | "Do the transfer thing" | "Tap Transfer, select Checking to Savings" |
| **Specific** | Exact data and values | "Enter a big amount" | "Enter $300.00" |
| **Atomic** | Tests one behavior | A single test that checks login, transfer, history, and logout | One test for the insufficient-funds rule |
| **Repeatable** | Same result every run (given the same state) | Depends on whatever data happens to exist | Preconditions and data are defined |
| **Independent** | Doesn't depend on another test running first | "Run after TC-12" | Sets up its own preconditions |
| **Traceable** | Linked to a requirement | No reference | "Covers BR-01, AC-2" |
| **Verifiable** | Expected result can be judged pass or fail | "Should work properly" | "Message reads '...'; balances unchanged" |

### The Types of Test Case to Think About

| Type | Idea | Example |
|---|---|---|
| **Positive** | Valid input, expect success | Transfer $300 with $2,000 available |
| **Negative** | Invalid input or conditions, expect a safe failure | Transfer $300 with $100 available |
| **Boundary** | Edges of allowed ranges | Transfer exactly $5,000; transfer $5,000.01 |
| **Exception** | Unexpected events | Network drops mid-transfer |

---

## Part 5: Spot the Flaws

Below is a poorly written test case. Find as many problems as you can, then compare to the answer.

| Field | Content |
|---|---|
| **ID** | 7 |
| **Title** | Test login |
| **Preconditions** | *(blank)* |
| **Steps** | Log in. Check that it works. Then buy some stock and check everything is fine. Log out. |
| **Expected Result** | It should work properly. |

<details>
<summary>Reveal answer</summary>

**Problems (at least 8):**

1. **ID is not meaningful or consistent.** "7" gives no area and may collide with other numbering.
2. **Title is vague.** "Test login" doesn't say which behavior (valid login? invalid password?).
3. **No objective** or requirement link, so it isn't traceable.
4. **Preconditions are blank.** What account exists? Is the app installed? Is the environment up?
5. **No test data.** Which username and password? Which stock and how many shares?
6. **Steps are vague.** "Log in" gives no detail; "some stock" is not specific.
7. **Not atomic.** It mixes login, buying stock, and logout in one test. A failure wouldn't tell you which part broke.
8. **Expected result is unverifiable.** "It should work properly" can't be judged pass or fail.
9. **No postconditions,** so a repeat run might start from a different state (shares already purchased).
10. **No priority or type**, so nobody knows how important it is or whether it is positive or negative.

**A better version** would be split into separate tests (valid login, invalid password, buy order, logout), each with specific data, numbered steps, and exact expected results.
</details>

---

## Part 6: Practice Scenarios

### Instructions

For each scenario, **write the full anatomy of a test case** using the template below. Try on your own first, then compare with the model answer. Your wording will differ and that's fine. What matters is that **every part is present, specific, and verifiable**.

### Blank Template (copy this for each scenario)

| Field | Your Answer |
|---|---|
| Test Case ID | |
| Title | |
| Objective | |
| Requirement Link | |
| Priority / Type | |
| Preconditions | |
| Test Data | |
| Steps (numbered) | |
| Expected Result(s) | |
| Postconditions | |

---

### Scenario 1: Valid Sign-In (Easy)

**App:** BrightTrade, a stock-trading app.

**Requirement (REQ-AUTH-01):** *A registered customer who enters a correct username and password shall be signed in and taken to the Dashboard, which displays a welcome message with their first name.*

**Your task:** Write a **positive** test case for this requirement.

<details>
<summary>Reveal model answer</summary>

| Field | Model Answer |
|---|---|
| **Test Case ID** | TC-AUTH-001 |
| **Title** | Registered customer signs in with valid credentials |
| **Objective** | Verify that valid credentials sign the customer in and show the Dashboard with a personalized welcome |
| **Requirement Link** | REQ-AUTH-01 |
| **Priority / Type** | High / Positive |
| **Preconditions** | 1. Test user "joanna.test" exists and is active. 2. User's first name is "Joanna". 3. Browser is open on the BrightTrade sign-in page. |
| **Test Data** | Username: `joanna.test`. Password: `Test@1234` |

| Step | Action | Expected Result |
|---|---|---|
| 1 | Enter `joanna.test` in the **Username** field | Username is displayed in the field |
| 2 | Enter `Test@1234` in the **Password** field | Password is masked (dots or asterisks) |
| 3 | Click **Sign in** | Dashboard page loads |
| 4 | Look at the top of the Dashboard | Message reads "Welcome, Joanna" |

| Field | Model Answer |
|---|---|
| **Postconditions** | User is signed in with an active session (sign out to clean up) |
</details>

---

### Scenario 2: Zero Quantity (Easy to Medium)

**App:** BrightTrade.

**Requirement (REQ-ORD-04):** *The system shall reject any buy order with a quantity of zero and display the message "Quantity must be at least 1." No order shall be created.*

**Your task:** Write a **negative** test case. Think about what must be true afterward.

<details>
<summary>Reveal model answer</summary>

| Field | Model Answer |
|---|---|
| **Test Case ID** | TC-ORD-004 |
| **Title** | Buy order with quantity 0 is rejected |
| **Objective** | Verify that the system rejects a zero-quantity order, shows the correct message, and creates no order |
| **Requirement Link** | REQ-ORD-04 |
| **Priority / Type** | High / Negative |
| **Preconditions** | 1. User "joanna.test" is signed in. 2. Market is open. 3. The Order History shows 0 orders for today. |
| **Test Data** | Symbol: `AAPL`. Quantity: `0`. Order type: Market |

| Step | Action | Expected Result |
|---|---|---|
| 1 | Open the **Trade** screen | Trade form is displayed |
| 2 | Enter symbol `AAPL` | AAPL is selected and its price appears |
| 3 | Enter quantity `0` | Field shows 0 |
| 4 | Click **Submit** | Order is **not** submitted. Message reads "Quantity must be at least 1." |
| 5 | Open **Order History** | No new order appears; the list still shows 0 orders for today |

| Field | Model Answer |
|---|---|
| **Postconditions** | No order exists in the database or the Order History |
</details>

---

### Scenario 3: Insufficient Funds (Medium)

**App:** Maple Trust Bank mobile app.

**Requirement (BR-01, AC-2):** *If a customer requests a transfer greater than their available checking balance, the transfer shall be rejected, the app shall display "Insufficient funds. Your available balance is $X," and neither account balance shall change.*

**Your task:** Write a test case with **step-level expected results**, and include a verification that **both balances remain unchanged**.

<details>
<summary>Reveal model answer</summary>

*See the complete example in **Part 3** (TC-TRF-003). It includes the preconditions, data (checking $100.00, transfer $300.00), step-level expected results, the exact error message, and the final balance check.*

Pay attention to these strengths:

- **Both** balances are checked at the end, not just the message.
- The expected message includes the actual balance value ($100.00).
- Preconditions state exact starting balances.
</details>

---

### Scenario 4: The Boundary (Medium)

**App:** Maple Trust Bank.

**Requirement (BR-01, AC-3):** *A customer shall not transfer more than $5,000 per day in total. A transfer that would bring the day's total above $5,000 shall be rejected with a message that states the $5,000 limit and the remaining allowance.*

**Your task:** Write **two boundary test cases**: one for transferring *exactly* $5,000 and one for transferring $5,000.01. Show how they differ in preconditions, data, and expected results.

<details>
<summary>Reveal model answer</summary>

**Test Case A: exactly at the limit**

| Field | Model Answer |
|---|---|
| **ID** | TC-TRF-006 |
| **Title** | Transfer of exactly $5,000.00 is accepted |
| **Objective** | Verify the daily limit is inclusive: a transfer equal to the limit succeeds |
| **Requirement Link** | BR-01, AC-3 |
| **Priority / Type** | High / Boundary (positive) |
| **Preconditions** | 1. Customer "UAT-Cust-D" is logged in. 2. Checking balance is $10,000.00. 3. No transfers made today. |
| **Test Data** | From: Checking. To: Savings. Amount: $5,000.00 |

| Step | Action | Expected Result |
|---|---|---|
| 1 | Open **Transfer** and select Checking to Savings | Transfer screen shows both accounts |
| 2 | Enter $5,000.00, then **Continue** and **Confirm** | Transfer succeeds; a reference number is shown |
| 3 | Check balances | Checking is $5,000.00; savings increased by $5,000.00 |

**Postconditions:** Today's transfer total is $5,000.00 (reset or use a new customer before rerunning).

**Test Case B: one cent over**

| Field | Model Answer |
|---|---|
| **ID** | TC-TRF-007 |
| **Title** | Transfer of $5,000.01 is rejected |
| **Objective** | Verify that a transfer one cent above the daily limit is blocked |
| **Requirement Link** | BR-01, AC-3 |
| **Priority / Type** | High / Boundary (negative) |
| **Preconditions** | 1. Customer "UAT-Cust-E" is logged in. 2. Checking balance is $10,000.00. 3. No transfers made today. |
| **Test Data** | From: Checking. To: Savings. Amount: $5,000.01 |

| Step | Action | Expected Result |
|---|---|---|
| 1 | Open **Transfer** and select Checking to Savings | Transfer screen shows both accounts |
| 2 | Enter $5,000.01, then **Continue** and **Confirm** | Transfer is **rejected**. Message states the $5,000 daily limit and a remaining allowance of $5,000.00 |
| 3 | Check balances | Both balances unchanged |

**Postconditions:** No transfer recorded.

**Key difference:** the data is one cent apart, but the expected result flips from *success* to *rejection*. That is the point of boundary testing.
</details>

---

### Scenario 5: Time-Based Rule (Medium to Hard)

**App:** BrightTrade.

**Requirement (REQ-AUTH-09):** *A password reset link shall be valid for 15 minutes. After 15 minutes, using the link shall show "This link has expired" and the password shall not be changed.*

**Your task:** Write a test case for the **expired link**. Think carefully about **preconditions**, because the tester must create a link that is already older than 15 minutes. Include **test data** and **postconditions**.

<details>
<summary>Reveal model answer</summary>

| Field | Model Answer |
|---|---|
| **Test Case ID** | TC-AUTH-009 |
| **Title** | Password reset link older than 15 minutes is rejected |
| **Objective** | Verify an expired reset link cannot be used and the password stays unchanged |
| **Requirement Link** | REQ-AUTH-09 |
| **Priority / Type** | High / Negative (time-based) |
| **Preconditions** | 1. User "joanna.test" exists with password `Test@1234`. 2. A reset email was requested and received. 3. At least **16 minutes** have passed since the email was sent (or the link's expiry was adjusted in the test environment). 4. User is signed out. |
| **Test Data** | Reset link from the email; new password to attempt: `NewPass@5678` |

| Step | Action | Expected Result |
|---|---|---|
| 1 | Open the reset link from the email | Page shows "This link has expired" |
| 2 | Check that no password-entry form is available | No form is shown, or submitting it is blocked |
| 3 | Sign in with the **old** password `Test@1234` | Sign-in succeeds, which confirms the password was not changed |

| Field | Model Answer |
|---|---|
| **Postconditions** | Password is still `Test@1234`. Link remains unusable. Request a new link for further tests. |

**Note:** time-based tests need careful setup. Many teams adjust the expiry time in the test environment so they don't have to wait 15 real minutes.
</details>

---

### Scenario 6: A Full Journey (Hard)

**App:** BrightTrade.

**Requirement (REQ-JRN-01):** *A customer shall be able to sign in, buy 10 shares of AAPL with a market order, and then see 10 AAPL shares listed on the Holdings page. The customer's cash balance shall reduce by the executed price times 10.*

**Your task:** Write an **end-to-end** test case. Note how it differs from earlier cases: more steps, more verification points, and a **cash balance calculation** with specific numbers. Remember that test data must be exact.

<details>
<summary>Reveal model answer</summary>

| Field | Model Answer |
|---|---|
| **Test Case ID** | TC-JRN-001 |
| **Title** | Customer signs in, buys 10 AAPL, and sees them in Holdings with the correct cash balance |
| **Objective** | Verify the complete buy journey across the user interface, order processing, and holdings display |
| **Requirement Link** | REQ-JRN-01 |
| **Priority / Type** | High / Positive (end-to-end) |
| **Preconditions** | 1. User "joanna.test" exists with cash balance **$10,000.00**. 2. Holdings contain **no AAPL**. 3. Market is open. 4. Test market-data feed sets AAPL at a fixed price of **$200.00**. |
| **Test Data** | Symbol: `AAPL`. Quantity: `10`. Order type: Market. Fixed price: $200.00 |

| Step | Action | Expected Result |
|---|---|---|
| 1 | Sign in as `joanna.test` | Dashboard appears; cash shows $10,000.00 |
| 2 | Open **Trade**, enter symbol `AAPL` | AAPL selected; price shows $200.00 |
| 3 | Enter quantity `10`, choose **Market** | Order preview shows estimated cost $2,000.00 |
| 4 | Click **Submit**, then **Confirm** | Confirmation message with an order reference number |
| 5 | Open **Order History** | Order shows AAPL, 10 shares, status **Executed** |
| 6 | Open **Holdings** | AAPL listed with **10 shares** |
| 7 | Check **Cash balance** | Cash shows **$8,000.00** ($10,000.00 minus $2,000.00) |

| Field | Model Answer |
|---|---|
| **Postconditions** | User holds 10 AAPL; cash is $8,000.00. Reset data (remove holding, restore cash) before rerunning. |

**Notice:** the calculation in Step 7 is only possible because the preconditions fixed the starting cash and the price. Without exact data, you can't give an exact expected result.
</details>

---

## Part 7: Self-Check Checklist

After writing any test case, ask yourself:

| Question | ✔ |
|---|---|
| Does it have a unique, consistent **ID**? | |
| Does the **title** say what is tested and the expected behavior? | |
| Is it linked to a **requirement** or acceptance criterion? | |
| Are the **preconditions** complete (accounts, state, environment)? | |
| Is the **test data** exact, with no "some" or "a large amount"? | |
| Are the **steps** numbered, one action each, in order? | |
| Is each **expected result** specific and observable? | |
| Does it test **one behavior** only (atomic)? | |
| Do the **postconditions** make clear how to clean up or repeat? | |
| Could a **new teammate** run it and reach the same verdict? | |

---

## Key Takeaways

1. **A test case is a repeatable recipe**: preconditions, data, steps, expected results.
2. **Specifics beat adjectives.** Replace "large amount" with "$5,000.01" and "works properly" with the exact message.
3. **One test, one behavior.** Atomic tests tell you exactly what broke.
4. **Preconditions make results predictable.** You can only state an exact expected result if you control the starting state.
5. **Traceability matters.** Linking to a requirement shows coverage and supports impact analysis.
6. **Cover more than the happy path**: positive, negative, boundary, and exception cases.

> **Memory trick: "I Tell Our Precise Details, Steps, Expectations"**
> **I**D, **T**itle, **O**bjective, **P**reconditions, **D**ata, **S**teps, **E**xpected result (and **P**ostconditions, **A**ctual, **S**tatus after execution)

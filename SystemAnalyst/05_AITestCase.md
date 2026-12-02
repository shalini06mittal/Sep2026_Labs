# Evaluating AI-Generated Test Cases

A training guide on measuring the quality of AI-generated test cases (Coverage, Precision, Rework), pruning unwanted output, and reviewing a real Copilot-generated test suite.

---

## Table of Contents

- [Evaluating AI-Generated Test Cases](#evaluating-ai-generated-test-cases)
  - [Table of Contents](#table-of-contents)
  - [1. Measuring AI-Generated Test Cases](#1-measuring-ai-generated-test-cases)
    - [1.1 The Scenario](#11-the-scenario)
    - [1.2 Coverage Ratio](#12-coverage-ratio)
    - [1.3 Precision](#13-precision)
    - [1.4 Rework](#14-rework)
    - [1.5 Putting All Three Together](#15-putting-all-three-together)
  - [2. PRUNE Technique](#2-prune-technique)
    - [2.1 Movie Ticket Booking Example](#21-movie-ticket-booking-example)
    - [2.2 In Simple Words for Trainees](#22-in-simple-words-for-trainees)
  - [3. Case Study: Copilot-Generated Test Cases for Returns and Refunds](#3-case-study-copilot-generated-test-cases-for-returns-and-refunds)
    - [3.1 Assumptions](#31-assumptions)
    - [3.2 Common Preconditions](#32-common-preconditions)
    - [3.3 AC1: View eligible orders](#33-ac1-view-eligible-orders)
    - [3.4 AC2: Return eligibility](#34-ac2-return-eligibility)
    - [3.5 AC3: Partial return](#35-ac3-partial-return)
    - [3.6 AC4: Return reason](#36-ac4-return-reason)
    - [3.7 AC5: Refund initiation](#37-ac5-refund-initiation)
    - [3.8 AC6: Confirmation](#38-ac6-confirmation)
    - [3.9 AC7: Duplicate submission](#39-ac7-duplicate-submission)
    - [3.10 AC8: Invalid requests](#310-ac8-invalid-requests)
    - [3.11 Traceability](#311-traceability)
    - [3.12 Priority for a Smoke or Regression Pack](#312-priority-for-a-smoke-or-regression-pack)
    - [3.13 Questions for the BA or Product Owner](#313-questions-for-the-ba-or-product-owner)
  - [4. Review of Copilot-Generated Test Cases](#4-review-of-copilot-generated-test-cases)
    - [4.1 Issues Identified](#41-issues-identified)
    - [4.2 Five Broader Categories](#42-five-broader-categories)
    - [4.3 The Key Teaching Takeaway](#43-the-key-teaching-takeaway)
  - [5. Review Prompts](#5-review-prompts)
    - [5.1 Prompt A: Identify assumptions and invented requirements](#51-prompt-a-identify-assumptions-and-invented-requirements)
    - [5.2 Prompt B: Validate test case anatomy](#52-prompt-b-validate-test-case-anatomy)
    - [5.3 Prompt C: Find contradictions and duplication](#53-prompt-c-find-contradictions-and-duplication)
    - [5.4 Prompt D: Produce the final approved draft](#54-prompt-d-produce-the-final-approved-draft)

---

## 1. Measuring AI-Generated Test Cases

### 1.1 The Scenario

Suppose you are testing a **Movie Ticket Booking** application.

You have 5 Acceptance Criteria (AC):

- User should be able to search for a movie.
- User should be able to select a show.
- User should be able to select seats.
- User should be able to make payment.
- User should receive a booking confirmation.

Now, you ask an AI assistant to generate test cases for these 5 ACs.

Let's understand the three measurements: **Coverage Ratio**, **Precision** and **Rework**.

---

### 1.2 Coverage Ratio

**Question answered:** Did AI cover all requirements?

**Formula:**

```
Coverage = ACs with at least one correct test case / Total ACs
```

Suppose AI generates test cases for:

| Acceptance Criteria | Correct test case generated? |
| --- | --- |
| Search movie | Yes |
| Select show | Yes |
| Select seats | Yes |
| Make payment | No |
| Booking confirmation | Yes |

AI has generated at least one correct test case for 4 out of 5 acceptance criteria.

```
Coverage = 4/5 × 100 = 80%
```

This tells us whether AI has covered all the requirements.

---

### 1.3 Precision

**Question answered:** How many generated test cases are actually correct?

**Formula:**

```
Precision = Correct test cases / Total generated test cases
```

Suppose AI generates 20 test cases. After reviewing them:

- 15 are correct and relevant.
- 5 are incorrect, irrelevant, or based on assumptions.

```
Precision = 15/20 × 100 = 75%
```

This tells us how reliable the AI-generated test cases are.

**Important distinction:**

- **Coverage** asks: *Did AI miss any requirements?*
- **Precision** asks: *How many of AI's suggestions were actually useful?*

> An AI can have 100% coverage but poor precision if it generates lots of incorrect test cases.

---

### 1.4 Rework

**Question answered:** How much human correction was required?

Rework measures how many generated test cases needed editing before the team accepted them.

Suppose AI generated 20 test cases.

| Test case | What happened? |
| --- | --- |
| TC01–TC10 | Accepted without changes |
| TC11–TC15 | Minor corrections required |
| TC16–TC18 | Major corrections required |
| TC19–TC20 | Rejected |

Here, 8 test cases needed editing.

```
Rework = 8 test cases
```

You can also express it as a percentage:

```
Rework Rate = Cases edited / Total generated cases × 100
            = 8/20 × 100
            = 40%
```

This tells us how much human effort is still required to make AI-generated test cases usable.

---

### 1.5 Putting All Three Together

**Example: AI generates 20 test cases for a movie booking application.**

| Measure | Result | Detail |
| --- | --- | --- |
| **Coverage** | 80% | 4 of 5 ACs covered |
| **Precision** | 75% | 15 of 20 correct |
| **Rework** | 40% | 8 of 20 edited |

**What does this tell the team?**

- AI is covering most of the requirements.
- 25% of generated cases are not correct.
- 40% of the cases need human editing.

The team still needs to review the output, but can identify where AI is saving time and where it needs improvement.

---

## 2. PRUNE Technique

### 2.1 Movie Ticket Booking Example

**Acceptance Criterion:** *User should be able to select available seats.*

| AI-generated test case | Action | Reason |
| --- | --- | --- |
| Verify user can select an available seat | Keep | Directly traces to AC |
| Verify user cannot select an already booked seat | Keep / clarify | May be implied, but confirm expected behaviour |
| Verify user can download movie trailers | Prune | Unrelated to the AC |
| Verify user gets a discount on Tuesdays | Raise a question | Is this a business requirement? |

### 2.2 In Simple Words for Trainees

- **Trace to AC** = Can you connect this test case to a requirement?
- **Prune** = Remove it if it doesn't belong.
- **Raise a question** = Don't assume; clarify the requirement first.

---

## 3. Case Study: Copilot-Generated Test Cases for Returns and Refunds

Generate test cases for the following user story:
Title: Return purchased items and initiate a refund

As a registered customer,

I want to return eligible items from my order,

So that I can receive a refund for products that I no longer want or that have a problem.

Acceptance Criteria

AC1 – View eligible orders

The customer should be able to view delivered orders and identify items eligible for return.

AC2 – Return eligibility

An item can be returned within 30 calendar days from its delivery date. Items marked as non-returnable cannot be returned.

AC3 – Partial return

The customer should be able to select one or more eligible items and specify the quantity to return, without returning the entire order.

AC4 – Return reason

The customer must select a return reason before submitting the request.

AC5 – Refund initiation

Once a return request is successfully submitted, the system should initiate a refund to the original payment method.

AC6 – Confirmation

The customer should receive a return confirmation containing the return reference number and the selected items.

AC7 – Duplicate submission

The system should prevent duplicate return requests for the same item and quantity.

AC8 – Invalid requests

The system should not allow returns for undelivered orders, ineligible items, or quantities greater than the eligible quantity.

**Test cases: Return purchased items and initiate a refund**

### 3.1 Assumptions

Marked in the cases; to be confirmed:

- **Day 30:** "Within 30 calendar days" is read as including day 30, so day 31 is rejected.
- **Delivery date:** The 30 days count from the delivery date.
- **Dates:** Written relative to today (D = delivery date) so the cases stay repeatable.
- **Reasons:** The return reasons are assumed to be Defective, Wrong item, No longer needed and Other.

### 3.2 Common Preconditions

**Common preconditions (PC):**

- Registered customer `UAT-Cust-01` is logged in.
- Order **ORD-1001** was delivered. It contains Item A (qty 3, returnable), Item B (qty 1, returnable) and Item C (qty 1, flagged non-returnable).
- The original payment method is a Visa card ending 4242.

---

### 3.3 AC1: View eligible orders

| ID | Title | Type / Priority | Steps | Expected result |
| --- | --- | --- | --- | --- |
| TC-RET-001 | Delivered orders listed with eligibility indicators | Positive / High | 1. Open **My Orders**. 2. Open ORD-1001 (delivered 5 days ago). | The order shows status "Delivered". A/B show "Eligible for return" with the return-by date (D+30). C shows "Not returnable". |
| TC-RET-002 | Undelivered order shows no return option | Negative / High | PC: ORD-1002 status "Shipped". Open ORD-1002. | No "Return items" action is available. The order is not offered in the return flow. |
| TC-RET-003 | Customer sees only their own orders | Negative (security) / High | Log in as UAT-Cust-02, then try opening the ORD-1001 return URL directly. | Access is denied (403/404). No order data is shown. |
| TC-RET-004 | Order whose return window has expired shows as ineligible | Negative / Medium | PC: ORD-1003 delivered 45 days ago. Open the order. | Items show "Return window expired". No return action. |

### 3.4 AC2: Return eligibility

| ID | Title | Type / Priority | Data | Expected result |
| --- | --- | --- | --- | --- |
| TC-RET-005 | Return on day of delivery | Boundary / Medium | Delivered today (day 0) | Item is eligible. Return can be submitted. |
| TC-RET-006 | Return on day 29 | Boundary / High | D = today − 29 | Eligible. Submission succeeds. |
| TC-RET-007 | Return on day 30 (assumption) | Boundary / High | D = today − 30 | Eligible. Submission succeeds. |
| TC-RET-008 | Return on day 31 | Boundary / High | D = today − 31 | The item is not eligible. The message reads "Return window has expired." No return is created. |
| TC-RET-009 | Non-returnable item cannot be selected | Negative / High | Item C | The checkbox is disabled, or a "Non-returnable item" message shows. Item C cannot be submitted. |
| TC-RET-010 | Window is counted from delivery date, not order date | Boundary / Medium | Order placed 40 days ago, delivered 10 days ago | Eligible. |
| TC-RET-011 | Eligibility around midnight and time zones | Boundary / Low | Delivery at 23:59 on day 0, checked at 00:01 on day 30 | Behavior is consistent with the defined rule (day 30 eligible). Confirm the time zone with the BA. |

### 3.5 AC3: Partial return

| ID | Title | Type / Priority | Steps / Data | Expected result |
| --- | --- | --- | --- | --- |
| TC-RET-012 | Return one item from a multi-item order | Positive / High | Select only Item B (qty 1). Reason: Defective. Submit. | Return is created for B only. A and C are unaffected and remain returnable (A). |
| TC-RET-013 | Return partial quantity of one item | Positive / High | Item A, quantity 2 of 3. Submit. | Return is created for 2 × A. Remaining eligible qty for A shows 1. |
| TC-RET-014 | Return multiple items with different quantities | Positive / High | A × 1 and B × 1. | One return with both lines. The confirmation lists both. |
| TC-RET-015 | Return the full order (all eligible items) | Positive / Medium | A × 3 and B × 1. | Return is created. A and B have 0 eligible remaining. C is untouched. |
| TC-RET-016 | Second partial return for the remaining quantity | Positive / High | After TC-RET-013, return A × 1. | Accepted. A has 0 eligible quantity remaining. |
| TC-RET-017 | No item selected | Negative / High | Click Submit with nothing selected. | Submission is blocked. Message: "Select at least one item." |
| TC-RET-018 | Quantity 0 | Boundary / High | A, qty 0. | Rejected, or the item counts as not selected. Message shown. |
| TC-RET-019 | Negative, decimal or non-numeric quantity | Negative / Medium | A, qty −1, 1.5 and "abc" (three runs). | Each is rejected with a validation message. |

### 3.6 AC4: Return reason

| ID | Title | Type / Priority | Steps | Expected result |
| --- | --- | --- | --- | --- |
| TC-RET-020 | Submit with no reason selected | Negative / High | Select B. Leave reason blank. Submit. | Blocked. Message: "Select a return reason." No return or refund is created. |
| TC-RET-021 | Submit with each available reason | Positive / Medium | One run per reason (Defective, Wrong item, No longer needed, Other). | Each is accepted. The reason is stored on the return record. |
| TC-RET-022 | "Other" requires or accepts comment text (confirm rule) | Positive / Low | Choose Other and add a comment of 500 characters. | Accepted. The comment is saved. Check the max length and whether the comment is mandatory. |
| TC-RET-023 | Reason is the same for all items, or per item (confirm rule) | Positive / Medium | A with Defective and B with No longer needed. | Behaves per the design decision. The reason is stored against the correct item. |

### 3.7 AC5: Refund initiation

| ID | Title | Type / Priority | Steps / Data | Expected result |
| --- | --- | --- | --- | --- |
| TC-RET-024 | Refund goes to the original payment method | Positive / High | Return B (price $40.00, paid by Visa 4242). | A refund record is created for $40.00 to Visa 4242. Status "Initiated". |
| TC-RET-025 | Refund amount is proportional for a partial quantity | Positive / High | A × 2 at $25.00 each. | Refund = $50.00. |
| TC-RET-026 | Refund accounts for discounts, coupons and tax | Positive / High | Order with a 10% coupon and 8% tax. Return one item. | Refund equals the amount actually paid for that item (confirm the rule on shipping fees). |
| TC-RET-027 | Order paid with gift card or split payment | Positive / Medium | Pay half by card and half by gift card. | Refund is split back to each original method (confirm the rule). |
| TC-RET-028 | Refund is not initiated for a rejected request | Negative / High | Submit with an invalid reason or quantity. | No refund record exists. |
| TC-RET-029 | Payment gateway failure during refund | Exception / High | Simulate a gateway timeout or error. | The customer sees a clear message. Handling is consistent: either the return is marked "Refund pending/retry" or nothing is created. There is no silent loss and no double refund on retry. |
| TC-RET-030 | Original payment method expired or closed | Exception / Medium | Card on the order is expired. | Refund is still initiated through the gateway, or routed to the defined fallback. No refund is lost. |

### 3.8 AC6: Confirmation

| ID | Title | Type / Priority | Steps | Expected result |
| --- | --- | --- | --- | --- |
| TC-RET-031 | On-screen confirmation | Positive / High | Submit a valid return of A × 2. | The page shows a unique return reference (e.g. RET-xxxxx) and "A × 2". |
| TC-RET-032 | Confirmation email | Positive / High | Check the customer's email. | The email contains the same reference number and the same items and quantities as the screen. |
| TC-RET-033 | Reference numbers are unique | Positive / Medium | Submit two valid returns. | The two reference numbers differ. |
| TC-RET-034 | Confirmation lists all items in a multi-item return | Positive / Medium | See TC-RET-014. | Both lines appear with correct quantities. |
| TC-RET-035 | Return is visible in return history | Positive / Medium | Open **My Returns** afterwards. | The return appears with the same reference, items and refund status. |
| TC-RET-036 | No confirmation for a failed submission | Negative / High | Submit an invalid request. | No reference number is generated. No email is sent. |

### 3.9 AC7: Duplicate submission

| ID | Title | Type / Priority | Steps | Expected result |
| --- | --- | --- | --- | --- |
| TC-RET-037 | Double-click on Submit | Negative / High | Double-click **Submit** rapidly. | Only one return and one refund are created. |
| TC-RET-038 | Resubmit the same item and quantity | Negative / High | Submit B × 1. Start a new return for B × 1. | Second request is rejected with "A return already exists for this item." Only one refund exists. |
| TC-RET-039 | Browser refresh or back button after submit | Negative / High | After confirmation, press Refresh or Back and resubmit. | No second return. The confirmation is shown again or the user is redirected. |
| TC-RET-040 | Concurrent submissions from two sessions | Negative / High | Submit B × 1 at the same moment from two sessions. | Exactly one succeeds. The other is rejected. |
| TC-RET-041 | Same item with a different quantity within the remaining eligible quantity | Positive / High | A × 3 eligible. Return A × 1, then A × 1 again. | Both accepted if the total ≤ 3 (see TC-RET-016). Confirm that "duplicate" only means an identical request that exceeds the eligible quantity. |
| TC-RET-042 | Retry after a network timeout | Exception / Medium | Submit, drop the network before the response, then retry. | No duplicate return or refund. |

### 3.10 AC8: Invalid requests

| ID | Title | Type / Priority | Steps / Data | Expected result |
| --- | --- | --- | --- | --- |
| TC-RET-043 | Quantity greater than purchased | Negative / High | A, qty 4 (purchased 3). | Rejected. Message: "Maximum returnable quantity is 3." |
| TC-RET-044 | Quantity greater than remaining eligible quantity | Boundary / High | A: 2 already returned, request qty 2. | Rejected. Message: "Maximum returnable quantity is 1." |
| TC-RET-045 | Quantity equal to the eligible quantity | Boundary / High | A, qty 3 of 3. | Accepted. |
| TC-RET-046 | Return for an undelivered order via the API | Negative (API) / High | POST /returns for ORD-1002 (Shipped). | 4xx error with a clear message. No record is created. |
| TC-RET-047 | Return for a non-returnable item via the API | Negative (API) / High | Item C. | 4xx error. UI controls are not the only protection. |
| TC-RET-048 | Tampered request (price, quantity or order ID changed) | Negative (security) / High | Alter the payload with a proxy tool. | The server validates and rejects. Refund amount is computed server-side. |
| TC-RET-049 | Return for a cancelled order | Negative / Medium | Cancelled order. | Not allowed. |
| TC-RET-050 | Return by an unauthenticated user | Negative (security) / High | Call the return endpoint without a session. | 401, redirect to login. |

### 3.11 Traceability

| AC | Test cases |
| --- | --- |
| AC1 | 001–004 |
| AC2 | 005–011 |
| AC3 | 012–019 |
| AC4 | 020–023 |
| AC5 | 024–030 |
| AC6 | 031–036 |
| AC7 | 037–042 |
| AC8 | 043–050 |

### 3.12 Priority for a Smoke or Regression Pack

TC-RET-001, 006, 007, 008, 009, 012, 013, 020, 024, 031, 038, 043 and 046.

### 3.13 Questions for the BA or Product Owner

- Is day 30 inclusive, and which time zone is used for the cutoff?
- Is the return reason per item or per request? What is the reason list, and is a comment mandatory for "Other"?
- Are shipping fees, taxes and coupons refunded, and how are gift-card or split payments handled?
- What should the customer see if the refund call fails (retry, pending state, or rollback)?
- What exactly counts as a "duplicate": the identical item and quantity, or any request exceeding the remaining quantity?
- Does the return need approval, or is the refund automatic? The story says "initiate", so confirm the refund status values.

---

## 4. Review of Copilot-Generated Test Cases

Below is a consolidated table of the issues identified in Copilot's 50 generated test cases. It can be used directly in training to explain why **good-looking AI-generated test cases still need a tester's review.**

### 4.1 Issues Identified

| # | Issue identified | What Copilot did | Why is this a problem? | Examples from output | What should a tester do? |
| --- | --- | --- | --- | --- | --- |
| 1 | **Unstated requirements / scope creep** | Added scenarios that were not explicitly mentioned in the user story or acceptance criteria. | The test suite may start validating features that were never agreed upon. | TC003 – Customer can see only their own orders; TC032 – Confirmation email; TC035 – My Returns history; TC049 – Cancelled orders; TC050 – Unauthenticated access. | Separate these as additional test ideas and seek confirmation from the BA or product owner before treating them as requirements. |
| 2 | **Invented expected results** | Assumed exact error messages and system responses without those being specified. | Testers cannot confidently validate an expected result that has not been defined or agreed upon. | TC008 – Exact message for returns after 30 days; TC017 – Message when no item is selected; TC020 – Message when reason is missing; TC043 – Message for excessive quantity. | Write expected behaviour based on the AC. Mark exact wording as requiring clarification if it matters. |
| 3 | **Ambiguous expected results** | Provided multiple possible outcomes instead of one definite expected result. | A test case must have a clear pass/fail condition. Otherwise, different testers may interpret the result differently. | TC018 – Quantity 0 is rejected OR treated as not selected; TC023 – Behaviour depends on design decision; TC029 – Refund gateway failure may result in pending/retry or no request. | Ask for clarification and finalize one expected result before execution. |
| 4 | **Combining multiple test conditions** | Tested different input categories within a single test case. | If the test fails, it becomes difficult to identify which condition caused the failure. It also reduces clarity and traceability. | TC019 – Negative, decimal and non-numeric quantities tested together. | Split independent conditions into separate test cases, such as negative quantity, decimal quantity and alphabetic input. |
| 5 | **Incomplete test case anatomy** | Although Copilot generated structured test cases, not every case had complete preconditions, test data, steps and expected results. | A test case may look complete in a table but still not be executable by another tester. | Some cases provide only test data and expected results, without sufficiently detailed execution steps. | Validate every test case against the agreed test case template. Ensure another tester can execute it without guessing. |
| 6 | **Contradictory test expectations** | Generated test cases with potentially conflicting interpretations of the same business rule. | Contradictions can cause testers to accept and reject the same behaviour in different scenarios. | TC038 – Second identical request should be rejected; TC041 – A second request for the same item may be accepted if quantity remains. | Clarify what constitutes a duplicate: an identical retry, a second legitimate return, or a request exceeding the remaining eligible quantity. |
| 7 | **Unverified assumptions about business rules** | Introduced rules that were not defined in the story or ACs. | These assumptions can lead to incorrect test expectations and false defects. | TC011 – Time-zone handling; TC022 – 500-character comment limit; TC026 – Tax, discount and shipping refund calculations; TC027 – Gift-card/split payment; TC030 – Expired card handling. | List assumptions separately and get business confirmation before converting them into definitive test cases. |
| 8 | **Assumed system behaviour** | Assumed additional behaviour based on what a typical e-commerce application might do. | A common industry practice is not necessarily a requirement of this particular application. | TC033 – Reference number must be unique; TC035 – Return history should be available. | Check whether the behaviour is specified or agreed. Do not treat conventional behaviour as confirmed functionality. |
| 9 | **Test layer and scope mismatch** | Included API-level and security-oriented tests in a set that otherwise focuses on user-facing acceptance criteria. | These may be valid tests, but they could belong to a different test level or test scope. | TC046 – API rejects undelivered order; TC047 – API rejects non-returnable item; TC048 – Tampered data; TC050 – Unauthenticated access. | Categorize tests as UI, API, security or integration tests. Confirm that the requested test scope includes them. |
| 10 | **Insufficiently defined test data and conditions** | Used assumptions about payment methods, quantities, refund values and other conditions without always establishing the underlying rules. | A test case may not produce a reliable or repeatable result if its data and setup are unclear. | TC024–TC030 – Refund scenarios; TC041 – Multiple return requests for the same item. | Verify the test data, initial state and business rules needed to execute each scenario. |

### 4.2 Five Broader Categories

The ten issues can be grouped into five broader categories:

| Category | Issues covered | Key question a tester should ask |
| --- | --- | --- |
| **Requirement understanding** | 1, 7, 8 | Did AI invent or assume something that the requirement never stated? |
| **Expected result quality** | 2, 3, 6 | Is the expected result clear, agreed upon and consistent? |
| **Test design quality** | 4 | Are the test conditions independent and adequately covered? |
| **Test case completeness** | 5, 10 | Can another tester execute this test case without guessing? |
| **Test scope and classification** | 9 | Does this test belong to the test level and scope we are supposed to cover? |

### 4.3 The Key Teaching Takeaway

> **Copilot's job is to generate possibilities. The tester's job is to establish correctness.**

A test case is not necessarily good just because:

- It maps to an acceptance criterion.
- It has a test case ID and title.
- It includes preconditions and expected results.
- It looks professionally formatted.
- It increases the total number of test cases.

The tester must still ask:

- Is this test based on an actual requirement?
- Is the expected result unambiguous?
- Is the test case independently executable?
- Is it testing the right thing at the right level?
- Are there any contradictions, assumptions or missing details?

**A useful classroom question:** If Copilot generates 50 test cases and 10 of them contain assumptions, 5 are duplicates, and 5 have ambiguous expected results, would you report 50 test cases as completed?

---

## 5. Review Prompts

Use these prompts in sequence to have Copilot review its own output.

### 5.1 Prompt A: Identify assumptions and invented requirements

```
Act as an independent QA reviewer.

Compare all the generated test cases against the original user story and acceptance criteria.

Identify:
- Test cases that introduce requirements not explicitly stated.
- Expected results that contain invented error messages or system behaviour.
- Test cases based on assumptions.
- Test cases that need clarification from the BA.

For each, provide the test case ID, the issue and your recommendation.

Do not modify the test cases yet.
```

### 5.2 Prompt B: Validate test case anatomy

```
Review all generated test cases against the following test case anatomy:
- Test Case ID
- Test Case Title
- Preconditions
- Test Data
- Test Steps
- Expected Result
- Requirement ID
- Priority

Identify missing or incomplete fields.

Highlight test cases that cannot be executed independently by another tester without seeking additional information.

Provide specific recommendations for improvement.
```

### 5.3 Prompt C: Find contradictions and duplication

```
Analyze all generated test cases.

Identify:
- Duplicate test cases.
- Overlapping test cases.
- Contradictory expected results.
- Test cases that test multiple independent conditions.
- Test cases that should be split or consolidated.

Explain why each requires attention, referring to the test case IDs.

Do not automatically remove any test cases.
```

### 5.4 Prompt D: Produce the final approved draft

```
Based on the review findings:
- Retain valid test cases.
- Improve incomplete test cases.
- Split test cases where independent conditions need validation.
- Identify duplicate cases for removal.
- Keep additional test ideas separately from acceptance-criteria-based test cases.
- Maintain all original test case IDs wherever possible.
- Mark unresolved requirements as "Pending clarification".

Do not invent business rules or expected results.

Produce a revised test case suite and an updated traceability matrix.
```

# Verification vs. Validation: Scenario Practice

## Quick Refresher

| | **Verification** | **Validation** |
|---|---|---|
| **Key question** | *Are we building the product right?* | *Are we building the right product?* |
| **Checks against** | Specifications, design documents, standards | User needs and real-world expectations |
| **Focus** | Process and conformance | Fitness for purpose |
| **Typical activities** | Reviews, walkthroughs, inspections, static analysis | Testing the running software, UAT, beta testing, demos |
| **Done by** | Mostly the development/QA team | QA team together with customers/end users |

---

## Instructions

Read each scenario below. Decide whether it describes **Verification** or **Validation**, and write down a one-line reason. Click the arrow under each scenario to reveal the answer.

---

## Scenarios

### Scenario 1
A team of developers sits together and reads through the Software Requirements Specification (SRS) line by line to check for missing, ambiguous, or conflicting requirements before any design begins.

<details>
<summary>Reveal answer</summary>

**Verification.**
This is a *requirements review* (a static technique). No code is run, and the team is checking the document for correctness and completeness, not asking whether the user will like the product.
</details>

---

### Scenario 2
A hospital receives the first working version of a patient-appointment app. Doctors and receptionists use it for two weeks on real appointments and report whether it actually fits their daily workflow.

<details>
<summary>Reveal answer</summary>

**Validation.**
This is *User Acceptance Testing (UAT)*. Real users run the actual software to confirm it meets their needs.
</details>

---

### Scenario 3
Before writing any code, a senior architect reviews the system design document to confirm that every requirement in the SRS is covered by a design component.

<details>
<summary>Reveal answer</summary>

**Verification.**
The design is checked against the requirements (a traceability check). It is a document review, with no running software and no end users involved.
</details>

---

### Scenario 4
A company releases a beta version of its new fitness-tracking app to 500 volunteer users. After a month, the team collects feedback to learn whether people find the app useful and easy to use.

<details>
<summary>Reveal answer</summary>

**Validation.**
*Beta testing* checks whether the product meets real user needs and expectations in a real environment.
</details>

---

### Scenario 5
A developer runs a static code analysis tool that flags unused variables and violations of the company's coding standards. The code has not been executed.

<details>
<summary>Reveal answer</summary>

**Verification.**
*Static analysis* checks conformance to coding standards without executing the program.
</details>

---

### Scenario 6
Two teammates hold a peer code review. One of them walks through the login module's code to check that it follows the approved design and has no logical errors.

<details>
<summary>Reveal answer</summary>

**Verification.**
A *code review/walkthrough* checks that the implementation matches the design and standards. It is a human-based static activity.
</details>

---

### Scenario 7
A bank's client tests the finished online-banking system in a staging environment. The client discovers that, although the system meets every written requirement, customers would find it far too confusing to transfer money between accounts. The client rejects the product.

<details>
<summary>Reveal answer</summary>

**Validation.**
The software may be built *right* (it meets the spec), but it is not the *right product* for the users' real needs. This is the classic validation failure.
</details>

---

### Scenario 8
The QA team checks the test cases against the requirements document to make sure every requirement has at least one test case written for it.

<details>
<summary>Reveal answer</summary>

**Verification.**
Checking test cases against requirements (a *requirements traceability matrix* check) confirms the work products are consistent with each other. Nothing is executed and no users are involved.
</details>

---

### Scenario 9
The development team shows a working prototype of a food-delivery app to a group of restaurant owners and asks, "Is this what you wanted?" The owners suggest changing the order-management screen.

<details>
<summary>Reveal answer</summary>

**Validation.**
Prototype demos and customer feedback check whether the product matches what stakeholders actually need.
</details>

---

### Scenario 10
After integrating the payment module with the shopping cart, testers run the software with test data to confirm that the total price is calculated exactly as the design specification describes.

<details>
<summary>Reveal answer</summary>

**This one is a trap, and the answer depends on the test's focus.**

- Here, the test checks the software *against the design specification*, so the focus is on **conformance to the spec**. Under the traditional V-Model view, this is **verification** (integration/component testing against the design).
- Many textbooks, however, call *all dynamic testing of running code* **validation**. The key to the classification is **what you are comparing the software against**:
  - Compared against **specification/design** → verification focus
  - Compared against **user needs** → validation focus

**Takeaway:** Always ask, *"What is the reference point for this check?"*
</details>

---

## Score Yourself

| Score | Meaning |
|---|---|
| 9-10 | Excellent! You clearly understand the difference. |
| 6-8 | Good. Revisit the "Key question" row in the refresher table. |
| 0-5 | Re-read the refresher, then try again. |

---

## Where Do Verification and Validation Happen in the SDLC?

Verification is strongest in the **early and middle phases**, where documents and code are reviewed. Validation grows stronger in the **later phases**, where running software meets users. This is easiest to see in the **V-Model**.

```
 Requirements  <---------- validated by ----------->  Acceptance Testing (UAT)
      \                                                      /
       System Design  <------- verified by ------>  System Testing
            \                                            /
             Architecture/High-Level Design  <-->  Integration Testing
                  \                                  /
                   Module/Low-Level Design  <--> Unit Testing
                              \                /
                               \    Coding    /
                                \____________/
```

![Alt text describing the image](01_vmodel.jpg)

### Phase-by-Phase Mapping

| SDLC Phase | Activity | Type |
|---|---|---|
| **1. Requirements Gathering** | Reviewing the SRS for completeness and consistency | **Verification** |
| **1. Requirements Gathering** | Confirming with stakeholders that the requirements reflect their real needs | **Validation** |
| **2. System Design** | Design reviews, checking design against requirements | **Verification** |
| **3. Detailed Design** | Walkthroughs of module designs, traceability checks | **Verification** |
| **4. Coding / Implementation** | Code reviews, inspections, static analysis | **Verification** |
| **5. Unit Testing** | Running modules against the low-level design | **Verification** (spec-based) |
| **6. Integration Testing** | Checking that modules work together as designed | **Verification** (spec-based) |
| **7. System Testing** | Testing the complete system against the requirements | **Verification and Validation** |
| **8. Acceptance Testing (UAT, Alpha/Beta)** | Real users confirm the product meets their needs | **Validation** |
| **9. Deployment and Maintenance** | Monitoring, user feedback, checking that fixes work in real use | **Validation** |

### Key Takeaways

1. **Verification** happens throughout development and is mostly about *documents, design, and code* conforming to the specification.
2. **Validation** happens mainly at the *end of each stage's outputs* and in the late phases, when real software meets real users.
3. **System testing** is the bridge where both overlap.
4. The earlier you verify, the **cheaper** defects are to fix. The earlier you validate requirements with users, the lower the risk of building the wrong product.

> **Memory trick:**
> **V**erification = "**V**" for *"Via the spec"* (are we following the plan correctly?)
> **V**alidation = "**V**" for *"Value to the user"* (does it deliver what the user needs?)

# Quality Assurance (QA) and Quality Control (QC): A Beginner's Guide

## Part 1: Start With the Basics

### What is "Quality"?

Quality means **how well a product or service meets the needs and expectations of the people who use it**. A high-quality product:

- Does what it is supposed to do (**functionality**)
- Works reliably, without failing (**reliability**)
- Is easy and pleasant to use (**usability**)
- Performs well under real conditions (**performance**)
- Is safe and secure (**safety/security**)

Quality does not happen by accident. Organizations work on it in two ways:

1. **Build quality in** by designing good processes, so defects are less likely to occur.
2. **Check quality out** by examining what was built, so defects that did occur are found and fixed.

These two ways are **Quality Assurance** and **Quality Control**.

---

### What is Quality Assurance (QA)?

**QA is a process-oriented, preventive activity.** It focuses on *how* the product is made, with the goal of preventing defects before they happen.

> **Key question:** *"Are we following the right processes so that good quality is likely?"*

**Typical QA activities**

- Defining standards, procedures, and checklists
- Creating the test strategy and test plan
- Training the team (for example, on secure coding)
- Process audits and compliance reviews
- Root cause analysis and process improvement
- Setting up tools such as CI/CD pipelines with required checks

**Characteristics**

- Proactive (acts *before* problems appear)
- Focuses on the **process**
- Involves the **whole team and organization**
- Happens **throughout** the lifecycle

---

### What is Quality Control (QC)?

**QC is a product-oriented, detective activity.** It focuses on *what* was produced, with the goal of finding defects in the actual product (or work product) so they can be fixed.

> **Key question:** *"Does this product we built actually meet the quality requirements?"*

**Typical QC activities**

- Executing test cases (functional, performance, security, and so on)
- Inspecting finished products or components
- Reviewing and inspecting documents or code to find defects
- Logging and tracking defects
- Sampling and measuring output against acceptance limits

**Characteristics**

- Reactive (acts *after* something has been produced)
- Focuses on the **product**
- Usually carried out by a specific testing/inspection team
- Happens **after** something is built

---

### Side-by-Side Comparison

| | **Quality Assurance (QA)** | **Quality Control (QC)** |
|---|---|---|
| **Focus** | Process | Product |
| **Goal** | Prevent defects | Detect defects |
| **Nature** | Proactive | Reactive |
| **Key question** | Are we doing it the right way? | Did we get the right result? |
| **When** | Throughout the lifecycle | After something is built |
| **Who** | Whole team, process owners, QA managers | Testers, inspectors |
| **Examples** | Standards, audits, training, process design | Testing, inspections, defect logging |

---

### A Real-World Analogy: A Pizza Chain

| Activity | QA or QC? | Why |
|---|---|---|
| Head office writes a standard recipe, specifies oven temperature, and trains every cook | **QA** | It shapes the *process* so every pizza turns out well |
| A manager inspects each pizza before it goes into the box and sends back burnt ones | **QC** | It examines the *finished product* to catch defects |
| Quarterly audits check that each store follows the recipe and hygiene rules | **QA** | It verifies the *process* is followed |
| After complaints about soggy crust, head office changes the baking procedure | **QA** | A *process improvement* to prevent a repeat |

---

### Another Way to See It

```
             QUALITY ASSURANCE (process, prevention)
  +------------------------------------------------------+
  |  Standards  |  Training  |  Audits  |  Improvement   |
  |                                                      |
  |        +-----------------------------------+         |
  |        |   QUALITY CONTROL (product,       |         |
  |        |   detection)                      |         |
  |        |   Testing | Inspection | Defects  |         |
  |        +-----------------------------------+         |
  +------------------------------------------------------+
```

**QC is often considered a part of QA.** QA is the umbrella for everything an organization does to achieve quality, and QC is one of the tools it uses.

---

## Part 2: Scenario Practice

### Instructions

Read each scenario and decide whether it is mainly **QA** or **QC**. Write a one-line reason, then click the arrow to check your answer.

---

### Scenario 1
A software company decides that every pull request must be approved by two reviewers and pass an automated style check before it can be merged.

<details>
<summary>Reveal answer</summary>

**QA.**
This sets up a *process rule* to prevent poor-quality code from entering the codebase. It focuses on how work is done, not on one specific product.
</details>

---

### Scenario 2
A tester runs 200 test cases on the latest build of a shopping app and logs 12 defects in the bug tracker.

<details>
<summary>Reveal answer</summary>

**QC.**
Running tests on an actual build to find defects is a *detective, product-focused* activity.
</details>

---

### Scenario 3
An internal quality team audits three project teams to check whether they are actually following the company's sprint and documentation process.

<details>
<summary>Reveal answer</summary>

**QA.**
A *process audit* checks compliance with the defined way of working. It looks at the process, not the product.
</details>

---

### Scenario 4
At a phone factory, an inspector pulls 1 phone out of every 100 and checks the screen, buttons, and battery for defects.

<details>
<summary>Reveal answer</summary>

**QC.**
*Sampling and inspecting* finished products to detect defects is classic quality control.
</details>

---

### Scenario 5
A serious bug reached customers last month. The team meets, finds out that no one ran regression tests before release, and then adds an automated regression stage to the release pipeline.

<details>
<summary>Reveal answer</summary>

**QA.**
Root cause analysis followed by a *process change* to prevent the same problem again is preventive and process-focused.

*(Note: finding the bug in the first place would have been QC. Changing the process so it doesn't recur is QA.)*
</details>

---

### Scenario 6
A company runs a workshop teaching developers how to avoid common security mistakes such as SQL injection.

<details>
<summary>Reveal answer</summary>

**QA.**
Training builds capability so defects are *less likely to be introduced*. It is a preventive activity.
</details>

---

### Scenario 7
A performance tester simulates 5,000 users on a ticket-booking website and checks whether pages load in under two seconds.

<details>
<summary>Reveal answer</summary>

**QC.**
This tests the *actual product* against a quality requirement (response time) to find out whether it passes.
</details>

---

### Scenario 8
The QA lead writes a test strategy that defines which kinds of testing will be done, the entry and exit criteria for each phase, and the tools to be used.

<details>
<summary>Reveal answer</summary>

**QA.**
Planning *how* quality will be achieved and measured is a process-level activity, done before testing begins.
</details>

---

### Scenario 9 (Tricky)
A team holds a formal inspection of the Software Requirements Specification and records 15 defects, such as missing and conflicting requirements.

<details>
<summary>Reveal answer</summary>

**QC.**
This is a trap because there is no running software. Even so, an SRS is a *work product*, and inspecting it to **find defects** is detective, which makes it QC. (It is also a *verification* activity. See Part 4.)

*Setting up the inspection process and guidelines* would be QA. *Carrying out the inspection and finding defects* is QC.
</details>

---

### Scenario 10 (Tricky)
A manager notices the defect-detection rate has dropped over three releases. She reviews the testing process, finds that test cases are not being updated when requirements change, and introduces a rule that test cases must be updated in every sprint.

<details>
<summary>Reveal answer</summary>

**QA.**
She analyzed *process metrics* and changed the process to prevent future problems. She did not test a product or find a specific defect, so it is not QC.
</details>

---

## Part 3: How QA, QC, Verification, and Validation Relate

### The Four Terms in One Sentence Each

| Term | One-line meaning |
|---|---|
| **Quality Assurance (QA)** | Making sure the *process* is good enough that quality is likely (prevention) |
| **Quality Control (QC)** | Checking the *product* to find defects (detection) |
| **Verification** | Checking we are *building the product right*, against specifications and standards |
| **Validation** | Checking we are *building the right product*, against user needs |

### Where They Differ

| | **QA** | **QC** | **Verification** | **Validation** |
|---|---|---|---|---|
| **Main idea** | Prevent defects | Detect defects | Conformance to spec | Fitness for user need |
| **Level** | Organization / process | Product / work product | Activity type | Activity type |
| **Reference point** | Defined processes and standards | Quality requirements | Specifications and design | User needs and expectations |
| **Nature** | Proactive | Reactive | Mostly static (reviews, inspections) | Mostly dynamic (running software, user trials) |
| **Question** | Are we following the right process? | Does the product have defects? | Are we building it right? | Are we building the right thing? |

### Where They Overlap

QA and QC describe **who or what is being checked and why** (process vs. product, prevention vs. detection). Verification and validation describe **what is being compared against what** (specification vs. user need). They are two different ways of slicing the same quality work, so one activity can be described using both pairs of terms.

| Activity | QA or QC? | Verification or Validation? |
|---|---|---|
| Writing coding standards | QA | Neither (it is a *preventive* setup activity) |
| Auditing whether teams follow the process | QA | Verification (checking conformance to the defined process) |
| Reviewing or inspecting the requirements document | QC (finds defects in a work product) | Verification |
| Code review or static analysis | QC | Verification |
| Unit and integration testing against the design | QC | Verification (against the spec) |
| System testing against requirements | QC | Both verification and validation |
| User acceptance testing (UAT) | QC | Validation |
| Beta testing with real customers | QC | Validation |
| Training the team | QA | Neither |
| Root cause analysis and process improvement | QA | Neither |

### Worked Example: Making Donuts

Let's follow one donut shop through its whole day and label every activity with **all four terms**. Imagine a bakery chain, "Sunrise Donuts," launching a new **glazed donut**.

**The specification (the recipe card) says:**

- Dough weight: 2 oz per donut
- Proof the dough for 45 minutes
- Fry in oil at 350°F for 60 seconds per side
- Finished size: about 3.5 inches wide
- Glaze: fully coated, with no bare spots

**The customer need** (from market research): *"A soft, not-too-sweet donut that is vegan-friendly."*

#### Step-by-step classification

| # | Activity at Sunrise Donuts | QA or QC? | Verification or Validation? | Why |
|---|---|---|---|---|
| 1 | Head office writes the recipe card, sets the proofing time and oil temperature, and trains every baker | **QA** | **Neither** | It defines *how* donuts are made so mistakes are less likely. Nothing is being checked against anything yet. |
| 2 | A manager reviews the recipe card with the food-safety team before it goes to the stores, checking it covers every ingredient and step | **QC** | **Verification** | A *document review* finds defects in a work product, comparing it against safety rules. Nothing is cooked. |
| 3 | A regional auditor visits stores and checks the proofing logs and oil-temperature logs to see whether bakers follow the procedure | **QA** | **Verification** | It checks *process conformance* against the defined process. It looks at how work is done, not at one donut. |
| 4 | A baker weighs each dough ball to confirm it is 2 oz, and checks the oil thermometer reads 350°F before frying | **QC** | **Verification** | The work in progress is measured and compared to the *spec*. |
| 5 | Each finished donut is inspected: about 3.5 inches wide, golden brown, cooked through, glaze fully covering | **QC** | **Verification** | The finished product is checked against the *specification* (size, color, glaze coverage). |
| 6 | Customers taste the donut at a pilot store, and the shop records how many say it is "too sweet" | **QC** | **Validation** | The real product is tried by real users, defects/problems are recorded, and the reference is *what customers want*. |
| 7 | The shop checks whether the donut is actually vegan-friendly, since that was the stated customer need | **QC** | **Validation** | The product is compared to the *user need*, not to the recipe card. |
| 8 | After the "too sweet" feedback, head office changes the launch process so every new flavor must pass a customer taste panel *before* it goes chain-wide | **QA** | **Neither** | The *process* is improved to prevent the same problem on future products. |

#### The key lesson in this example

Suppose the baker followed the recipe **perfectly**. The donut is 2 oz, proofed for 45 minutes, fried at 350°F, and 3.5 inches wide with a full glaze.

- **Verification: PASSED.** The donut was built right (it matches the spec).
- **Validation: FAILED.** Customers say it is too sweet, and the recipe uses butter and eggs, so it is not vegan-friendly.

The shop built the donut *right* but did not build the *right* donut. QC caught the problem, and QA's follow-up step (item 8) is what prevents it from happening again.

#### Quick view: the same donut, through each lens

| Lens | What it asks about the donut |
|---|---|
| **QA** | *Do we have a good, well-trained, regularly audited process for making donuts?* |
| **QC** | *Does this particular donut (or batch) have defects?* |
| **Verification** | *Does the donut match the recipe card and size/quality specification?* |
| **Validation** | *Does the donut satisfy what the customer wanted: soft, not too sweet, vegan-friendly?* |

#### Try it yourself: Categorize these donut activities

Label each as **QA or QC**, and **Verification, Validation, or Neither**.

**A.** The bakery creates a checklist that every baker must complete before opening each morning (clean fryer, calibrated thermometer, ingredients labeled).

<details>
<summary>Reveal answer</summary>

**QA / Neither.** A checklist is a preventive process tool. It does not examine any particular donut or compare anything to a spec or user need.
</details>

**B.** A quality inspector cuts open a sample donut from each batch to confirm it is cooked through, as the recipe requires.

<details>
<summary>Reveal answer</summary>

**QC / Verification.** It examines a product sample (QC) and compares it to the cooking requirement in the spec (verification).
</details>

**C.** A shop runs a "Try Our New Donut" event, and 100 visitors fill out a survey on taste, texture, and sweetness.

<details>
<summary>Reveal answer</summary>

**QC / Validation.** Real users evaluate the actual product (QC finds problems), and the reference is *what customers want* (validation).
</details>

**D.** A district manager audits whether stores really are logging oil temperatures every hour, as the procedure requires.

<details>
<summary>Reveal answer</summary>

**QA / Verification.** It checks that the *process* is being followed (QA), with conformance to the defined process as the reference (verification).
</details>

**E.** The company holds a training day on food allergen safety for all new hires.

<details>
<summary>Reveal answer</summary>

**QA / Neither.** Training is preventive and builds capability. It is not checking any product or work product.
</details>

**F.** A shop owner tastes a donut and says, "This matches exactly what the recipe describes, but our regulars wanted something less sweet."

<details>
<summary>Reveal answer</summary>

**QC / Both, in sequence.** The owner is examining the actual product (QC). "Matches exactly what the recipe describes" is **verification passing**. "Regulars wanted something less sweet" is **validation failing**. This is the classic "built it right, but not the right thing" case.
</details>

---

### A Simple Way to Remember

```
                  QA (process, prevention)
        +-----------------------------------------+
        |  Standards, training, audits, planning  |
        |                                         |
        |      QC (product, detection)            |
        |  +-----------------------------------+  |
        |  |  Reviews, inspections, testing    |  |
        |  |                                   |  |
        |  |   Verification  |  Validation     |  |
        |  |   (vs. spec)    |  (vs. user need)|  |
        |  +-----------------------------------+  |
        +-----------------------------------------+
```

- **Verification and validation are both mostly QC activities**, because they examine the product or its work products to find problems.
- **QA surrounds both**: it sets up the standards, plans, and training that make the V&V work effective, and it improves the process using what V&V finds.
- **Pure QA activities** (training, standards, process improvement) are *neither* verification nor validation.

### Key Takeaways

1. **QA prevents, QC detects.** QA works on the process, and QC works on the product.
2. **QC sits inside QA.** Testing is one tool in the larger effort to achieve quality.
3. **Verification and validation are about the reference point.** Verification compares against the specification and validation compares against the user's needs.
4. **They overlap in practice.** Most testing is QC *and* either verification or validation (or both), depending on what you compare the software against.
5. **Authors differ slightly.** Some textbooks classify reviews and audits differently, so always ask: *"Am I looking at the process or the product, and what am I comparing it against?"*

> **Memory trick**
> **QA** = **A**head of time (preventing problems through process)
> **QC** = **C**atching problems (finding them in the product)
> **Verification** = checking against the **spec**
> **Validation** = checking against the **user**

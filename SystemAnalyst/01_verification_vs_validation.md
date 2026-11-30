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

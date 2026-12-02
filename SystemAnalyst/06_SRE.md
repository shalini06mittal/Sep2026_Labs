# Site Reliability Engineering (SRE) for System Analysts

A practical guide to SRE concepts, reliability-focused requirements, performance testing types, reading performance results, bottleneck analysis and chaos engineering, using an online banking application as the running example.

---

## Table of Contents

1. [Introduction to SRE](#1-introduction-to-sre)
   - 1.1 [What is SRE?](#11-what-is-sre)
   - 1.2 [A Banking Example](#12-a-banking-example)
   - 1.3 [Key SRE Responsibilities](#13-key-sre-responsibilities)
2. [SRE and System Analysis](#2-sre-and-system-analysis)
   - 2.1 [Questions a System Analyst Should Also Ask](#21-questions-a-system-analyst-should-also-ask)
   - 2.2 [Traditional vs SRE-Aware System Analysis](#22-traditional-vs-sre-aware-system-analysis)
   - 2.3 [What a System Analyst Should Know About SRE](#23-what-a-system-analyst-should-know-about-sre)
   - 2.4 [System Analyst Deliverables](#24-system-analyst-deliverables)
3. [Performance and Reliability Testing Types](#3-performance-and-reliability-testing-types)
   - 3.1 [Soak Testing](#31-soak-testing)
   - 3.2 [Spike Testing](#32-spike-testing)
   - 3.3 [Load vs Stress vs Soak vs Spike](#33-load-vs-stress-vs-soak-vs-spike)
4. [Reading Performance Test Results](#4-reading-performance-test-results)
   - 4.1 [Understanding Percentiles](#41-understanding-percentiles)
   - 4.2 [Why Averages Mislead](#42-why-averages-mislead)
   - 4.3 [Questions to Ask About Any Performance Result](#43-questions-to-ask-about-any-performance-result)
5. [Bottleneck Analysis](#5-bottleneck-analysis)
   - 5.1 [Database Bottleneck](#51-database-bottleneck)
   - 5.2 [Kafka Bottleneck](#52-kafka-bottleneck)
   - 5.3 [API Bottleneck](#53-api-bottleneck)
   - 5.4 [Why Ask What Failed First](#54-why-ask-what-failed-first)
6. [Chaos Engineering](#6-chaos-engineering)
   - 6.1 [Step 1: Define Steady State](#61-step-1-define-steady-state)
   - 6.2 [Step 2: Form a Hypothesis](#62-step-2-form-a-hypothesis)
   - 6.3 [Step 3: Inject a Failure](#63-step-3-inject-a-failure)
   - 6.4 [Step 4: Observe](#64-step-4-observe)
   - 6.5 [Step 5: Restore and Learn](#65-step-5-restore-and-learn)
   - 6.6 [Relevance to a System Analyst](#66-relevance-to-a-system-analyst)
   - 6.7 [Other Practical Chaos Experiment Scenarios](#67-other-practical-chaos-experiment-scenarios)

---

## 1. Introduction to SRE

### 1.1 What is SRE?

Software development focuses on **building** the system. SRE focuses on ensuring that the system **continues to work reliably after it goes live**.

SRE originated at Google, where the idea was to apply software engineering principles to IT operations and system reliability.

### 1.2 A Banking Example

Imagine you are working on an online banking application. Customers use it to:

- Log in to their accounts.
- Check account balances.
- Transfer money.
- Pay bills.
- Download statements.

Now imagine the application works perfectly during development and testing, but after deployment:

- Customers cannot log in during peak hours.
- Money transfers take 20 seconds instead of 2 seconds.
- The application crashes when 5,000 customers access it simultaneously.
- The database becomes unavailable.
- A new deployment introduces errors.

These are not merely development problems. **They are reliability problems.**

SRE teams work to **prevent, detect, manage, and learn** from these problems.

### 1.3 Key SRE Responsibilities

| Responsibility | What it means | Banking example |
| --- | --- | --- |
| Availability | Ensure the system is accessible | Customers can access online banking 99.9% of the time |
| Performance | Ensure acceptable response times | Account balance loads within 2 seconds |
| Scalability | Handle increasing workloads | Support 50,000 concurrent users |
| Monitoring | Continuously observe system health | Monitor failed logins, API errors and response times |
| Incident management | Handle unexpected failures | Investigate why fund transfers are failing |
| Resilience | Recover gracefully from failures | Switch to a backup service if the primary service fails |
| Capacity planning | Ensure sufficient resources | Increase server capacity before a major payment event |

---

## 2. SRE and System Analysis

### 2.1 Questions a System Analyst Should Also Ask

A System Analyst should also consider:

- What happens if the transfer service becomes unavailable?
- What happens if the transaction takes too long?
- What happens if the customer clicks Transfer twice?
- What happens if the database goes down halfway through the transaction?
- How will the system recover?
- How will the support team know that something has gone wrong?

These questions connect system analysis with SRE.

### 2.2 Traditional vs SRE-Aware System Analysis

Let's take the same online banking application.

| Area | Traditional system analysis | SRE-aware system analysis |
| --- | --- | --- |
| Login | User should be able to log in | Login should work with 99.9% availability |
| Fund transfer | User should be able to transfer funds | 99.95% of valid transfers should complete successfully |
| Performance | Display account details | Account details should load within 2 seconds for 95% of requests |
| Failure handling | Display an error message | Provide meaningful errors, prevent duplicate transactions and support recovery |
| Scalability | Support multiple users | Support 10,000 concurrent users without unacceptable degradation |
| Monitoring | Log application activities | Capture transaction failures, latency and service availability metrics |

> The key difference is that the second approach makes **reliability measurable and testable**.

### 2.3 What a System Analyst Should Know About SRE

You don't need to become an SRE engineer, but you should be comfortable with these areas.

| SRE concept | What a System Analyst should understand |
| --- | --- |
| SLIs, SLOs and SLAs | Define measurable reliability expectations with stakeholders |
| Availability | Understand uptime requirements and acceptable downtime |
| Performance monitoring | Identify important response-time and throughput requirements |
| Incident management | Understand how incidents are reported, prioritized and resolved |
| Root Cause Analysis (RCA) | Analyze why a production incident occurred and identify corrective actions |
| Disaster Recovery (DR) | Understand backup, recovery and business continuity requirements |
| Observability | Identify what needs to be logged, monitored and alerted |
| Capacity planning | Understand expected user loads and future growth |
| Resilience | Define expected system behaviour when dependencies fail |

### 2.4 System Analyst Deliverables

Let's say you are assigned to analyze a new **fund-transfer feature**. Your deliverables might include the following five items.

#### Functional requirements

- The customer should be able to transfer funds.
- The system should validate the beneficiary.
- The system should verify account balance.
- The system should generate a transaction reference number.

#### Non-functional requirements (NFRs)

- 95% of fund-transfer requests should complete within 3 seconds.
- The service should maintain 99.95% monthly availability.
- The system should support 10,000 concurrent users.
- No transaction should be duplicated due to repeated requests.

#### Exception and failure scenarios

- What happens when the payment gateway is unavailable?
- What happens when the database connection is lost?
- What happens when a transaction times out?
- What happens when the customer receives no confirmation?
- What happens when a downstream service is unavailable?

#### Monitoring and alerting requirements

- Failed transactions should be recorded.
- An unusual increase in transaction failures should trigger an alert.
- API response times should be monitored.
- Critical service outages should notify the operations team.

#### Recovery requirements

- Failed or interrupted transactions should be reconciled.
- The system should avoid duplicate debits.
- Recovery procedures should be defined for database failures.

These requirements help developers, testers, architects and SRE teams build and operate a reliable system.

---

## 3. Performance and Reliability Testing Types

### 3.1 Soak Testing

**Soak testing** (also called **endurance testing**) checks whether an application can operate reliably under a sustained, expected workload for an extended period.

Unlike load testing, which often focuses on how the system behaves when the number of users increases, soak testing focuses on **what happens when the system continues running under normal or expected load for a long time.**

#### Example: Online Banking Application

Imagine a banking application normally handles 500 concurrent users. You conduct a soak test:

- Keep 500 users active.
- Simulate normal banking activities.
- Run the test continuously for 8 hours.
- Monitor memory, CPU, database connections and response times.

#### What does long-run degradation mean?

Long-run degradation means the system's performance **gradually deteriorates** as it continues running.

| Measurement | After 1 hour | After 4 hours | After 8 hours |
| --- | --- | --- | --- |
| Memory usage | 40% | 55% | 85% |
| Average response time | 1 sec | 1.5 sec | 4 sec |
| CPU usage | 30% | 35% | 50% |
| Failed requests | 0.1% | 0.5% | 3% |

The application was working perfectly initially, but its performance deteriorated over time.

Possible reasons include:

- **Memory leaks:** Application keeps consuming memory without releasing it.
- **Database connection leaks:** Connections are opened but not properly closed.
- **Growing caches:** Cached data consumes increasing amounts of memory.
- **Background jobs accumulating:** Tasks are being generated faster than they are processed.
- **Resource exhaustion:** Threads, file handles or other resources are gradually consumed.

#### What does "Eight hours of normal load, watch memory" mean?

This is essentially a soak-testing instruction. Let's break it down:

| Instruction | Meaning |
| --- | --- |
| Eight hours | Run the test continuously for 8 hours |
| Normal load | Simulate the application's expected workload, not an extreme workload |
| Watch memory | Monitor RAM consumption throughout the test |
| Observe degradation | Check whether memory keeps increasing or response times worsen |

#### Writing the non-functional requirement

> The banking application shall support 500 concurrent users under normal operating conditions for a continuous period of 8 hours without significant degradation in response time, memory consumption or transaction success rate.

You should also discuss measurable acceptance criteria with the performance engineering team.

#### Key takeaway

- **Load testing:** Can the application handle the expected number of users?
- **Stress testing:** What happens when the load exceeds the expected capacity?
- **Soak testing:** Can the application sustain the expected load for a long period without degrading?

> A system that works perfectly for 10 minutes but crashes after 6 hours is not a reliable system. That's exactly the kind of problem soak testing is designed to uncover.

---

### 3.2 Spike Testing

**Spike testing** checks how an application behaves when there is a **sudden, dramatic increase or decrease in workload within a very short period.**

Unlike normal load testing, where the number of users increases gradually, spike testing introduces a sudden surge.

#### Example 1: Online Banking Application

Imagine a bank normally handles 1,000 transactions per minute. Suddenly, the government announces a new subsidy, and thousands of customers try to transfer money or check their account balances simultaneously.

The workload suddenly increases to 10,000 transactions per minute for five minutes. This is a spike.

#### Example 2: E-commerce Flash Sale

Normally:

- 500 customers are browsing.
- 100 orders are placed per minute.

Suddenly, a popular product goes on sale. Within seconds:

- 10,000 customers access the website.
- Hundreds try to purchase the same product.
- Payment requests increase dramatically.

#### Potential problems

| Problem | What happens? |
| --- | --- |
| Server overload | Application becomes unresponsive |
| Increased response time | Pages take 20 seconds to load |
| Database overload | Too many simultaneous database requests |
| Failed transactions | Customers cannot complete purchases |
| Resource exhaustion | CPU, memory or connection pools reach capacity |
| Poor recovery | Application remains slow even after traffic returns to normal |

#### What should a System Analyst consider?

As a System Analyst, you should translate these possibilities into requirements and acceptance criteria.

**Non-functional requirement (example):**

> The application shall support a sudden increase in concurrent users from 500 to 5,000 for a duration of five minutes without service failure.

You should also ask:

- What is the expected maximum traffic during an unexpected event?
- What response time is acceptable during the spike?
- Should all transactions succeed, or is some controlled degradation acceptable?
- What should users see if the system cannot process their requests?
- How quickly should the application return to normal performance after the spike?

---

### 3.3 Load vs Stress vs Soak vs Spike

These four terms are often confused.

| Testing type | What are we testing? | Example |
| --- | --- | --- |
| Load testing | Expected workload | 1,000 concurrent users for 1 hour |
| Stress testing | Beyond expected capacity | Increase users until the system breaks |
| Soak testing | Sustained workload over time | 500 concurrent users for 8 hours |
| Spike testing | Sudden workload increase | Increase from 500 to 5,000 users within seconds |

**An easy way to remember:**

- **Load** = Can it handle the expected traffic?
- **Stress** = How much can it handle before breaking?
- **Soak** = Can it keep running for a long time?
- **Spike** = Can it survive a sudden traffic surge?

---

## 4. Reading Performance Test Results

### 4.1 Understanding Percentiles

**p95** means the 95th percentile response time. It tells us that 95% of requests completed within that time, while the slowest 5% took longer.

Similarly:

| Percentile | Meaning |
| --- | --- |
| **p50** | 50% of requests completed within this time. This is also called the **median**. |
| **p95** | 95% of requests completed within this time. |
| **p99** | 99% of requests completed within this time. Only 1% took longer. |

### 4.2 Why Averages Mislead

Consider this example: an application processes 100 orders.

- 95 orders take 100 milliseconds each.
- 5 orders take 3 seconds each.

The average response time is:

```
(95 × 100 + 5 × 3000) / 100 = 245 ms
```

The average is only 245 ms, which looks quite good. **But 5 customers waited 3 seconds!**

This is why the guidance is: **use p95 and p99, not averages.** The average can hide poor experiences for a small percentage of users.

### 4.3 Questions to Ask About Any Performance Result

Suppose a developer tells you:

> "The application response time is 200 ms. Performance is excellent."

As a System Analyst, you should not accept this result without understanding the conditions under which it was measured. Three questions are important.

#### A. What load was used?

How many users were accessing the application simultaneously?

| Test | Concurrent users | p95 response time |
| --- | --- | --- |
| Test 1 | 100 | 200 ms |
| Test 2 | 1,000 | 500 ms |
| Test 3 | 5,000 | 4 seconds |

The application performs well with 100 users but struggles with 5,000. If the business expects 5,000 concurrent users, the first test doesn't prove that the application is ready.

#### B. What data volume was used?

The amount of data in the database can significantly affect performance. Imagine an online banking application:

| Test environment | Number of customer records | Account search time |
| --- | --- | --- |
| Test 1 | 1,000 | 100 ms |
| Test 2 | 100,000 | 300 ms |
| Test 3 | 10 million | 3 seconds |

Why does this happen?

- Database searches may take longer.
- Indexes may not be optimized.
- Queries may scan too many records.
- Joins between large tables may become expensive.

A system tested with 1,000 records might perform very differently in production, where millions of records exist.

#### C. What environment was used?

Was the performance test conducted in an environment comparable to production?

| Component | Test environment | Production environment |
| --- | --- | --- |
| Application server | 2 CPU cores | 8 CPU cores |
| RAM | 4 GB | 16 GB |
| Database | Small database instance | Large database instance |
| Network | Local network | Cloud network |

If the test environment is significantly different from production, the results might not accurately represent actual production performance.

> **System Analyst's takeaway:** Whenever someone presents performance results, ask under what conditions those results were obtained.

---

## 5. Bottleneck Analysis

When a performance test fails, ask: **what failed first: the database, Kafka, or the API?**

This is about identifying the **bottleneck** in the system. A bottleneck is a component that limits the overall performance of the application.

### 5.1 Database Bottleneck

The database stores and retrieves application data.

Possible problems:

- Too many simultaneous database connections.
- Slow SQL queries.
- Missing indexes.
- Database CPU or memory exhaustion.
- Database locks causing transactions to wait.

**Example:** The API receives a request, but it takes 8 seconds to retrieve the customer's account balance from the database. The API might be working perfectly, but the database is slowing everything down.

### 5.2 Kafka Bottleneck

Kafka is a distributed event-streaming platform used to handle large volumes of events asynchronously.

Imagine that every successful fund transfer generates events such as:

- Transaction completed.
- Send SMS notification.
- Send email confirmation.
- Update transaction history.

These events are published to Kafka for other services to process.

Possible problems:

- Events are being generated faster than consumers can process them.
- Kafka consumers are lagging behind.
- Brokers are overloaded.
- Messages are taking too long to be delivered.

**Example:** Customers successfully transfer money, but SMS notifications arrive 10 minutes later because the notification service cannot process Kafka messages fast enough. The fund transfer might be working, but the event-processing pipeline has a bottleneck.

### 5.3 API Bottleneck

An API allows different applications or services to communicate. For example, the banking frontend calls the fund-transfer API.

Possible problems:

- Too many incoming requests.
- Insufficient application server capacity.
- Slow business logic.
- Thread pool exhaustion.
- External service calls taking too long.

**Example:** The API can handle only 500 requests per second, but suddenly receives 2,000 requests per second. Requests start queuing up, response times increase, and some requests fail.

### 5.4 Why Ask What Failed First

Because fixing the wrong component will not solve the problem.

| First component to struggle | Possible corrective action |
| --- | --- |
| Database | Optimize queries, indexes or database capacity |
| Kafka | Increase consumer capacity, investigate lag |
| API | Scale application instances, optimize processing |

---

## 6. Chaos Engineering

Chaos engineering is the practice of deliberately introducing failures to see how a system behaves. A chaos experiment follows five steps: **define steady state, form a hypothesis, inject a failure, observe, and restore and learn.**

### 6.1 Step 1: Define Steady State

**Steady state means the normal, healthy operating condition of the application.**

Before deliberately breaking something, we need to understand what normal behaviour looks like. For example, consider the banking application. Under normal conditions:

| Parameter | Expected behaviour |
| --- | --- |
| Login | Users can log in successfully |
| Account balance | Loads within 2 seconds |
| Fund transfer | Completes within 3 seconds |
| API availability | 99.9% |
| Transaction failures | Below 0.5% |

These measurements establish the application's steady state.

#### Why is this important?

Suppose we deliberately disconnect the database and observe that account balances are unavailable. Is this unexpected? Not really. We already know that the application depends on the database.

What we actually want to investigate is whether the application **handles that failure gracefully**. For example:

- Does it display a meaningful error?
- Does it avoid corrupting transaction data?
- Does it recover automatically?
- Does it resume processing when the database returns?

Without defining the steady state, we cannot meaningfully judge whether the experiment was successful.

> **System Analyst's role:** Help establish measurable expectations for normal application behaviour.

### 6.2 Step 2: Form a Hypothesis

A hypothesis is an assumption or prediction about how the system should behave when a failure occurs.

Imagine we want to test what happens when the database becomes unavailable. We formulate the following hypothesis:

> If the PostgreSQL database becomes temporarily unavailable, the banking application should continue responding to customer requests with appropriate error messages, should not lose or duplicate transactions, and should recover automatically when the database connection is restored.

Notice that this hypothesis describes the **expected business behaviour**, not the technical implementation. Let's break it down:

| Expected behaviour | What are we checking? |
| --- | --- |
| Application remains responsive | Does the entire application crash? |
| Meaningful error messages | Does the customer see a useful message rather than a blank screen? |
| No duplicate transactions | Can a retry accidentally debit the customer twice? |
| No data corruption | Is transaction data consistent? |
| Automatic recovery | Does the application start working again after database restoration? |

#### An important distinction

A hypothesis is not simply: *"The application should not fail."*

It should specify **what behaviour is expected, under which failure condition, and how we will measure success.**

> **System Analyst's role:** Translate business expectations into clear, measurable failure-handling requirements.

### 6.3 Step 3: Inject a Failure

Now comes the actual experiment. We deliberately introduce a failure into one component. For our banking application, we decide to simulate database unavailability.

Possible ways to inject failures include:

| Failure injected | What are we simulating? |
| --- | --- |
| Stop the database | Database server failure |
| Disconnect network connectivity | Network failure |
| Shut down an API instance | Application server failure |
| Introduce network latency | Slow network communication |
| Stop a Kafka consumer | Event-processing failure |
| Introduce packet loss | Unreliable network communication |

> **Important:** Chaos experiments should have an agreed scope, safeguards, monitoring and rollback plan. They should normally begin in a controlled non-production environment. Production experiments require additional authorization and protection.

> **System Analyst's role:** Help identify which business functions and customer journeys must be tested when the failure is introduced.

### 6.4 Step 4: Observe

This is where we compare **what actually happens** with **what we predicted** in our hypothesis.

Imagine the database is unavailable. The test team observes the following:

| Observation | Actual result | Expected result | Status |
| --- | --- | --- | --- |
| Application remains accessible | Yes | Yes | ✅ Pass |
| Account balance request | Displays meaningful error | Meaningful error | ✅ Pass |
| Fund transfer | Returns an error | Safe failure | ✅ Pass |
| Duplicate debit | One customer was debited twice | No duplicate debit | ❌ Fail |
| Recovery after DB restoration | Application resumes | Automatic recovery | ✅ Pass |

The application handles database unavailability reasonably well, but **a customer can be debited twice**. This is a serious business risk.

#### Why might this happen?

Consider this sequence:

1. Customer initiates a transfer of $500.
2. The bank processes the debit.
3. The database connection fails before the customer receives confirmation.
4. The customer assumes the transaction failed.
5. The customer clicks Transfer again.
6. The bank processes another $500 debit.

The customer has now been charged twice. This is precisely the kind of weakness that a chaos experiment can uncover.

> **System Analyst's role:** Analyze the business impact, identify the affected requirements, and work with developers, testers and SRE engineers to define corrective actions.

### 6.5 Step 5: Restore and Learn

Once the experiment is complete, we remove the injected failure and restore the system to its normal condition. In our example:

- Restart the database.
- Restore database connectivity.
- Verify that the application reconnects.
- Verify that transactions are consistent.
- Check whether any requests are stuck or duplicated.
- Confirm that normal operations resume.

But the most important part is **what we learn** from the experiment.

Our experiment revealed that a repeated request could result in duplicate debits. The team may decide to implement **idempotency**.

> **Idempotency** means that processing the same transaction request multiple times should not result in multiple financial transactions.

For example: a customer initiates a $500 transfer with transaction request ID `TXN123`. If the customer retries the same request using `TXN123`, the system recognizes that it has already processed that request and does not debit another $500.

The team then updates the requirements and adds appropriate test cases. This is how chaos engineering contributes to **continuous reliability improvement**.

### 6.6 Relevance to a System Analyst

A System Analyst may not inject failures or configure chaos-testing tools personally. However, they should be able to contribute to all five stages.

| Chaos experiment stage | System Analyst contribution |
| --- | --- |
| Define steady state | Document normal business and system expectations |
| Form a hypothesis | Define expected behaviour during failures |
| Inject a failure | Identify affected features, workflows and business processes |
| Observe | Evaluate actual behaviour against requirements |
| Restore and learn | Capture gaps, update requirements and acceptance criteria |

### 6.7 Other Practical Chaos Experiment Scenarios

Here are some scenarios you might encounter in a banking or enterprise application.

| Experiment | Failure introduced | What should we verify? |
| --- | --- | --- |
| Database failure | Database becomes unavailable | No data corruption or duplicate transactions |
| API failure | One API instance stops | Requests are routed to healthy instances |
| Kafka failure | Kafka consumer stops | Events are retained and processed after recovery |
| Network latency | API communication becomes slow | Requests time out gracefully without duplicate processing |
| Server failure | One application server crashes | Service continues through other instances |
| Third-party failure | Payment gateway becomes unavailable | Customer receives a meaningful status and transaction is handled safely |

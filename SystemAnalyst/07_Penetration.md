# Penetration Testing for System Analysts

A practical guide to what penetration testing is, what testers try, how a System Analyst contributes (assets, abuse cases and security acceptance criteria), how findings are ranked, what a release criterion looks like, and how the OWASP Top 10 relates to all of this. The running example is an online banking application.

---

## Table of Contents

1. [What Is Penetration Testing?](#1-what-is-penetration-testing)
   - 1.1 [Normal Tester vs Penetration Tester](#11-normal-tester-vs-penetration-tester)
   - 1.2 [The Four Characteristics](#12-the-four-characteristics)
   - 1.3 [Why Is Authorisation Important?](#13-why-is-authorisation-important)
2. [What Does a Penetration Tester Try?](#2-what-does-a-penetration-tester-try)
3. [What Does the System Analyst Contribute?](#3-what-does-the-system-analyst-contribute)
   - 3.1 [Identify Business-Critical Assets](#31-identify-business-critical-assets)
   - 3.2 [Define Abuse Cases](#32-define-abuse-cases)
   - 3.3 [Define Security Acceptance Criteria](#33-define-security-acceptance-criteria)
4. [How Are Penetration Testing Findings Ranked?](#4-how-are-penetration-testing-findings-ranked)
   - 4.1 [Illustrative Severity Ratings](#41-illustrative-severity-ratings)
   - 4.2 [What a Penetration Testing Report Includes](#42-what-a-penetration-testing-report-includes)
5. [Release Criterion: No Critical or High Findings Open](#5-release-criterion-no-critical-or-high-findings-open)
   - 5.1 [Example: Can the Application Be Released?](#51-example-can-the-application-be-released)
   - 5.2 [A Possible Release Criterion](#52-a-possible-release-criterion)
6. [OWASP Top 10](#6-owasp-top-10)
   - 6.1 [What Is OWASP?](#61-what-is-owasp)
   - 6.2 [The Ten Categories (2025)](#62-the-ten-categories-2025)

---

## 1. What Is Penetration Testing?

Penetration testing, commonly called **pen testing**, is an **authorised attempt to attack an application or system** to identify security weaknesses before malicious attackers can exploit them.

### 1.1 Normal Tester vs Penetration Tester

Think of it this way:

| A normal tester checks whether... | A penetration tester checks whether... |
| --- | --- |
| A customer can log in successfully. | Someone can bypass the login mechanism. |
| A customer can view their account balance. | Customer A can manipulate a request to view Customer B's balance. |

The objective is not just to check whether the application works correctly. It is to discover whether someone can **misuse, manipulate or gain unauthorised access** to it.

### 1.2 The Four Characteristics

| Characteristic | What it means | Example |
| --- | --- | --- |
| Authorised simulated attack | The organisation gives explicit permission to test its systems. | A bank authorises a security company to test its banking application. |
| By specialists, often external | Security professionals with specialised skills perform the testing. | An external cybersecurity firm attempts to exploit application weaknesses. |
| Scoped and time-boxed | Testing is restricted to agreed systems, activities and dates. | Test only the banking web application between 1–15 December. |
| Findings ranked by risk | Discovered weaknesses are classified according to their severity and impact. | A vulnerability exposing all customer balances is rated Critical or High. |

### 1.3 Why Is Authorisation Important?

Authorisation is what separates penetration testing from an actual attack. The organisation's explicit permission defines what may be tested, when, and by whom, and it keeps the testing legal and controlled.

---

## 2. What Does a Penetration Tester Try?

Let's take some realistic examples.

| Area being tested | What the penetration tester attempts | Potential business impact |
| --- | --- | --- |
| Authentication | Bypass login or exploit weak password handling. | Unauthorised account access. |
| Authorisation | Access another customer's account or statements. | Customer data exposure. |
| Data protection | Intercept or access sensitive information. | Exposure of personal or financial information. |
| Input validation | Send malicious inputs to exploit the application. | Database compromise or data manipulation. |
| Session management | Reuse or hijack another user's session. | Impersonation of a customer. |
| API security | Modify API requests to access restricted functions. | Unauthorised transfers or account changes. |

---

## 3. What Does the System Analyst Contribute?

This is the most important part from the analyst's perspective.

A penetration tester **discovers vulnerabilities**. But the System Analyst helps ensure that the application has clearly defined **business assets, security expectations and acceptance criteria**.

There are three important contributions:

1. Identify business-critical assets
2. Define abuse cases
3. Define security acceptance criteria

### 3.1 Identify Business-Critical Assets

First, the analyst identifies what the organisation needs to protect. For a banking application:

| Business asset | Why it is important | What could go wrong? |
| --- | --- | --- |
| Account balances | Represents customers' money. | An attacker views or manipulates another customer's balance. |
| Transaction records | Provides financial history and auditability. | Transactions are modified or deleted. |
| Customer personal data | Contains confidential information. | Names, addresses or identification details are exposed. |
| Login credentials | Protect access to accounts. | An attacker takes over a customer's account. |
| Payment details | Used to initiate financial transactions. | Unauthorised payments are initiated. |

The analyst should ask:

- What information is confidential?
- Which operations involve financial risk?
- Which users can access which information?
- What happens if this information is exposed or modified?
- Which business functions would be most damaging if compromised?

These answers help security specialists understand what needs particular attention during penetration testing.

### 3.2 Define Abuse Cases

You may already be familiar with user stories. A **user story** describes what a legitimate user wants to achieve. An **abuse case** describes how someone might misuse the application to achieve something they are not authorised to do.

**Normal user story**

> As a logged-in customer, I want to view my account balance so that I can monitor my finances.

**Abuse case**

> As a malicious customer, I attempt to view another customer's account balance by modifying the account ID in the API request.

Compare them:

| User story | Abuse case |
| --- | --- |
| Customer A views their own balance. | Customer A attempts to view Customer B's balance. |
| Customer initiates an authorised transfer. | Customer attempts to transfer money from another customer's account. |
| Customer downloads their statement. | Customer attempts to download another customer's statement. |
| Customer updates their profile. | Customer attempts to modify another customer's profile. |

The analyst should consider **both legitimate and malicious behaviour** when defining requirements.

### 3.3 Define Security Acceptance Criteria

How will we decide whether the security requirement has been satisfied? Let's take the account balance example.

**Requirement BR-02: Account Access Control**

> Only an authenticated and authorised customer should be able to access their own account information.

Possible acceptance criteria:

- Customer A can view their own account balance.
- Customer A cannot view Customer B's account balance by modifying the account ID in the API request.
- The backend rejects unauthorised access attempts.
- Unauthorised access attempts are logged for security monitoring.
- No customer should be able to access another customer's statements or transaction history without appropriate permission.

Notice that these are **testable requirements**. They tell developers what to implement and testers what to verify.

---

## 4. How Are Penetration Testing Findings Ranked?

Not every vulnerability has the same level of risk.

### 4.1 Illustrative Severity Ratings

Suppose the security company discovers these three issues:

| Finding | Possible impact | Typical severity |
| --- | --- | --- |
| Customer A can view Customer B's account balance. | Confidential financial data exposed. | Critical / High |
| Application reveals unnecessary technical information in error messages. | May help attackers understand the system. | Medium |
| A security-related HTTP header is missing. | May increase exposure to certain attacks. | Low |

> These are illustrative ratings. The actual severity depends on exploitability, business impact, exposure and other factors.

### 4.2 What a Penetration Testing Report Includes

A penetration testing report typically includes:

| Element | What it answers |
| --- | --- |
| Vulnerability description | What weakness was found? |
| Evidence | How was the weakness demonstrated? |
| Affected component | Which application, API or service is affected? |
| Severity | Critical, High, Medium or Low. |
| Business impact | What could happen if exploited? |
| Recommendation | How should the issue be fixed? |

---

## 5. Release Criterion: No Critical or High Findings Open

"No critical or high findings open at release" is a **security acceptance criterion**.

### 5.1 Example: Can the Application Be Released?

Imagine the application is ready for production deployment. The penetration testing team has completed its testing and submitted its report. The report contains:

| Finding | Severity | Status |
| --- | --- | --- |
| PT-001 – Access to another customer's account | High | Open |
| PT-002 – Missing security header | Low | Open |
| PT-003 – Weak session timeout configuration | Medium | Fixed |

**Can the application be released?**

Under the stated acceptance criterion, **No**, because a High-severity finding remains unresolved.

The team must fix the vulnerability and have it retested. Once the finding is verified as fixed, its status can be changed to **Closed**.

### 5.2 A Possible Release Criterion

> The application must not be released with unresolved Critical or High severity penetration testing findings. All identified findings must be documented, risk-assessed and tracked to closure or formally approved risk acceptance.

**One important distinction:** an organisation may formally accept certain risks through an authorised exception process. That is a **governance decision**, not the same as saying the vulnerability has been fixed.

---

## 6. OWASP Top 10

### 6.1 What Is OWASP?

**OWASP** stands for the **Open Worldwide Application Security Project**, a community-driven application security project.

OWASP publishes a document called the **OWASP Top 10**, which highlights some of the most important security risks affecting web applications. Think of it as a security awareness and reference guide that helps developers, testers, analysts and security specialists understand common categories of vulnerabilities.

The latest released version is **OWASP Top 10:2025**.

### 6.2 The Ten Categories (2025)

Here are the ten categories, explained in simple language:

| OWASP 2025 category | Simple explanation | Banking example |
| --- | --- | --- |
| A01 – Broken Access Control | Users can access things they shouldn't. | Customer A views Customer B's balance. |
| A02 – Security Misconfiguration | Security settings are incorrectly configured. | An administrative interface is publicly accessible. |
| A03 – Software Supply Chain Failures | Compromised or vulnerable software components enter the application supply chain. | A vulnerable third-party library is included in the banking application. |
| A04 – Cryptographic Failures | Sensitive data is not adequately protected using cryptography. | Customer data is stored without appropriate encryption. |
| A05 – Injection | Malicious input is interpreted as executable commands or queries. | An attacker manipulates an input to execute an unintended database query. |
| A06 – Insecure Design | Security weaknesses exist in the application's design. | A transfer workflow has no protection against unauthorised transaction attempts. |
| A07 – Authentication Failures | The application does not correctly establish or maintain user identity. | An attacker bypasses or exploits the login process. |
| A08 – Software or Data Integrity Failures | Software or data is modified or trusted without proper integrity verification. | An attacker alters a software update or transaction-related data. |
| A09 – Security Logging and Alerting Failures | Important security events are not properly recorded or alerted on. | Repeated unauthorised account access attempts go unnoticed. |
| A10 – Mishandling of Exceptional Conditions | Unexpected errors or failures are handled insecurely. | A transfer fails halfway through and leaves the transaction in an inconsistent state. |

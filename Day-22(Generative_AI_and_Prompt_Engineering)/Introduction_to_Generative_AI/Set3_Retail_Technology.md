# Introduction to Generative AI – Set 3: Retail Technology Team

## 1. Classification of the eight activities

| # | Activity | Classification | Reason / control |
|---|---|---|---|
| 1 | Generating SQL for a report | Suitable with review | It can draft a query from a schema and reporting requirement. A developer must validate joins, filters, aggregation, permissions and results. |
| 2 | Writing a promotional email draft | Suitable | It can draft audience-appropriate copy. Marketing must check claims, tone, offer terms, consent and brand requirements. |
| 3 | Setting product prices automatically with no review | Unsuitable | Pricing affects revenue, customers and legal obligations. Use governed pricing rules and authorised approval, not unreviewed generated decisions. |
| 4 | Explaining a stack trace | Suitable | It can explain likely causes and propose debugging steps. Developers must reproduce and verify the cause in the real environment. |
| 5 | Summarising customer feedback with names included in the prompt | Unsuitable with identifiable data | Names are unnecessary for many summaries and create privacy exposure. Remove identifiers or use an approved protected system. |
| 6 | Producing a first draft of API documentation | Suitable | It can turn verified endpoints and schemas into readable documentation. Engineers must check methods, fields, errors, authentication and examples. |
| 7 | Generating a regular expression | Suitable with tests | It can propose a regex for a stated format. Developers must test valid, invalid and boundary strings and consider performance. |
| 8 | Confirming a library version from memory | Unsuitable as verification | A model's remembered version may be stale. Check the lockfile, package manager or official registry/release notes. |

## 2. Three suitable use cases and verification

### A. Generating SQL for a report
**Example prompt:** “Using the schema below, write a read-only SQL query that returns monthly sales by region. State assumptions, avoid selecting personal fields, and explain each join and aggregation.”

**Expected output:** A query with explicit joins, date grouping and aggregation, plus stated assumptions.

**Checks:** Review the schema and query plan; test against known sample records; reconcile totals with an approved report; check for duplicate-producing joins; enforce read-only permissions.

### B. Drafting a promotional email
**Example prompt:** “Draft a 120-word promotional email for existing opted-in customers. Use a friendly, clear tone. Include only the offer terms supplied below. Do not invent discounts, deadlines or product claims.”

**Expected output:** Subject line, short body, call to action and any required terms.

**Checks:** Marketing verifies factual claims and brand voice; legal/compliance checks required disclosures; CRM checks audience consent and unsubscribe handling.

### C. Producing a first draft of API documentation
**Example prompt:** “Create API documentation from the supplied OpenAPI specification. For each endpoint include method, path, purpose, authentication, request fields, response example, status codes and errors. Do not infer fields that are not in the specification.”

**Expected output:** Structured endpoint documentation and examples.

**Checks:** Run examples against a test environment, compare all fields with the OpenAPI specification, verify authentication and error responses, and obtain API-owner approval.

## 3. Three unsuitable use cases and failure modes

1. **Automatically setting product prices without review:** The model may invent a price, ignore stock or margin rules, apply an incorrect promotion, or create inconsistent prices. Use deterministic approved pricing rules, audit logs, monitoring and authorised human approval.
2. **Including customer names in an unnecessary prompt:** This creates avoidable personal-data exposure and may breach privacy policy. Remove names and identifiers, aggregate feedback, and use only approved tools.
3. **Confirming a library version from model memory:** Training data may be old or incomplete. A wrong version can introduce compatibility or security issues. Verify the installed version using the package manager/lockfile and consult official release notes and security advisories.

## 4. Why AI output is an aid, not a source of truth

A generative model predicts likely content from patterns; it does not automatically know the current state of the company's systems, the latest policy, or the exact facts of a particular transaction. It can produce fluent but incorrect statements, omit important conditions, or invent details. Therefore, use its output to accelerate drafting and exploration, then verify it against primary sources such as schemas, source code, logs, approved policies, official documentation and measured results. A responsible person must approve decisions and remain accountable for the outcome.

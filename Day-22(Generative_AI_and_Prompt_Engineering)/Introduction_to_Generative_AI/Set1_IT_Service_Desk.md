# Introduction to Generative AI – Set 1: IT Service Desk Team

## 1. Classification of the eight activities

| # | Activity | Classification | Reason / control |
|---|---|---|---|
| 1 | Summarising an incident ticket | Suitable | GenAI can turn lengthy ticket notes into a concise summary. The engineer must check that symptoms, timestamps, impact and troubleshooting steps are preserved. |
| 2 | Drafting release notes | Suitable | It can convert approved commit notes into readable release notes. A release owner must verify features, fixes, known issues and version numbers. |
| 3 | Deciding who receives a production access grant | Unsuitable for autonomous use | Access is a security decision. GenAI may help explain an access request, but an authorised human and the access-control process must approve it. |
| 4 | Explaining an unfamiliar error message | Suitable | It can explain likely causes and suggest diagnostic steps. Engineers must validate suggestions against logs, documentation and the actual environment. |
| 5 | Approving a code change without review | Unsuitable | Generated reasoning cannot replace code review, automated tests, security checks or the required approval workflow. |
| 6 | Generating test-case ideas | Suitable | It can suggest normal, boundary and negative test scenarios. A tester must check coverage and convert relevant ideas into executable tests. |
| 7 | Pasting customer data to get a faster answer | Unsuitable | This can expose personal or confidential information. Use approved tools and masked, synthetic or minimum-necessary data instead. |
| 8 | Drafting user documentation | Suitable | It can create a first draft from verified product behaviour. A product or support owner must validate steps, screenshots, terminology and version details. |

## 2. Three suitable use cases

### A. Incident-ticket summarisation
- **Benefit:** Reduces time spent reading long ticket histories and helps the next engineer understand the issue quickly.
- **Risk:** Important details such as an error code, time, affected service or attempted fix may be omitted or invented.
- **Human check:** Compare the summary with the original ticket. Confirm impact, timeline, exact error text and unresolved actions.

### B. Drafting release notes
- **Benefit:** Produces a consistent, user-friendly first draft from approved change descriptions.
- **Risk:** It may overstate a feature, describe an incomplete change as released, or omit a known limitation.
- **Human check:** The release manager checks every item against merged changes, test results and the approved release scope.

### C. Generating test-case ideas
- **Benefit:** Helps testers discover additional boundary conditions and negative scenarios.
- **Risk:** Suggested tests may not match the product's real requirements or may miss important security and integration cases.
- **Human check:** Map each test to an acceptance criterion, review expected results and execute the tests in a safe test environment.

## 3. Three unsuitable use cases

1. **Granting production access automatically:** A wrong decision can expose systems or data. Access must follow least-privilege rules, identity verification and human approval.
2. **Approving code without review:** AI can miss subtle defects, security vulnerabilities and business-rule violations. Required peer review, CI tests and security scanning must remain in place.
3. **Sending raw customer data to an unapproved assistant:** This can violate privacy, contractual and organisational rules. Mask identifiers and use only approved systems with appropriate data controls.

## 4. Traditional AI versus Generative AI

| Traditional AI | Generative AI |
|---|---|
| Usually predicts, classifies, ranks or detects patterns from input data. | Creates new content such as text, code, summaries, images or test ideas based on learned patterns and the prompt. |
| Often returns a label, score or prediction. | Often returns a natural-language or structured response. |
| Example: a ticket-routing model predicts whether a ticket belongs to the network, database or application team. | Example: a GenAI assistant summarises the ticket, explains the error and drafts a troubleshooting checklist. |

**In simple words:** Traditional AI is commonly used to make a prediction or choose a category. Generative AI is used to produce a new response or draft. Both can be wrong, so their outputs need suitable validation.



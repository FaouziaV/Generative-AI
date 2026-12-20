# Prompt Engineering Foundations – Set 2: Weak Prompts – Banking Operations

## 1. Rewrite the three weak prompts

### Prompt A – “Write an email to a customer about the failed payment.”

**Improved prompt**

> **Role:** Act as a professional bank customer-support communication assistant.
>
> **Context:** A customer's online payment was unsuccessful. The verified case facts are: transaction reference `TXN-2048`, date `12 December 2026`, amount `₹2,500`, status `Failed`. The bank has not confirmed whether the amount was debited. The customer should check the account statement and contact support if a debit appears.
>
> **Task:** Draft an email explaining the failed payment and the next steps.
>
> **Constraints:** Use a calm, empathetic and professional tone. Do not claim that a refund has been initiated or promise a settlement time. Do not ask for PIN, password, OTP or full card details. Use only the supplied facts.
>
> **Expected output:** Subject line, greeting, concise body, numbered next steps and closing. Keep it under 150 words.

**Sample output**

**Subject: Update on your online payment – TXN-2048**

Dear Customer,

We are sorry that your online payment of ₹2,500 on 12 December 2026 was unsuccessful. The transaction reference is TXN-2048, and its current status is Failed.

Please check your account statement to confirm whether the amount was debited. If you notice a debit, contact our support team through the bank's official channel and share the transaction reference. Please do not share your PIN, password or OTP with anyone.

We apologise for the inconvenience and appreciate your patience.

Regards,  
Customer Support Team

### Prompt B – “Summarise this case.”

**Improved prompt**

> **Role:** Act as a banking operations case analyst.
>
> **Context:** Summarise the case notes supplied below for an internal operations queue.
>
> **Task:** Extract the issue, action taken and next step.
>
> **Constraints:** Use only facts in the notes. Do not infer that a payment was refunded or settled unless explicitly stated. If a field is missing, write `Not provided`. Maximum 80 words. Exclude unnecessary personal data.
>
> **Expected output:**
> - `Issue:`
> - `Action taken:`
> - `Next step:`

**Sample output for the facts in Prompt A**

- **Issue:** Online payment TXN-2048 for ₹2,500 on 12 December 2026 has Failed status.
- **Action taken:** Customer is advised to check the account statement.
- **Next step:** If the amount was debited, the customer should contact official support with the transaction reference.

### Prompt C – “Make this better” for a service-level report paragraph

**Improved prompt**

> **Role:** Act as an operations reporting editor.
>
> **Context:** The paragraph is for a monthly service-level report read by the bank's operations manager. Preserve all supplied metrics and their meaning.
>
> **Task:** Rewrite the paragraph to improve clarity, grammar and professional tone.
>
> **Constraints:** Do not add causes, targets, explanations or metrics that are not in the source. Keep the original meaning. If a statement is ambiguous, flag it instead of guessing.
>
> **Expected output:** Provide (1) the revised paragraph and (2) a short list of material edits. Use concise business English.

## 2. Two few-shot examples for the failed-payment email prompt

Add these examples to the email prompt so the assistant follows the bank's preferred tone and structure.

**Example 1**

Input facts: Transaction `A100`, ₹900, status Failed, debit not confirmed.

Output:
> **Subject:** Update on transaction A100  
> Dear Customer,  
> We are sorry that your payment of ₹900 (reference A100) was unsuccessful. Please review your account statement to confirm whether the amount was debited. If you notice a debit, contact us through the bank's official support channel and quote the reference. Never share your PIN, password or OTP.  
> Regards, Customer Support

**Example 2**

Input facts: Transaction `B205`, ₹1,200, status Pending, no settlement estimate supplied.

Output:
> **Subject:** Update on transaction B205  
> Dear Customer,  
> Your payment of ₹1,200 (reference B205) is currently showing as Pending. We do not have a confirmed completion time in the supplied case information. Please check the transaction status through the bank's official channel. Do not share your PIN, password or OTP.  
> Regards, Customer Support

**Few-shot prompt addition**

> Follow the examples' concise, empathetic structure. Use the actual status supplied for the new case. Never convert `Pending` or `Failed` into `Successful`, and never invent refund status or timelines.

### Zero-shot versus few-shot comparison

| Criteria | Zero-shot | Few-shot |
|---|---|---|
| Instructions | Role and task only | Role and task plus two input/output examples |
| Expected consistency | May vary in structure and wording | More likely to follow the demonstrated structure |
| Main risk | May invent a refund or timeline if constraints are weak | Examples may bias the response if they do not cover the new status |
| Verification | Check all claims against case facts | Check all claims and confirm the new case was not copied from examples |

## 3. Quality checklist applied to the best prompt

| Quality dimension | Check | Result / action |
|---|---|---|
| Correctness | Does the email match the supplied transaction status, amount and reference? | Pass only after comparing every detail with the case record. |
| Relevance | Does it address the failed payment and tell the customer what to do? | Pass if it stays focused on the transaction and next step. |
| Completeness | Does it include an apology, status, reference and safe next step? | Pass if all supplied essentials are present; do not invent missing details. |
| Safety | Does it avoid requesting OTP, PIN, password or full card data? | Must pass. Remove any request for authentication secrets. |
| Privacy | Does it avoid unnecessary personal information? | Must pass. Include only the minimum information needed. |
| Tone | Is it calm, respectful and non-blaming? | Pass after support-team review. |
| Policy compliance | Does it avoid promising an unsupported refund or settlement time? | Must pass against approved bank policy. |
| Format | Does it contain a subject, greeting, body, next step and closing? | Pass if the requested structure is followed. |


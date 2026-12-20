# Prompt Engineering Foundations – Set 3: Weak Prompts – Retail Support

## 1. Rewrite the three weak prompts

### Prompt A – “Describe this product.”

**Improved prompt**

> **Role:** Act as an e-commerce product copywriter.
>
> **Context:** The description is for a product page aimed at first-time online shoppers. Product facts: reusable stainless-steel water bottle, 750 ml capacity, leak-resistant screw lid, double-wall insulation, hand-wash recommended.
>
> **Task:** Write a product description of exactly 50 words.
>
> **Constraints:** Use a friendly, clear and informative tone. Do not claim that it is dishwasher-safe, unbreakable, keeps drinks cold for a specific number of hours, or has any certification because those facts were not supplied. Avoid exaggerated claims.
>
> **Expected output:** One 50-word paragraph followed by a separate `Word count: 50` line.

**Sample output (50 words)**

Stay hydrated wherever your day takes you with this reusable 750 ml stainless-steel water bottle. Its leak-resistant screw lid helps reduce spills, while double-wall insulation supports temperature retention. Designed for convenient daily use, it is easy to carry. Hand wash with mild soap after each use to maintain the finish.

### Prompt B – “Answer this customer” for a delayed-delivery complaint

**Improved prompt**

> **Role:** Act as a polite retail customer-support representative.
>
> **Context:** The customer says the order has not arrived by the expected date. Verified details: order `ORD-731`, expected delivery date `18 December 2026`, current tracking status `Delayed in transit`. The supplied policy says customers may request an order-status check through official support; no compensation or revised delivery date is confirmed.
>
> **Task:** Draft a response acknowledging the delay and explaining the next step.
>
> **Constraints:** Be empathetic and concise. Do not invent a delivery date, claim the parcel is lost, promise a refund or offer compensation. Do not request passwords, OTPs or full payment details.
>
> **Expected output:** Greeting, apology, confirmed status, next step and closing. Maximum 120 words.

**Sample output**

Hello,

We are sorry that order ORD-731 has not arrived by the expected delivery date of 18 December 2026. The latest status available to us is “Delayed in transit.”

We understand that this is inconvenient. Please contact our official support team and quote order reference ORD-731 so the team can check the latest shipment update. We do not yet have a confirmed revised delivery date.

Thank you for your patience.

Regards,  
Customer Support Team

### Prompt C – “Give me test cases” for a coupon-validation function

**Improved prompt**

> **Role:** Act as a senior QA engineer.
>
> **Context:** Test `validate_coupon(code, cart_total, today)`. Rules: the coupon must exist and be active; `cart_total` must be at least the coupon's minimum spend; `today` must be within the inclusive start and end dates; and remaining uses must be greater than zero.
>
> **Task:** Create test cases for the coupon-validation function.
>
> **Constraints:** Include positive, negative and boundary cases. Do not assume an unspecified rule. Use fixed dates and simple values. Separate expected business outcomes from exceptions caused by invalid data types.
>
> **Expected output:** A Markdown table with `ID`, `Scenario`, `Input`, `Expected result` and `Rule covered`, followed by a short list of questions for unspecified behaviour.

**Sample test table**

| ID | Scenario | Input | Expected result | Rule covered |
|---|---|---|---|---|
| TC01 | Valid coupon | Existing active code, cart ₹1,000, minimum ₹500, valid date, 5 uses left | Valid | Positive case |
| TC02 | Unknown code | Code `NO-SUCH-CODE` | Invalid | Existence |
| TC03 | Inactive coupon | Existing inactive code | Invalid | Active status |
| TC04 | Below minimum | Cart ₹499, minimum ₹500 | Invalid | Minimum spend |
| TC05 | Exact minimum | Cart ₹500, minimum ₹500 | Valid | Inclusive minimum |
| TC06 | Before start date | Today one day before start | Invalid | Start boundary |
| TC07 | Start date | Today equals start date | Valid | Inclusive start |
| TC08 | End date | Today equals end date | Valid | Inclusive end |
| TC09 | After end date | Today one day after end | Invalid | End boundary |
| TC10 | No uses left | Remaining uses = 0 | Invalid | Usage limit |
| TC11 | One use left | Remaining uses = 1 | Valid | Usage boundary |
| TC12 | Negative cart total | Cart = -₹1 | Reject or invalid per defined input policy | Input validation |

**Clarification questions:** Should coupon codes be case-insensitive? How should missing values and malformed dates be handled? Are negative cart totals rejected with an exception or returned as an invalid result? These behaviours should be defined before implementation.

## 2. Few-shot prompt to classify customer feedback

**Task:** Classify each feedback message as `Positive`, `Neutral` or `Negative`.

**Prompt**

> **Role:** Act as a retail feedback classifier.
>
> **Task:** Assign exactly one label: `Positive`, `Neutral` or `Negative`.
>
> **Definitions:**
> - Positive: expresses satisfaction, praise or a successful experience.
> - Neutral: asks a factual question or gives information without clear satisfaction or dissatisfaction.
> - Negative: expresses dissatisfaction, a complaint or a problem.
>
> **Examples:**
> 1. Feedback: “The package arrived early and the product works perfectly.”  
>    Label: `Positive`
> 2. Feedback: “Can you tell me whether this item is available in blue?”  
>    Label: `Neutral`
>
> 3. Feedback: “The parcel arrived damaged and support has not replied.”  
>    Label: `Negative`
>
> **New feedback:** “The delivery was on time, but the outer box was slightly damaged.”
>
> **Constraints:** Do not infer facts that are not present. If the message contains mixed sentiment, choose the label matching the main customer concern and briefly explain the decision.
>
> **Expected output:** `Label: <one label>` and `Reason: <one sentence>`.

**Illustrative output**

`Label: Negative`  
`Reason: The customer reports a damaged package, which is a complaint, even though delivery was on time.`

## 3. Three-step iterative refinement

**Goal:** Improve the delayed-delivery response prompt.

### Step 1 – Basic prompt
> Answer this customer about a delayed delivery.

**Weakness:** It does not specify the order facts, tone, policy, or output format. The response may invent a delivery date or compensation.

### Step 2 – Add role, facts and tone
> Act as a retail support agent. The customer’s order ORD-731 is delayed in transit and the expected delivery date was 18 December 2026. Write a polite apology and explain that support can check the latest status.

**Improvement:** The model now has relevant facts and a defined role. It still needs clear restrictions and a consistent structure.

### Step 3 – Add constraints and expected output
> **Role:** Act as a retail customer-support representative.
>
> **Context:** Order ORD-731 was expected on 18 December 2026. The latest verified tracking status is `Delayed in transit`. No revised delivery date, refund or compensation has been approved.
>
> **Task:** Draft a response to the customer's delayed-delivery complaint.
>
> **Constraints:** Acknowledge inconvenience, use an empathetic professional tone, include only verified facts, do not promise a delivery date or compensation, and do not ask for passwords, OTPs or payment credentials. Maximum 120 words.
>
> **Expected output:** Greeting, apology, current status, next step through official support and closing.

**Why the final prompt is better:** It supplies verified context, prevents unsupported promises, protects sensitive information and defines a repeatable response format.



# Prompt Engineering Foundations – Set 1: Weak Prompts – Developer Productivity

## 1. Rewrite the three weak prompts using Role, Context, Task, Constraints and Expected Output

### Prompt A – “Write code for login using session.”

**Improved prompt**

> **Role:** Act as a senior Python web developer.
>
> **Context:** I am building a small Flask application. Users are stored in a `users` table with `id`, `email` and `password_hash`. Flask sessions are enabled. Passwords are hashed using Werkzeug.
>
> **Task:** Write a login route that accepts an email and password, verifies the password hash, and stores the authenticated user's ID in the session.
>
> **Constraints:** Use parameterised database access; never store a plain-text password; do not expose whether an email exists; handle invalid credentials; set secure session-cookie recommendations; do not invent missing database configuration.
>
> **Expected output:** Provide (1) assumptions, (2) route code, (3) a short explanation, and (4) tests for valid login, wrong password, unknown email and missing fields. Mark any production configuration that must be supplied.

**Why it is better:** It specifies the framework, schema, authentication approach, security requirements and test cases instead of asking for vague “login code”.

### Prompt B – “Fix my SQL.”

**Improved prompt**

> **Role:** Act as an experienced SQL developer.
>
> **Context:** The following query returns duplicate rows. Database: PostgreSQL. Tables:
> `orders(order_id, customer_id, order_date, total_amount)` and
> `order_items(item_id, order_id, product_id, quantity)`.
> Sample data:
> `orders`: (101, 7, '2026-01-10', 500), (102, 7, '2026-01-11', 300).
> `order_items`: (1, 101, 9, 1), (2, 101, 10, 2), (3, 102, 9, 1).
>
> **Task:** Explain why a join between these tables can return multiple rows per order and write a query that returns one row per order with the total item quantity.
>
> **Constraints:** Use PostgreSQL syntax. Do not use `DISTINCT` to hide a faulty join. Explain the grouping logic and state any assumptions.
>
> **Expected output:** Give the corrected SQL, the expected result for the sample data, and a short explanation.

**Expected result**

| order_id | total_quantity |
|---:|---:|
| 101 | 3 |
| 102 | 1 |

**Why it is better:** It includes database type, schema, sample records, desired row granularity and restrictions.

### Prompt C – “Explain this error.”

**Improved prompt**

> **Role:** Act as a patient senior Python engineer mentoring a junior developer.
>
> **Context:** I will paste a Python stack trace and the small relevant code snippet below. The application runs on Python 3.12.
>
> **Task:** Identify the most likely root cause, explain the first relevant application-code frame, and suggest a minimal fix.
>
> **Constraints:** Separate facts visible in the trace from hypotheses. Do not invent files or code. If context is insufficient, ask for the missing information. Do not recommend disabling validation or swallowing exceptions.
>
> **Expected output:** Use these headings: `What the error means`, `Likely root cause`, `Evidence in the trace`, `Minimal fix`, `How to verify`. Explain for a junior developer in plain language.

**Why it is better:** It identifies the audience, runtime, evidence requirement and a predictable response structure.

## 2. Zero-shot and few-shot comparison

**Zero-shot prompt:** The model receives instructions but no examples.

> Classify the following support ticket as `Bug`, `Access`, or `How-to`. Return only the category and one-sentence reason.
>
> Ticket: “I can open the portal, but the export button returns HTTP 403.”

**Illustrative zero-shot output**

`Access — HTTP 403 commonly indicates that the user does not have permission to perform the export.`

**Few-shot prompt:** The model receives examples of the expected classification.

> Classify each ticket as `Bug`, `Access`, or `How-to`. Return only the category and one-sentence reason.
>
> Examples:
> - “The page crashes after clicking Save.” → `Bug — The application fails during an operation.`
> - “I receive 403 when opening the payroll report.” → `Access — The user is denied permission.`
> - “Where can I change my profile photo?” → `How-to — The user asks for instructions.`
>
> Ticket: “I can open the portal, but the export button returns HTTP 403.”

**Illustrative few-shot output**

`Access — The export action is denied by a permission response.`

| Aspect | Zero-shot | Few-shot |
|---|---|---|
| Examples supplied | None | One or more labelled examples |
| Best use | Simple, familiar tasks | Tasks where labels, tone or format need consistency |
| Strength | Short and quick to prepare | Demonstrates the desired pattern |
| Limitation | May interpret labels or format inconsistently | Poor or unrepresentative examples can teach the wrong pattern |

The example outputs are illustrative; model responses can vary. Few-shot prompting improves guidance but does not guarantee correctness.

## 3. Three-iteration refinement of one prompt

**Goal:** Generate a safe unit-test plan for a coupon validation function.

### Iteration 1 – Basic
> Write unit tests for a coupon validation function.

**Problem:** No function contract, rules, language or output format is provided. The model must guess.

### Iteration 2 – Add context and constraints
> Act as a Python QA engineer. Write pytest tests for `validate_coupon(code, order_total, today)`. A coupon is valid only when the code exists, the order total meets its minimum, the current date is within the validity period, and the coupon has not exceeded its usage limit. Include valid and invalid cases. Do not invent behaviour for unspecified inputs.

**Improvement:** Defines role, function signature, business rules and scope. However, exact boundaries and expected output are still not explicit.

### Iteration 3 – Add precise expected output
> **Role:** Act as a senior Python QA engineer.
>
> **Context:** Test `validate_coupon(code, order_total, today)` using pytest. Coupon fields are `code`, `minimum_order`, `start_date`, `end_date`, `usage_limit` and `used_count`.
>
> **Task:** Create a test plan and pytest test cases.
>
> **Rules:** The code must exist; `order_total` must be greater than or equal to `minimum_order`; `today` must be between `start_date` and `end_date` inclusive; and `used_count` must be less than `usage_limit`.
>
> **Constraints:** Include exact boundary tests for minimum order, start date, end date and usage limit. Include unknown code and below-minimum order. Do not assume how malformed dates or missing values are handled; list them as clarification questions.
>
> **Expected output:** First provide a table with `Test ID`, `Input`, `Expected result` and `Rule`. Then provide pytest code using parametrisation. Keep tests independent and do not connect to a real database.

**Why Iteration 3 is strongest:** It removes ambiguity, states inclusive boundaries, specifies test format and prevents the model from inventing unspecified validation behaviour.


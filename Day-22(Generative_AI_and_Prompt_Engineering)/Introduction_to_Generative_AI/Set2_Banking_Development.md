# Introduction to Generative AI – Set 2: Banking Development Team

## 1. Classification of the eight activities

| # | Activity | Classification | Reason / control |
|---|---|---|---|
| 1 | Explaining a legacy module | Suitable | It can explain code structure and control flow. A developer must compare the explanation with the source and tests. |
| 2 | Writing a regulatory interpretation | Unsuitable as an authority | Regulatory interpretation requires current, jurisdiction-specific expertise. AI may help summarise supplied approved material, but compliance/legal staff must interpret and approve it. |
| 3 | Generating unit-test scaffolding | Suitable | It can draft test structure and cases. Developers must run tests and verify assertions, fixtures and coverage. |
| 4 | Writing a production database dump for debugging | Unsuitable with real sensitive data | Dumps can contain account and personal information. Use masked synthetic data and approved secure environments. |
| 5 | Summarising a long design document | Suitable | It can extract goals, components, decisions and open questions. The owner must verify that no critical requirement or caveat was lost. |
| 6 | Choosing an encryption standard without review | Unsuitable | Cryptographic choices require approved security standards and expert review; an AI answer may be outdated or inappropriate. |
| 7 | Drafting a commit message | Suitable | It can produce a concise message from a diff or developer notes. The developer must confirm that it accurately describes the change. |
| 8 | Calculating interest rates for customers without verification | Unsuitable | Incorrect rates can cause financial harm and compliance issues. Use validated calculation logic and independently verified inputs. |

## 2. Three suitable use cases and verification

### A. Explaining a legacy module
**Expected output:** A plain-language explanation of the module's purpose, inputs, outputs, important functions, dependencies and possible side effects.

**Verification:** Trace the explanation through the actual source code, inspect call sites and tests, and ask the module owner to confirm business meaning. Do not accept guessed behaviour as fact.

### B. Generating unit-test scaffolding
**Expected output:** Test names, fixtures, sample inputs, expected outcomes and test code for normal, boundary and invalid inputs.

**Verification:** Run the tests, check that assertions test the intended requirement, add missing edge cases, and ensure the tests fail when the implementation is deliberately broken. Review coverage and avoid tests that merely repeat implementation details.

### C. Summarising a long design document
**Expected output:** A structured summary containing objective, architecture, key decisions, dependencies, risks, unresolved questions and action items.

**Verification:** Compare each decision and requirement with the source document. Preserve section references and mark any uncertain or missing detail as “not specified” rather than inventing it.

## 3. Three unsuitable use cases and potential harm

1. **Unreviewed regulatory interpretation:** A model may use outdated rules, omit exceptions or apply the wrong jurisdiction. This could lead to non-compliance, audit findings or customer harm. Compliance/legal review and authoritative current sources are mandatory.
2. **Production database dump containing real customer data:** Sharing it with an unapproved model can disclose account details, identifiers or transaction history. Use masked/synthetic data, access controls and approved environments.
3. **Unverified customer interest-rate calculation:** A wrong rate, rounding method or eligibility assumption can result in incorrect charges or disclosures. The approved calculation engine, validated input data, test cases and independent reconciliation must determine the value.

## 4. Five short rules for using GenAI safely

1. **Protect data:** Never paste credentials, keys, card details, customer records or confidential material into an unapproved tool.
2. **Verify facts:** Check code, calculations, regulations, security guidance and version-specific claims against authoritative sources.
3. **Keep human approval:** Do not let GenAI independently approve production changes, access, financial decisions or compliance interpretations.
4. **Provide safe context:** Share only the minimum necessary information; mask sensitive values and state the tool, language, version and constraints.
5. **Test and document:** Run generated code and tests in a safe environment, review the output, and record material AI assistance where policy requires it.



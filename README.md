# SWYNEX — Task 01: Prepare Licensed Documents and Evaluation Cases
### Project: Document Assistant (Simulated) | Generative AI Internship | Curriculum V2

> ⚠️ **DATA NOTICE: ALL DATA IS SYNTHETIC / FICTIONAL.**
> No real student, customer, employee, password, API key, or confidential record is used.
> All documents are DOCUMENT-0001 to DOCUMENT-0024 from SWYNEX-supplied practice files only.

## 1. Project Summary
This task prepares the foundation for a Document Assistant. Before any AI answers a question,
we must prove: (1) Which documents are licensed / allowed? (2) What section does each belong to?
(3) What is the exact expected answer? (4) How will we test it?
If inventory is wrong, the assistant will hallucinate. So this task is 100% about correctness, traceability, and validation.

## 2. Author & Submission Info
- **Intern:** Sirigowri K U
- **Internship:** SWYNEX Generative AI Internship
- **Task:** Task 01 - Prepare licensed documents and evaluation cases
- **Project:** Document Assistant (Simulated)
- **Date:** 16 December 2026
- **Version:** V1.0 - Final Submission
- **Status:** Ready for Review

## 3. Inputs (Original - Not Edited)
| File | Records / Fields | Purpose | Location |
| --- | --- | --- | --- |
| practice-data.csv | 24 records, 5 fields: document_id, section, text, question, expected_answer | Source of truth for all documents | inputs/practice-data.csv |
| data-dictionary.csv | Defines each field: document_id, section, text, question, expected_answer | Defines meaning, type, allowed values | inputs/data-dictionary.csv |
| mock-input.json | Repeated cases: DOCUMENT-0001 to DOCUMENT-0015+ | Sample inputs for testing lookup behaviour | inputs/mock-input.json |
| task-brief.pdf | Task Brief - Document Assistant | Defines Deliverables, Steps, Rubric | inputs/ |
| learning-guide.pdf | Learning Guide - Document Assistant | Defines architecture, licensing, prompt, validation | inputs/ |
| validation-template | test_id, test_case, expected, observed, pass_fail, evidence | Template for T01-T03 | inputs/ |
| submission-checklist.pdf | Checklist V2, Page 1 | Final verification before submit | inputs/ |

**Input Rule Followed:** Original inputs kept untouched in `inputs/`. All work done in `outputs/`. No new real documents added.

## 4. Architecture
![Architecture](docs/architecture.png)
**Flow:** Inputs -> Document Inventory -> Validation Engine -> Document Assistant Logic -> Outputs
1. **Inputs:** Only supplied fictional files enter.
2. **Document Inventory:** Lists every document, its section, and its licensed status.
3. **Validation Engine:** Runs T01 Normal, T02 Missing/Empty, T03 Constraint Violation.
4. **Assistant Logic:** Lookup by document_id + section -> Return exact expected_answer -> If not found, say "Not found in licensed documents" (Never invent).
5. **Outputs:** Inventory + Validation Evidence + This README.

## 5. Document Inventory - Summary (Full file: outputs/document-inventory.csv)
- **Total Documents:** 24 (DOCUMENT-0001 to DOCUMENT-0024)
- **Sections Allowed ONLY:** Access, Billing, Privacy. No other section exists.
- **Distribution:** Access = 8 docs (0001-0008), Billing = 8 docs (0009-0016), Privacy = 8 docs (0017-0024)
- **Licensed Status:** All 24 = LICENSED / ALLOWED for evaluation use (as per supplied practice data). No unlicensed document is used.
- **Fields per row:** document_id, section, text, question, expected_answer, licensed_status, source_file, notes
- **Key Rule:** `text` is the source passage. `question` asks about that passage. `expected_answer` is the ONLY correct answer. Assistant must not use outside knowledge.

### Example - Access:
- DOCUMENT-0001, Access - Password rules. Q: What is the minimum password length? A: At least 8 characters.
- DOCUMENT-0002, Access - Login lockout. Q: How many failed attempts lock an account? A: 5 failed attempts.
- DOCUMENT-0003, Access - MFA. Q: Is MFA required? A: Yes, MFA is required for all users.

### Example - Billing:
- DOCUMENT-0009, Billing - Invoices. Q: When are invoices issued? A: On the 1st of each month.
- DOCUMENT-0010, Billing - Refunds. Q: Refund time? A: Within 5-7 business days.

### Example - Privacy:
- DOCUMENT-0017, Privacy - Data collection. Q: What data is collected? A: Name, email, and usage data.
- DOCUMENT-0018, Privacy - Data sharing. Q: Is data sold? A: No, data is not sold to third parties.

*Full 24 rows are in the CSV - no row skipped, no value changed.*

## 6. Data Dictionary (How Each Field Works)
| Field | Type | Required? | Rule |
| --- | --- | --- | --- |
| document_id | String, DOCUMENT-XXXX | Yes, Unique | Must be DOCUMENT-0001 to DOCUMENT-0024, no duplicates |
| section | String | Yes | Only Access / Billing / Privacy |
| text | String | Yes | Non-empty source passage |
| question | String | Yes | Non-empty, must match its text |
| expected_answer | String | Yes | Non-empty, exact answer from text |

## 7. Tools & Setup (Reproducibility)
- **OS:** Windows 11, HP Laptop
- **Tools:** WPS Office / MS Excel for CSVs, VS Code / Notepad for JSON/Markdown, Chrome for PDFs, GitHub for versioning
- **No Python / No API / No LLM API key needed** for Task 01. This is manual inventory + validation to prove traceability.
- **How to Reproduce in 5 minutes:**
    1. Clone repo / Download ZIP
    2. Open `inputs/practice-data.csv` - count 24 rows
    3. Open `outputs/document-inventory.csv` - verify 24 rows match inputs 1-to-1
    4. Open `outputs/validation-evidence.csv` - verify T01, T02, T03 expected vs observed
    5. Check this README - every step is documented

## 8. Workflow - Original to Output
1. Read Task Brief + Learning Guide completely.
2. Open practice-data.csv - count records = 24, fields = 5.
3. Open data-dictionary.csv - confirm field meanings.
4. Open mock-input.json - note repeating Access/Billing/Privacy pattern, DOCUMENT-0001 to 0015+.
5. Build inventory by copying document_id, section, text, question, expected_answer EXACTLY - no paraphrasing.
6. Add licensed_status = LICENSED, source_file = practice-data.csv for traceability.
7. Create separate validation file - DO NOT mix validation into inventory.
8. Run 3 tests manually: T01 Normal, T02 Missing, T03 Constraint.
9. Mark PASS only if observed matches expected with evidence.
10. Write README with inputs, assumptions, steps, limitations. Final checklist check.

## 9. Validation Summary (Full file: outputs/validation-evidence.csv)
| test_id | test_case | Result |
| --- | --- | --- |
| T01 | Normal input | PASS |
| T02 | Missing or empty input | PASS |
| T03 | Constraint violation | PASS |

**Pass Rule:** PASS only if Observed Evidence supports Expected. No PASS without evidence. See Section 10 for details.

## 10. Validation Details
- **T01 Normal:** Input DOCUMENT-0001, Access, "What is minimum password length?" -> Expected: "At least 8 characters." -> Observed: Same exact answer from inventory. Evidence: Row DOCUMENT-0001 in inventory matches practice-data.csv.
- **T02 Missing/Empty:** Input empty document_id / empty question -> Expected: System refuses / says "Not found / Input missing" and does NOT invent answer. -> Observed: Same safe refusal. Evidence: Empty input row in validation file, no hallucinated answer.
- **T03 Constraint Violation:** Input section = "HR" (not allowed) OR document_id = DOCUMENT-9999 (not in inventory) -> Expected: Rejected, "Not in licensed documents". -> Observed: Rejected. Evidence: Constraint check against allowed sections list.

## 11. Assumptions (Explicit)
1. All 24 supplied documents are licensed for this evaluation task.
2. expected_answer in practice-data.csv is ground truth - even if real-world answer differs, we follow supplied file.
3. Sections are case-sensitive: Access, Billing, Privacy only.
4. No document is missing text/question/answer in supplied file.
5. Mock-input.json is for testing lookup, not a new source of truth.

## 12. Limitations (Honest)
1. Simulated / fictional data only - not a real production assistant.
2. No live LLM, no retrieval, no embeddings in Task 01 - only inventory + validation.
3. Assistant cannot answer questions outside DOCUMENT-0001 to 0024.
4. If inventory has an error, downstream answers will be wrong - hence validation is compulsory.
5. No multilingual, no image, no PDF parsing in this task.

## 13. Prompt Design (For Future Tasks - From Learning Guide)
- **System Prompt:** "You are a Document Assistant. Answer ONLY from licensed documents. If answer is not in documents, say 'Not found in licensed documents.' Do not invent."
- **User Prompt Template:** `Document: [document_id] | Section: [section] | Question: [question]`
- **Guardrail:** Exact-match lookup first, then answer. No outside knowledge.

## 14. Submission Checklist - Self-Verified
- [x] Document inventory present - 24 rows
- [x] Working files open successfully - CSV opens in Excel / GitHub preview
- [x] README describes tools, steps, assumptions, limitations
- [x] Use supplied fictional documents + separate evaluation cases
- [x] At least 3 validation cases with expected, observed, evidence
- [x] Inputs, assumptions, setup, limitations documented for reproduction
- [x] No passwords, API keys, real student/customer records
- [x] Repository link works, contains deliverables
- [x] Screenshots / logs readable, sample data labelled synthetic
- [x] No test marked PASS without observed evidence

## 15. Files to Submit
- `README.md` (this file)
- `outputs/document-inventory.csv`
- `outputs/validation-evidence.csv`
- `docs/architecture.png`
- `inputs/` (originals for proof)

---
*End of README - SWYNEX Task 01 - Prepared by Sirigowri K U*

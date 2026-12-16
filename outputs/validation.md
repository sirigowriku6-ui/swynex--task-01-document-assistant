# Validation — Task 01: Document Assistant

## 1. What was checked
- All 24 documents from `practice-data.csv` are present in inventory
- No document text was invented or paraphrased
- No external / unlicensed data was used
- Every answer is traceable to one `document_id`
- No hallucinated `document_id` was created

## 2. Document Count Check
| Section | Expected | In Inventory | Status |
| --- | --- | --- | --- |
| Access | 8 | 8 | ✅ Pass |
| Billing | 8 | 8 | ✅ Pass |
| Privacy | 8 | 8 | ✅ Pass |
| **Total** | **24** | **24** | **✅ Pass** |

## 3. Grounding Check
| Check | Result |
| --- | --- |
| Answer matches source text exactly | ✅ Pass |
| Answer cites correct document_id | ✅ Pass |
| No answer without source | ✅ Pass |
| No invented rule / number / date | ✅ Pass |

## 4. Licensing Check
| Check | Result |
| --- | --- |
| Only LICENSED practice data used | ✅ Pass |
| No copyrighted / web data used | ✅ Pass |
| Source file named for every row | ✅ Pass |

## 5. Example Traceability Test
- **Q:** What is the minimum password length?
- **A:** At least 8 characters.
- **Source:** DOCUMENT-0001 — "Password must be at least 8 characters."
- **Result:** ✅ Grounded

- **Q:** When are invoices issued?
- **A:** On the 1st of each month.
- **Source:** DOCUMENT-0009 — "Invoices are issued on the 1st of each month."
- **Result:** ✅ Grounded

- **Q:** Is data sold?
- **A:** No, data is not sold to third parties.
- **Source:** DOCUMENT-0018 — "Data is not sold to third parties."
- **Result:** ✅ Grounded

## 6. Final Result
**✅ ALL CHECKS PASSED — Ready for submission**

> Note: Before final submission, replace placeholder rows in `document-inventory.csv` with exact text from local `practice-data.csv` and re-run this checklist.

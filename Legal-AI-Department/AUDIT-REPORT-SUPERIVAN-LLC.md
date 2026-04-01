# SUPERIVAN LLC — FULL LEGAL AUDIT REPORT
## Generated: 2026-03-30

**Company:** Super Ivan LLC
**USDOT:** 4384551 | **MC:** MC-1719325
**Address:** 221 SW 12th St Apt 1521, Miami, FL 33130
**Phone:** (786) 747-8516 | **Email:** info@superivanllc.com
**Documents Audited:** 17 operational forms + 3 internal reports
**Prior Company:** Rebranded from 24-7 Logistic Services LLC (USDOT 3005919, MC 026561)

---

## OVERALL SCORE: 78/100 — YELLOW (Mostly Compliant)

Strong foundation. The tariff is comprehensive (~45 pages, 18+ regulatory citations), and a prior audit already fixed 9 regulatory gaps. But there are critical items that still need attention.

---

## DOCUMENTS INVENTORY

### Operational Documents (17):
1. 01_Combined_Tariff.html — Master tariff, ~45 pages, Items 1-40 (rules) + Items 100-116 (rates)
2. 02_Interstate_Bill_of_Lading.html — 2-page BOL with terms & conditions
3. 03_New_Written_Estimate.html — 2-page estimate form + Table of Measurements
4. 04_Accessorial_Services_Form.html — Additional services pricing
5. 05_Credit_Card_Authorization.html — Payment authorization
6. 06_Delivery_Acceptance_Form.html — Internal carrier-to-carrier delivery handoff
7. 07_Packing_Materials_Bulky_Article.html — Packing materials & bulky item pricing
8. 08_Transfer_of_Responsibility.html — Power of attorney for customer representative
9. 09_Descriptive_Inventory.html — Item-by-item inventory with condition codes
10. 10_Extraordinary_Value_Inventory.html — High-value items ($100+/lb)
11. 11_Inventory_Control_Form.html — BINGO sheet (1-600 items)
12. 12_LD_Envelope.html — Long distance shipment cover sheet
13. 13_Long_Distance_Form.html — Delivery logistics and schedule
14. 14_Packing_Inventory.html — Packed box tracking
15. 15_Storage_Form.html — Storage intake (internal)
16. 16_Physical_Survey_Weight_Waiver.html — Survey and weighing rights waiver
17. 17_Storage_Contract_Warehouse_Receipt.html — Formal storage agreement (12 terms)

### Reports (3):
- REPORT_Regulatory_Changes.html — 9 regulatory fixes applied
- REPORT_Rebranding_Changes.html — Full rebrand from 24-7 Logistic Services LLC
- REPORT_24-7_Regulatory_Audit.html — Original 13-gap audit of predecessor company

---

## CRITICAL ISSUES (Fix Immediately)

### 1. Bill of Lading — Missing Weight Field
**Regulation:** 49 CFR §375.505(b)(3)
**Issue:** No field for actual weight or method of determining weight anywhere on the BOL.
**Risk:** Cannot prove charges on weight-based moves. Customers can dispute every charge.
**Fix:** Add "Estimated Weight _____ lbs" and "Actual Weight _____ lbs" fields.

### 2. Bill of Lading — No Inventory/Goods Description Reference
**Regulation:** 49 CFR §375.505(b)(2)
**Issue:** No inventory reference field, no "see attached inventory" checkbox, no item count.
**Risk:** Cannot prove what was received. Cannot defend against missing-item claims.
**Fix:** Add "Descriptive Inventory attached: ☐ Yes, Pages: ___" and "Total Pieces: ___"

### 3. Bill of Lading — No "Your Rights" Booklet Acknowledgment
**Regulation:** 49 CFR §375.501(a)
**Issue:** No signed acknowledgment that customer received FMCSA booklet. (Written Estimate has it, BOL does not.)
**Risk:** FMCSA violation per move.
**Fix:** Add acknowledgment checkbox with signature line.

### 4. Written Estimate — No Valuation Options Explained
**Regulation:** 49 CFR §375.303
**Issue:** Has "Valuation Charge" line item but never explains FVP vs. Released Value options.
**Risk:** Customer can't make informed choice. Default to full liability.
**Fix:** Add valuation explanation section matching the BOL's valuation section.

### 5. Written Estimate — No 110% Rule / 30-Day Balance Disclosure
**Regulation:** 49 CFR §375.405
**Issue:** For non-binding estimates, must explain 110% collection limit at delivery and 30-day balance terms. Completely absent.
**Risk:** Cannot enforce collection above estimate. FMCSA violation.
**Fix:** Add disclosure paragraph for non-binding estimate option.

### 6. Credit Card Form — PCI-DSS Violation (CVV Storage)
**Issue:** Collects copies of card front/back AND CVV number on paper.
**Risk:** PCI-DSS explicitly prohibits CVV storage. Penalties, card processing loss, breach liability.
**Fix:** Remove CVV field. Remove card copy requirement. Use PCI-compliant processor.

### 7. Credit Card Form — "Nonrefundable" Payment Language
**Issue:** Blanket "payment is nonrefundable" conflicts with FMCSA cancellation rights and your own cancellation policy (which allows graduated refunds).
**Risk:** Consumer protection complaints. Contradictory terms = unenforceable.
**Fix:** Align refund language with cancellation policy in Written Estimate.

---

## HIGH-PRIORITY ISSUES (Fix Within 14 Days)

### 8. Written Estimate — No Estimate Expiration Date
**Issue:** No field for estimate validity period.
**Risk:** Customer presents 6-month-old estimate as valid.
**Fix:** Add "This estimate valid until: ___________"

### 9. Written Estimate — No "Services NOT Included" Section
**Regulation:** 49 CFR §375.401(b)(8)
**Issue:** Must list services carrier will NOT provide.
**Fix:** Add exclusions section.

### 10. Accessorial Services — Ambiguous Admin Fee
**Issue:** "Applied to all moves $2,000.00+" shown with "$2,000.00+" in charge column. Unclear if fee IS $2,000 or applies TO moves over $2,000.
**Risk:** Customer disputes, deceptive practice claims.
**Fix:** Clarify: "Admin Fee: $____ (applied to moves totaling $2,000 or more)"

### 11. Inventory Control (BINGO) — Dangerous Waiver Without Warning
**Issue:** Customer can "waive the right to check" inventory with no warning about claim implications.
**Risk:** Customers sign waiver then file claims; company may try to deny based on waiver = bad faith.
**Fix:** Add warning: "Waiving this right may affect your ability to file claims for missing items."

### 12. Transfer of Responsibility — Too Broad, No Limits
**Issue:** Unlimited power of attorney, no expiration, no revocation mechanism, no scope limits.
**Risk:** Representative makes unauthorized decisions; customer claims they didn't consent.
**Fix:** Add expiration date, revocation clause, scope limitations.

### 13. Long Distance Form — No Late Delivery Remedy
**Issue:** Delivery windows stated (1-30 business days) but zero consequence for missing them.
**Risk:** Delay claims with no documented process. Customer expects compensation.
**Fix:** Add delay claim rights language referencing BOL Terms Section 2.

---

## MODERATE ISSUES (Fix Within 30 Days)

| # | Issue | Document | Fix |
|---|-------|----------|-----|
| 14 | Bulky article prices are ranges ($100-$500) not fixed | Packing Materials | Use fixed rates or clear formula |
| 15 | "Complete Occupancy of Truck" — no listed price | Accessorial Services | Add pricing or "quoted per job" |
| 16 | No customer signature on storage intake | Storage Form | Add customer signature line |
| 17 | No rate increase notification in storage contract | Storage Contract | Add 30-day notice requirement |
| 18 | No dispute resolution clause in storage contract | Storage Contract | Add arbitration/mediation clause |
| 19 | 4% CC surcharge may violate some state laws | Credit Card Auth | Check state laws where you operate |
| 20 | No carrier email on BOL header | Bill of Lading | Add email address |
| 21 | Weight Waiver doesn't state who pays for reweigh | Weight Waiver | Add: carrier pays if reweigh is lower |
| 22 | Zelle not a recognized FMCSA payment method | Multiple | OK if CC/MO also accepted (they are) |

---

## WHAT YOU HAVE vs. WHAT YOU'RE MISSING

### Documents You're MISSING:

| # | Document | Priority | Why You Need It |
|---|----------|----------|----------------|
| 1 | Customer Claims Form | HIGH | No standardized claim filing process |
| 2 | Employee/Driver Agreement | HIGH | No employment terms documentation |
| 3 | Independent Contractor Agreement | HIGH (if using ICs) | Misclassification protection |
| 4 | Employee Handbook | HIGH | Required policies (at-will, harassment, safety) |
| 5 | Drug & Alcohol Policy | HIGH | DOT-mandated for CMV drivers |
| 6 | Safety Program / IIPP | HIGH | OSHA requirement |
| 7 | Privacy Policy | HIGH | CCPA/state law requirement |
| 8 | Vehicle Inspection Report (daily) | HIGH | DOT-mandated pre-trip/post-trip |
| 9 | Background Check Authorization (FCRA) | HIGH | Required before running any check |
| 10 | TCPA Consent Records System | CRITICAL | If doing ANY outbound calls/texts |
| 11 | DNC Scrub Documentation | CRITICAL | If doing ANY outbound calls |
| 12 | Lead Provider Agreement | CRITICAL (if buying leads) | TCPA indemnification |
| 13 | Website Terms of Use | MEDIUM | Website legal protection |
| 14 | Non-Disclosure Agreement | MEDIUM | Employee confidentiality |
| 15 | Subcontractor/Interline Agreement | MEDIUM | If using other carriers |
| 16 | Incident/Accident Report Form | MEDIUM | Safety documentation |
| 17 | Data Breach Response Plan | MEDIUM | State law requirements |

---

## WHAT WAS DONE WELL

- Comprehensive tariff with 18+ regulatory citations
- Prior regulatory audit fixed 9 gaps
- Proper valuation options in BOL (FVP + Released Value with signatures)
- 9-month claims deadline properly stated
- 120-day resolution properly stated
- Arbitration disclosure present (Section 9 of BOL Terms)
- Physical Survey/Weight Waiver correctly cites 49 CFR Part 375
- Extraordinary Value Inventory properly implements $100/lb threshold
- Binding vs. Non-binding payment rules in BOL (110% cap mentioned in payment terms)
- Rebranding was thorough (zero traces of old company)
- Delivery schedule by shipment size clearly presented
- Storage contract has 12 well-drafted terms
- SIT conversion notice updated per 49 CFR 375.609
- Virtual/video survey provision added per 2023 FMCSA amendment
- Required consumer publications listed in tariff Item 1
- Cancellation policy with graduated refund schedule

---

## PRIORITY ACTION PLAN

### This Week:
1. Add weight field + inventory reference + "Your Rights" acknowledgment to Bill of Lading
2. Add valuation explanation + 110% rule + expiration date to Written Estimate
3. Remove CVV collection from Credit Card Authorization
4. Fix "nonrefundable" language in Credit Card Authorization

### Within 14 Days:
5. Create Customer Claims Form
6. Clarify admin fee and bulky article pricing
7. Add waiver warning to BINGO sheet
8. Add limits to Transfer of Responsibility form
9. Add late delivery remedy to Long Distance Form

### Within 30 Days:
10. Create Employee Handbook + Drug/Alcohol Policy + Safety Program
11. Create Privacy Policy
12. Set up TCPA consent system (if doing outbound marketing)
13. Fix storage contract (rate increase notice, dispute resolution)
14. Create remaining missing documents (see list above)

---

*This report was generated as part of a comprehensive legal audit by the DOT Legal Adviser AI system.*
*It is for informational purposes and should be reviewed by a licensed attorney.*

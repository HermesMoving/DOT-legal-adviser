# PAYMENTS & FINANCIAL COMPLIANCE -- COMPREHENSIVE RESEARCH REPORT
## Prepared for PF-AGENT | Super Ivan LLC | Miami, FL
## Date: 2026-03-30

**Company:** Super Ivan LLC
**USDOT:** 4384551 | **MC:** MC-1719325
**Base:** 221 SW 12th St Apt 1521, Miami, FL 33130
**Operations:** Interstate household goods moves, FL origin, delivering to all 50 states

---

# TABLE OF CONTENTS

1. [Payment Collection Law for Movers (49 CFR Part 375 Subpart G)](#1-payment-collection-law-for-movers)
2. [Credit Card Processing Compliance (PCI-DSS)](#2-credit-card-processing-compliance)
3. [Sales Tax on Moving Services -- State-by-State](#3-sales-tax-on-moving-services)
4. [Debt Collection for Movers](#4-debt-collection-for-movers)

---

# 1. PAYMENT COLLECTION LAW FOR MOVERS

## 1.1 Governing Law: 49 CFR Part 375 Subpart G (Sections 375.401-375.409)

The FMCSA's Household Goods regulations under 49 CFR Part 375 set the federal floor for payment rules on interstate moves. These rules are NON-NEGOTIABLE -- a carrier cannot contract around them, and any contract provision violating them is void as against public policy.

### Key Regulatory Sections:

| Section | Subject |
|---------|---------|
| 375.401 | Estimates -- written estimate requirements |
| 375.403 | Binding estimates |
| 375.405 | Non-binding estimates |
| 375.407 | Payment at delivery |
| 375.409 | Payment methods |

---

## 1.2 BINDING ESTIMATES -- Detailed Rules

**Regulatory Authority:** 49 CFR 375.403

### What Is a Binding Estimate?
A binding estimate is a written agreement that fixes the total cost of the move in advance. The carrier guarantees the price will not exceed the amount stated, regardless of actual weight or services.

### What EXACTLY Can You Collect at Delivery on a Binding Estimate?

**Rule: You may collect ONLY the amount of the binding estimate at delivery -- no more, no less.**

- The binding estimate amount is the TOTAL amount due
- If actual services cost LESS than the estimate, the customer still pays the binding estimate amount (unless the carrier voluntarily reduces it)
- If actual services cost MORE than the estimate, the carrier absorbs the difference
- The customer CANNOT be required to pay more than the binding estimate at delivery

### Exceptions -- When You CAN Collect More Than the Binding Estimate:

1. **Additional services requested by the customer AFTER the estimate was signed:** If the customer requests services not included in the original binding estimate (e.g., additional packing, shuttle service, stair carry), AND the customer signs a WRITTEN authorization for those additional services with the additional charges clearly stated, THEN you may collect for those additional services at delivery.

   - **49 CFR 375.403(a)(6):** The carrier must have the customer sign a written acknowledgment of the additional charges before performing the additional services.
   - The additional charges must be itemized separately from the binding estimate.

2. **Amended binding estimate:** A binding estimate can be amended if:
   - The customer requests additional services or there is a change in scope
   - A new written estimate is prepared and signed by the customer
   - The amendment occurs BEFORE the goods are loaded

### Deposits on Binding Estimates:

- A carrier MAY require a deposit on a binding estimate
- The deposit amount must be disclosed in the estimate
- The deposit is applied to the binding estimate total
- There is no federal cap on deposit amount, but reasonableness applies
- Common industry practice: 10-25% of the estimate or a flat fee ($100-$500)
- The deposit terms (refundable vs. non-refundable, cancellation policy) MUST be clearly stated

### Binding Estimate Expiration:

- A binding estimate SHOULD have an expiration date (e.g., 30-60 days)
- After expiration, the carrier can issue a new estimate
- **AUDIT NOTE:** SuperIvan's Written Estimate currently lacks an expiration date field -- flagged as Issue #8 in the audit report

---

## 1.3 NON-BINDING ESTIMATES -- The 110% Rule in Detail

**Regulatory Authority:** 49 CFR 375.405 and 375.407

### What Is a Non-Binding Estimate?
A non-binding estimate is an approximation of the total cost. The actual charges are determined by the actual weight of the shipment and actual services performed. The estimate is NOT a price guarantee.

### The 110% Rule -- Precisely Defined:

**At delivery, the carrier may require payment of no more than the ORIGINAL ESTIMATE AMOUNT PLUS 10 PERCENT (110% of the estimate).**

#### What Is Included in the 110% Calculation?

The 110% cap applies to the **total charges shown on the non-binding estimate**, which includes:

1. **Transportation charges** (based on weight and distance)
2. **Accessorial service charges that were included in the estimate** (packing, unpacking, stair carry, long carry, shuttle, appliance servicing, etc.)
3. **Valuation charges** (if Full Value Protection was selected and priced in the estimate)

#### What About Accessorial Charges NOT in the Original Estimate?

This is a critical distinction:

- **Accessorial charges that WERE listed in the original estimate:** Included in the 110% calculation base
- **Accessorial charges for services requested by the customer AFTER the estimate:** These may be added, but the customer must sign a written authorization. The 110% rule applies to the ORIGINAL estimate amount -- the additional authorized services are collected separately at delivery
- **Accessorial charges the carrier unilaterally adds:** PROHIBITED. You cannot add charges the customer did not authorize in writing

#### Is the 110% Pre-Tax or Post-Tax?

The 110% rule under federal law applies to the **carrier's charges before any state or local sales tax**. Sales tax is a separate governmental obligation and is calculated on top of the carrier's charges. Therefore:

- Calculate 110% of the original estimate amount
- Then add applicable sales tax to the 110% amount (if the destination state taxes moving services)
- The customer pays the 110% + tax at delivery

#### Specific Example:

```
Non-binding estimate total:                    $5,000.00
110% of estimate:                              $5,500.00
Actual charges (after weighing):               $6,200.00

Amount collectible at delivery:                $5,500.00
Sales tax (if applicable, e.g., 6.5%):        $  357.50
Total due at delivery:                         $5,857.50
Balance remaining ($6,200 - $5,500):           $  700.00
  -- Customer has 30 days to pay the $700 balance
  -- Carrier MUST deliver at the $5,500 + tax amount
  -- Carrier CANNOT hold goods for the $700 balance
```

### The 30-Day Balance Rule:

**49 CFR 375.407(b):** After delivery, the customer has **30 calendar days** to pay any remaining balance above the 110% amount.

- The carrier must provide the customer with a written statement of the balance due
- The carrier must include the basis for the charges (weight tickets, services performed)
- The carrier cannot charge interest during the 30-day period (unless specifically agreed in the contract AND permitted by applicable state law)
- After 30 days, the carrier may pursue collection remedies

### Deposits on Non-Binding Estimates:

- Deposits are permitted
- Deposits are applied toward the final charges
- The 110% limit at delivery is calculated BEFORE applying the deposit
- Example: Estimate = $5,000, Deposit paid = $500, 110% = $5,500, Due at delivery = $5,500 - $500 = $5,000

---

## 1.4 DEPOSIT RULES -- Federal and Florida

### Federal Rules (Interstate Moves):

There is **no specific federal regulation** under 49 CFR Part 375 that caps the deposit amount for household goods moves. However:

- The deposit amount must be **clearly disclosed** in the written estimate (49 CFR 375.401)
- The deposit terms (refundability, cancellation) must be stated
- The deposit must be applied to the total charges
- Deposits cannot be described as "non-refundable" if cancellation rights exist (see audit Issue #7 re: SuperIvan's credit card form)

### Florida State Rules (Intrastate or FL-specific):

- Florida Statute 507.04 governs intrastate movers
- Florida does not set a specific cap on deposits for movers
- However, under Florida's Deceptive and Unfair Trade Practices Act (FDUTPA, Fla. Stat. 501.204), excessively large deposits that effectively force the consumer into the transaction could be challenged as unfair
- Industry standard: 10-25% of estimate, or flat $100-$500

### Best Practice for SuperIvan:

- Deposit: 10-20% of estimated charges, or flat $200-$500
- Clearly state in estimate: deposit amount, when it's charged, refund policy, how it applies to final charges
- Graduated cancellation: Full refund if cancelled 7+ days before move, 50% if 3-7 days, forfeited if less than 72 hours (check your existing cancellation policy for consistency)

---

## 1.5 REQUIRED PAYMENT METHODS AT DELIVERY

**Regulatory Authority:** 49 CFR 375.407(a)

### What You MUST Accept:

The regulation requires that at the time of delivery, the carrier must accept **at least one** of the following forms of payment:

1. Cash
2. Certified check
3. Money order
4. Cashier's check
5. **One** form of credit or debit card

**Key Point:** The carrier is NOT required to accept ALL of these -- but must accept at least one form of payment other than cash, AND must inform the customer in advance (on the estimate and BOL) which forms of payment are accepted at delivery.

### What You Disclosed in the Estimate Matters:

- 49 CFR 375.401(b)(14): The written estimate must list the forms of payment the carrier will accept at delivery
- If you listed "Visa, MasterCard, cash, money order" on the estimate, you MUST accept those at delivery
- You cannot change accepted payment methods between estimate and delivery without notifying the customer in writing

### Personal Checks:

- Carriers are NOT required to accept personal checks
- If you choose to accept them, you may require them to be from a local bank, or you may set a waiting period for clearance
- Most carriers decline personal checks due to bounce risk

---

## 1.6 CASH-ONLY POLICIES -- Legal Analysis

### Are Cash-Only Policies Legal for Interstate Movers?

**NO.** A cash-only policy violates 49 CFR 375.407(a).

The regulation explicitly requires that the carrier offer **at least one non-cash payment method** at delivery. A carrier that only accepts cash is in violation of FMCSA regulations.

### Consequences of Cash-Only Policy:

- FMCSA enforcement action
- Fines (civil penalties up to $11,904 per violation as of 2025, adjusted for inflation)
- Operating authority suspension or revocation in extreme cases
- Consumer complaints and state AG action
- Reputational damage (FMCSA publishes complaint data)

### Cash Preference Policies:

- You CAN offer a **discount for cash payment** (common: 2-3% discount)
- You CANNOT charge a **surcharge** for using a credit card in many states (see Section 1.8 below)
- The distinction between "discount for cash" and "surcharge for credit" is legally significant

---

## 1.7 CREDIT CARD DECLINE AT DELIVERY

### What Happens if the Customer's Credit Card Declines at Delivery?

This is a common real-world problem. Here is the legally compliant procedure:

1. **Attempt the transaction again** (card networks allow retries; the first decline may be a processing error)
2. **Try a different card** if the customer has one
3. **Accept an alternative payment method** that you listed on the estimate (cash, money order, certified check)
4. **If NO form of payment works:**
   - You MUST still deliver the goods if the customer tenders payment in ANY form you are required to accept
   - If the customer cannot pay AT ALL, the carrier may:
     - Place goods in storage at carrier's warehouse (SIT -- Storage in Transit) per 49 CFR 375.501
     - Notify the customer in writing of the storage and charges
     - Provide the customer a reasonable opportunity to pay and take delivery
   - The carrier CANNOT simply drive away with the goods and charge storage without following proper SIT procedures

5. **What you CANNOT do:**
   - Refuse to unload because of a declined card if the customer offers another accepted method
   - Hold goods hostage while demanding a specific payment form not listed on the estimate
   - Add a convenience fee for accepting an alternative payment method

### Practical Recommendation for SuperIvan:

- Collect payment (or confirm card authorization) BEFORE the truck arrives at destination
- For large moves, run a pre-authorization on the card 24-48 hours before delivery
- Have the customer confirm payment method 24 hours before delivery
- Train crew to call dispatch immediately if payment issues arise at delivery -- never make unilateral decisions

---

## 1.8 CREDIT CARD SURCHARGES -- State-by-State Analysis

### Federal Law:

There is no federal law prohibiting credit card surcharges. The Durbin Amendment (part of Dodd-Frank) regulates debit card interchange fees but does not address surcharges.

### Card Network Rules (Visa/Mastercard):

As of January 2024, Visa and Mastercard permit surcharges up to 3% (Visa) or 4% (Mastercard) of the transaction amount, EXCEPT in states where surcharges are prohibited by law. The surcharge:
- Must be disclosed to the customer before the transaction
- Must appear as a separate line item on the receipt
- Cannot exceed the merchant's actual cost of card acceptance (interchange + processing fees)
- Cannot be applied to debit cards (only credit cards)

### States Where Credit Card Surcharges Are PROHIBITED or RESTRICTED:

**As of early 2026, the following states have laws or active enforcement against credit card surcharges:**

| State | Status | Citation | Notes |
|-------|--------|----------|-------|
| Connecticut | PROHIBITED | Conn. Gen. Stat. 42-133ff | No surcharges allowed |
| Massachusetts | PROHIBITED | Mass. Gen. Laws ch. 140D, 28A | No surcharges allowed |
| Puerto Rico | PROHIBITED | P.R. Laws Ann. tit. 10, 4060 | Territory, not state |

**States Where Laws Were Struck Down or Are No Longer Enforced:**

Several states previously had surcharge bans that were struck down as unconstitutional under the First Amendment (following the U.S. Supreme Court's 2017 decision in *Expressions Hair Design v. Schneiderman*, 581 U.S. 37):

| State | Former Ban Status | Current Status |
|-------|-------------------|----------------|
| California | Had ban (Cal. Civ. Code 1748.1) | Effectively unenforceable after *Italian Colors Rest. v. Harris* (9th Cir. 2019); surcharges now permitted with disclosure |
| New York | Had ban (N.Y. Gen. Bus. Law 518) | Struck down; surcharges permitted with disclosure |
| Florida | Had ban (Fla. Stat. 501.0117) | Struck down in *Dana's R.R. Supply v. AG of FL* (11th Cir. 2015); surcharges permitted with disclosure |
| Texas | Had ban (Tex. Fin. Code 339.001) | Struck down in *Rowell v. Pettijohn* (5th Cir. 2016); surcharges permitted with disclosure |
| Kansas | Had ban | No longer enforced |
| Oklahoma | Had ban | Repealed |
| Colorado | Had ban (CRS 5-2-212) | Repealed effective 2024 |
| Maine | Had ban | Struck down |

### SuperIvan-Specific Analysis (FL-based, delivering to all states):

**Current practice per audit:** SuperIvan charges a **4% credit card surcharge** (flagged as audit Issue #19).

**Issues:**

1. **4% may exceed Visa's cap:** Visa limits surcharges to 3% or the merchant's actual cost, whichever is less. If SuperIvan's processing cost is less than 4%, the 4% surcharge violates Visa's rules.

2. **Connecticut and Massachusetts:** If SuperIvan delivers to these states and charges the surcharge, it violates state law. Even though the contract is signed in Florida, the surcharge is imposed on a transaction that may be considered to occur at the delivery location.

3. **Disclosure requirements:** In all states permitting surcharges, the surcharge must be:
   - Disclosed at the point of entry (on the estimate/website)
   - Disclosed again at the point of sale (on the invoice)
   - Listed as a separate line item

**Recommendation:**
- Reduce surcharge to 3% maximum (Visa cap)
- Disclose the surcharge prominently on the estimate, BOL, and invoice
- Do NOT apply the surcharge to deliveries in Connecticut or Massachusetts
- Consider offering a "cash discount" instead of a "credit card surcharge" -- economically identical but legally safer in more jurisdictions
- NEVER apply surcharges to debit card transactions (prohibited by card network rules and Durbin Amendment)

---

# 2. CREDIT CARD PROCESSING COMPLIANCE (PCI-DSS)

## 2.1 Overview of PCI-DSS

The **Payment Card Industry Data Security Standard (PCI-DSS)** is a set of security requirements established by the PCI Security Standards Council (founded by Visa, Mastercard, American Express, Discover, and JCB). It applies to ALL entities that store, process, or transmit cardholder data.

**Current Version:** PCI-DSS v4.0.1 (effective March 2025, with some requirements having extended compliance dates through March 2025)

PCI-DSS is NOT a law -- it is a contractual obligation embedded in the merchant agreement between SuperIvan and its payment processor/acquiring bank. However, violation can result in:
- Fines from card brands ($5,000 to $100,000 per month of non-compliance)
- Increased processing fees
- Loss of ability to accept credit cards
- Liability for fraud losses in the event of a data breach
- State data breach notification obligations

---

## 2.2 SUPERIVAN's CRITICAL PCI VIOLATION

**From the Audit Report (Issue #6):** SuperIvan's Credit Card Authorization Form collects copies of the card front/back AND the CVV number on paper.

### Why This Is a MAJOR Violation:

**PCI-DSS Requirement 3.3.2:** Sensitive authentication data (SAD) must NOT be stored after authorization, even if encrypted. Sensitive authentication data includes:

| Data Element | Can You Store It? | SuperIvan Stores It? |
|-------------|-------------------|---------------------|
| Full card number (PAN) | Yes, if encrypted and masked | YES -- on paper (VIOLATION) |
| Cardholder name | Yes | Yes |
| Expiration date | Yes, if protected | Yes |
| Service code | Yes, if protected | Unknown |
| CVV/CVC/CVV2 | **ABSOLUTELY NOT -- NEVER** | **YES (CRITICAL VIOLATION)** |
| PIN / PIN block | **ABSOLUTELY NOT -- NEVER** | No |
| Full magnetic stripe data | **ABSOLUTELY NOT -- NEVER** | Via card copy (VIOLATION) |

**Storing CVV is the single most serious PCI-DSS violation a merchant can commit.** It is explicitly and categorically prohibited under all circumstances -- not encrypted, not on paper, not in a locked safe. NEVER.

**Copying the card front and back** captures the full PAN (front) and CVV (back) and potentially the magnetic stripe data (if a high-quality copy). This is a triple violation.

---

## 2.3 What Data Can You Store vs. Cannot Store

### CAN Store (with proper protection):

| Data | Storage Conditions |
|------|-------------------|
| Truncated PAN (first 6 / last 4 digits) | Can store in plaintext |
| Full PAN | Must be encrypted (AES-256 or equivalent), masked when displayed |
| Cardholder name | Protect from unauthorized access |
| Expiration date | Protect from unauthorized access |
| Transaction records | Normal business records retention |

### CANNOT Store (Under Any Circumstances, Post-Authorization):

| Data | Rule |
|------|------|
| CVV / CVC / CVV2 | NEVER store, period |
| PIN / PIN block | NEVER store |
| Full magnetic stripe / chip data | NEVER store |
| Card images (front or back) | NEVER store (contains PAN + CVV) |

---

## 2.4 SAQ Type for SuperIvan

The PCI-DSS Self-Assessment Questionnaire (SAQ) comes in several types depending on how the merchant handles cardholder data:

| SAQ Type | Description | Applies to SuperIvan? |
|----------|-------------|----------------------|
| SAQ A | Card-not-present, all processing outsourced | Only if using fully outsourced payment page |
| SAQ A-EP | E-commerce with partial outsourcing | If website redirects to processor |
| SAQ B | Imprint machines or standalone dial-out terminals only | No |
| SAQ B-IP | Standalone IP-connected terminals (no electronic storage) | If using only terminals |
| SAQ C | Payment application connected to internet | If using POS software |
| SAQ C-VT | Virtual terminal (manual key entry via web) | If manually entering cards into processor's web portal |
| SAQ D | Everyone else / storing cardholder data | **CURRENT -- because SuperIvan stores card data on paper** |

**Current State:** Because SuperIvan collects and stores card numbers and CVV on paper forms, they fall under **SAQ D** (the most burdensome assessment with 300+ requirements).

**Target State:** If SuperIvan eliminates all card data storage and uses only a PCI-compliant payment processor with a hosted payment page or virtual terminal, they can qualify for **SAQ A** or **SAQ C-VT** (the simplest assessments with 22-80 requirements).

### How to Move from SAQ D to SAQ A or C-VT:

1. **Immediately stop collecting card data on paper forms** -- no more CVV, no more card copies
2. **Choose a PCI-compliant payment processor** with a hosted payment solution:
   - Square
   - Stripe
   - PayPal / Braintree
   - Authorize.Net (with hosted payment page)
   - Clover
   - Industry-specific: MoverBase, Supermove, SmartMoving (moving CRM with integrated payments)
3. **Use virtual terminal** for phone payments -- the driver/dispatcher enters the card into the processor's web-based portal, NOT into a paper form
4. **For in-person payments at delivery:** Use a mobile card reader (Square Reader, Stripe Terminal, Clover Go) that encrypts data at the point of swipe/dip/tap
5. **Destroy all existing paper forms** that contain card data -- shred them
6. **Complete the appropriate SAQ annually** and submit to your acquiring bank

---

## 2.5 Chargeback Procedures for Movers

### What Is a Chargeback?

A chargeback occurs when a cardholder disputes a charge with their card-issuing bank, and the bank reverses the transaction, pulling the funds back from the merchant.

### Chargeback Process Flow:

```
1. Customer contacts their bank to dispute charge
2. Issuing bank files chargeback with card network
3. Card network routes to acquiring bank (SuperIvan's processor)
4. Acquiring bank debits SuperIvan's account and notifies SuperIvan
5. SuperIvan has 7-30 days (varies by processor) to respond with evidence
6. If SuperIvan responds ("representment"), evidence is reviewed
7. Decision: chargeback upheld (customer wins) or reversed (merchant wins)
8. If merchant loses, can pursue pre-arbitration or arbitration (additional fees)
```

### How to Fight Chargebacks -- Evidence for Movers:

For each chargeback, SuperIvan must provide "compelling evidence." For a moving company, this includes:

**For "Service Not Rendered" disputes:**
- Signed Bill of Lading (proof of pickup)
- Signed Delivery Receipt (proof of delivery)
- GPS/tracking data showing truck at delivery location
- Photos of delivery
- Communication logs (texts, emails confirming delivery)

**For "Not as Described / Quality" disputes:**
- Signed inventory (condition at pickup)
- Delivery acceptance form
- Claims process documentation (show the customer has a remedy through the claims process, not chargeback)
- Tariff provisions

**For "Unauthorized Transaction" disputes:**
- Signed Credit Card Authorization form
- Signed estimate with customer's identifying information
- Communication logs proving the cardholder authorized the transaction
- Matching billing/shipping addresses

**For "Duplicate Charge" disputes:**
- Transaction records showing only one charge
- Invoices showing different charges are for different services

### Chargeback Reason Codes Relevant to Movers:

**Visa Reason Codes:**
| Code | Description | Common Mover Scenario |
|------|-------------|----------------------|
| 13.1 | Merchandise/Services Not Received | Customer claims move didn't happen |
| 13.3 | Not as Described | Customer claims services didn't match agreement |
| 13.6 | Credit Not Processed | Customer claims refund was promised but not issued |
| 10.4 | Other Fraud -- Card Absent Environment | Unauthorized phone/online payment |
| 13.7 | Cancelled Merchandise/Services | Customer cancelled but was still charged |

**Mastercard Reason Codes:**
| Code | Description | Common Mover Scenario |
|------|-------------|----------------------|
| 4853 | Cardholder Dispute -- Goods/Services | Services not as described/not received |
| 4860 | Credit Not Processed | Refund not issued |
| 4863 | Cardholder Does Not Recognize | Unauthorized transaction |
| 4837 | No Cardholder Authorization | Transaction not authorized |

### Average Chargeback Rates in Moving Industry:

The moving industry has one of the **highest chargeback rates** of any industry, estimated at:

- **Industry average chargeback rate:** 0.5-1.0% of transactions (general merchant average is 0.6%)
- **Rogue movers:** 3-5%+ (these are the companies that lose processing ability)
- **Acceptable threshold:** Card networks flag merchants with chargeback rates above 1% (Visa) or 1.5% (Mastercard) of transactions

**Why movers have high chargebacks:**
1. Large transaction amounts ($2,000-$15,000+) -- customers scrutinize large charges
2. Emotional transactions -- customers upset about damages/delays
3. "Buyer's remorse" after seeing final bill on weight-based moves
4. Customers using chargebacks instead of the claims process
5. Rogue movers who overcharge, creating industry-wide distrust
6. Card-not-present transactions (phone authorizations)

### How to Reduce Chargebacks:

1. **Get everything signed** -- estimate, BOL, delivery receipt, CC authorization
2. **Communicate proactively** -- confirm charges before delivery, explain any differences from estimate
3. **Process refunds quickly** when owed -- a refund is cheaper than a chargeback
4. **Use clear billing descriptors** -- "SUPERIVAN LLC MOVING" not "SI LOGISTICS" on the card statement
5. **Send receipts immediately** after processing payment
6. **Direct customers to claims process** for damage/loss disputes
7. **Keep detailed records** -- you need them for representment
8. **Use 3D Secure (3DS)** for online/phone payments -- shifts liability to issuing bank for fraud

---

## 2.6 Penalties for PCI Non-Compliance

| Consequence | Details |
|-------------|---------|
| Monthly fines | $5,000 - $100,000/month until compliant |
| Increased processing fees | Processor may add 1-2% to transaction fees |
| Loss of card acceptance | Processor terminates merchant account |
| Breach liability | Merchant pays for all fraud losses + forensic investigation ($50,000-$500,000+) |
| Brand damage | MATCH/TMF listing (industry blacklist for terminated merchants) |
| State AG action | If breach occurs due to non-compliance, state data breach laws apply |
| Lawsuits | Class action from affected cardholders |

---

## 2.7 Recommended Payment Processing Solutions for Movers

| Solution | Type | Monthly Cost | Per-Transaction | PCI Level | Notes |
|----------|------|-------------|-----------------|-----------|-------|
| Square | Mobile + online | $0 | 2.6% + $0.10 (in-person), 3.5% + $0.15 (keyed) | SAQ A | Easy setup, mobile readers for delivery |
| Stripe | Online + virtual terminal | $0 | 2.9% + $0.30 (online), 2.7% + $0.05 (in-person) | SAQ A | Developer-friendly, good for CRM integration |
| Authorize.Net | Gateway + virtual terminal | $25 | 2.9% + $0.30 | SAQ A-EP or C-VT | Industry standard, works with many processors |
| Clover Go | Mobile POS | $0-$15 | 2.3-2.6% + $0.10 | SAQ B-IP | Good mobile reader for delivery |
| MoverBase | Moving CRM with payments | $99-$299 | Varies | SAQ A | Built for movers, integrated with dispatch |
| Supermove | Moving CRM with payments | $149-$499 | Varies | SAQ A | Built for movers, all-in-one |
| SmartMoving | Moving CRM with payments | $299+ | Varies | SAQ A | Enterprise-grade, built for movers |

**Recommendation for SuperIvan:**
- **Immediate:** Get Square or Clover Go readers for delivery crews
- **Short-term:** Integrate Stripe or Authorize.Net with your CRM for phone/online payments
- **Ideal:** Adopt a moving-specific CRM (MoverBase, Supermove, or SmartMoving) with integrated PCI-compliant payments

---

# 3. SALES TAX ON MOVING SERVICES -- STATE-BY-STATE

## 3.1 Overview

Moving services (household goods transportation) are taxable in some states and exempt in others. The taxability depends on whether the state classifies moving as a "service" (often exempt) or a "sale of tangible personal property" or "taxable service" (taxable).

For an interstate mover like SuperIvan (FL pickup, delivery to all states), the question of which state's tax applies is critical.

## 3.2 General Rule for Interstate Moves:

- **Origin state (FL):** Florida does not tax moving services (see below)
- **Destination state:** If the destination state taxes moving services, SuperIvan may be required to collect and remit sales tax in that state IF SuperIvan has **nexus** in that state

## 3.3 Complete State-by-State Taxability Chart

**Legend:**
- **TAXABLE** = Moving/transportation services are subject to sales tax
- **EXEMPT** = Moving services are not subject to sales tax
- **PARTIAL** = Some aspects taxable (e.g., packing materials but not labor)
- **CONDITIONAL** = Taxable under certain conditions

| State | Moving Services Taxable? | State Tax Rate | Notes |
|-------|------------------------|---------------|-------|
| Alabama | EXEMPT | 4.0% | Transportation services generally exempt |
| Alaska | NO STATE TAX | 0% | No state sales tax; some localities tax services |
| Arizona | TAXABLE | 5.6% | "Transporting for hire" is taxable (ARS 42-5071) |
| Arkansas | EXEMPT | 6.5% | Transportation services not enumerated |
| California | PARTIAL | 7.25% | Labor exempt; packing materials taxable if separately stated |
| Colorado | EXEMPT | 2.9% | Services generally exempt unless enumerated |
| Connecticut | TAXABLE | 6.35% | "Moving services" explicitly taxable (CGS 12-407(a)(37)(I)) |
| Delaware | NO STATE TAX | 0% | No sales tax |
| Florida | EXEMPT | 6.0% | Moving/transportation services not taxable; packing materials may be taxable if sold separately |
| Georgia | EXEMPT | 4.0% | Transportation services generally exempt |
| Hawaii | TAXABLE | 4.0% | GET applies to all services (HRS 237) |
| Idaho | EXEMPT | 6.0% | Services generally not taxable |
| Illinois | EXEMPT | 6.25% | Moving services not enumerated as taxable |
| Indiana | EXEMPT | 7.0% | Transportation of household goods exempt |
| Iowa | TAXABLE | 6.0% | "Transportation service" definitions may include moving |
| Kansas | EXEMPT | 6.5% | Interstate transportation services exempt |
| Kentucky | EXEMPT | 6.0% | Services generally not taxable (changing -- see notes) |
| Louisiana | EXEMPT | 4.45% | Transportation services generally exempt |
| Maine | EXEMPT | 5.5% | Moving services not enumerated |
| Maryland | EXEMPT | 6.0% | Services generally exempt |
| Massachusetts | EXEMPT | 6.25% | Transportation services exempt |
| Michigan | EXEMPT | 6.0% | Services generally not taxable |
| Minnesota | TAXABLE | 6.875% | "Freight and delivery charges" taxable when part of taxable sale |
| Mississippi | TAXABLE | 7.0% | All services taxable unless specifically exempt |
| Missouri | EXEMPT | 4.225% | Transportation services generally exempt |
| Montana | NO STATE TAX | 0% | No sales tax |
| Nebraska | TAXABLE | 5.5% | "Freight or delivery charges" taxable when part of sale |
| Nevada | EXEMPT | 6.85% | Transportation services not enumerated |
| New Hampshire | NO STATE TAX | 0% | No sales tax |
| New Jersey | TAXABLE | 6.625% | "Moving and storage services" explicitly taxable (NJSA 54:32B-3(b)(3)) |
| New Mexico | TAXABLE | 5.0% | Gross receipts tax applies to most services |
| New York | TAXABLE | 4.0% | "Moving and storage" taxable (NYTL 1105(c)(6)) |
| North Carolina | EXEMPT | 4.75% | Moving services not enumerated |
| North Dakota | EXEMPT | 5.0% | Transportation services generally exempt |
| Ohio | TAXABLE | 5.75% | "Moving service" is a taxable service (ORC 5739.01(B)(3)(k)) |
| Oklahoma | EXEMPT | 4.5% | Services generally not taxable |
| Oregon | NO STATE TAX | 0% | No sales tax |
| Pennsylvania | TAXABLE | 6.0% | "Moving services" taxable (72 PS 7201(m)(14); 7204(59)) |
| Rhode Island | EXEMPT | 7.0% | Transportation services not specifically taxable |
| South Carolina | EXEMPT | 6.0% | Moving services not enumerated |
| South Dakota | TAXABLE | 4.2% | All services taxable unless specifically exempt |
| Tennessee | EXEMPT | 7.0% | Services generally not taxable (but packing materials taxable) |
| Texas | TAXABLE | 6.25% | "Motor freight transportation" taxable (Tex. Tax Code 151.0515, 151.058) |
| Utah | EXEMPT | 6.1% | Moving services not enumerated |
| Vermont | EXEMPT | 6.0% | Services generally not taxable |
| Virginia | EXEMPT | 5.3% | Moving services not enumerated |
| Washington | TAXABLE | 6.5% | "Moving household goods" taxable under B&O tax and retail sales tax |
| West Virginia | TAXABLE | 6.0% | Most services taxable (WVC 11-15-8) |
| Wisconsin | EXEMPT | 5.0% | Transportation services generally exempt |
| Wyoming | EXEMPT | 4.0% | Services generally not taxable |
| District of Columbia | TAXABLE | 6.0% | Moving services taxable |

### Important Caveats:

1. **Local taxes:** Many states have local/county/city sales taxes ON TOP of the state rate. Always check the specific destination locality.
2. **Packing materials vs. labor:** In several "exempt" states, the LABOR for moving is exempt but PACKING MATERIALS (boxes, tape, bubble wrap) sold separately may be taxable as tangible personal property.
3. **Bundled vs. unbundled:** If packing materials are bundled into the moving service price, the entire charge may be exempt. If separately stated, materials alone may be taxable.
4. **Rate changes:** Sales tax rates and taxability change frequently. Verify current rates before collecting.

---

## 3.4 Florida-Specific Rules

**Florida Statute 212 (Sales and Use Tax)**

- **Moving services:** NOT TAXABLE. Florida does not impose sales tax on charges for moving household goods.
- **Packing materials sold separately:** MAY be taxable as sale of tangible personal property if sold as a separate transaction (not bundled into the moving service).
- **Storage services:** Florida imposes sales tax on **rental of real property** (Fla. Stat. 212.031), which INCLUDES storage/warehousing. If SuperIvan charges for Storage-in-Transit (SIT) or warehouse storage, those charges ARE taxable in Florida at 5.5% (reduced rate for commercial real property rentals). **This is a frequently missed item.**
- **Florida discretionary sales surtax:** Individual counties add 0.5-2.5% surtax. Check the specific county.

---

## 3.5 Nexus Rules for an Interstate Mover

### What Creates Nexus?

**Nexus** is the minimum connection between a business and a state that allows the state to require the business to collect sales tax.

| Nexus Type | What Creates It | Applies to SuperIvan? |
|-----------|----------------|----------------------|
| Physical presence | Office, warehouse, employees in state | Only in FL (home base) |
| Employee presence | Employees regularly working in state | Possibly -- drivers deliver in other states |
| Economic nexus | Revenue or transaction thresholds | Varies by state (typically $100K revenue or 200 transactions) |
| Click-through nexus | Online referrals | Generally N/A for movers |

### The Driver/Truck Problem:

When a SuperIvan truck and crew deliver to another state, does that create physical nexus?

**The answer is nuanced:**

- **Most states:** A truck passing through or making occasional deliveries does NOT create nexus for a common carrier/motor carrier due to federal preemption under the **Interstate Commerce Commission Termination Act of 1995 (ICCTA)** and the **Motor Carrier Act**
- **49 USC 14505:** States cannot impose taxes on motor carriers solely based on the carrier passing through the state to deliver goods
- **However:** If SuperIvan has a pattern of regular, frequent deliveries to a state (e.g., weekly deliveries to NY), some states may argue this constitutes sufficient presence
- **Economic nexus:** If SuperIvan generates more than $100K in revenue (or 200+ transactions) in a state where moving is taxable, economic nexus likely applies regardless of physical presence

### Practical Approach for SuperIvan:

1. **Florida:** No moving services tax to collect (but track storage charges for FL sales tax)
2. **States where you deliver regularly AND moving is taxable:** Register for sales tax and collect (likely NY, NJ, CT, TX, PA if significant volume)
3. **States where you deliver occasionally:** Monitor revenue/transaction thresholds; register if exceeded
4. **All states:** Keep records of deliveries by state and revenue by state to track nexus thresholds

---

## 3.6 How to Handle Sales Tax on Interstate Moves (FL Pickup to Taxable State Delivery)

### General Rule:

For an interstate move from FL (exempt) to a taxable state, the tax treatment depends on:
1. Whether the destination state taxes moving services
2. Whether SuperIvan has nexus in the destination state
3. How the destination state defines the "location" of the sale

### Example: FL to NY Move

- **NY Tax Code 1105(c)(6):** Moving services delivered in NY are subject to NY sales tax
- **Rate:** 4% state + local (NYC: 4.5% city + 0.375% MCTD = 8.875% total)
- **If SuperIvan has nexus in NY:** Must register, collect, and remit NY sales tax
- **If SuperIvan does NOT have nexus in NY:** Not required to collect (but customer may owe use tax)

### Step-by-Step Process When You Must Collect:

1. Determine the destination state
2. Check if moving services are taxable there (use chart above)
3. Check if you have nexus (physical or economic)
4. If yes to both: register for sales tax in that state (before collecting!)
5. Calculate tax based on destination state and locality rates
6. Collect tax from customer
7. Remit to the state on the required schedule (monthly/quarterly/annually)
8. File sales tax returns in each state where registered

---

# 4. DEBT COLLECTION FOR MOVERS

## 4.1 When FDCPA Applies to Original Creditors (Movers)

### The Critical Distinction:

The **Fair Debt Collection Practices Act (FDCPA), 15 USC 1692 et seq.,** technically applies only to "debt collectors" -- entities that collect debts owed to ANOTHER creditor, or that acquired the debt for purposes of collection.

**SuperIvan, as the original creditor (the mover who performed the service), is generally NOT subject to FDCPA when collecting its own debts.** However:

### Exceptions -- When FDCPA DOES Apply to Original Creditors:

1. **Using a different name:** If SuperIvan uses a DBA or fictitious name to collect that would suggest a third party is involved, FDCPA may apply (15 USC 1692a(6))
2. **Hiring a collection agency:** The collection agency IS a debt collector under FDCPA
3. **Buying another company's debts:** If SuperIvan ever purchased debts of another mover to collect
4. **State laws:** Many states apply FDCPA-like rules to original creditors (see below)

### Best Practice:

**Follow FDCPA rules for ALL collections**, even internal ones. This is the safest approach because:
- Many states apply similar rules to original creditors
- FDCPA compliance is the industry standard
- Violating collection practices (even if technically permitted) leads to complaints, lawsuits, and bad reviews
- CFPB guidance increasingly expects original creditors to follow fair collection practices

---

## 4.2 Florida Debt Collection Laws

### Florida Consumer Collection Practices Act (FCCPA) -- Fla. Stat. 559.55-559.785

**This applies to SuperIvan as an ORIGINAL CREDITOR.** Unlike the federal FDCPA, the FCCPA applies to "any person" who collects consumer debts, including original creditors.

### FCCPA Prohibitions (Fla. Stat. 559.72):

No person shall:

1. **559.72(1):** Simulate a law enforcement officer or government representative
2. **559.72(2):** Use or threaten force or violence
3. **559.72(3):** Disclose debt information to employer (before judgment)
4. **559.72(4):** Disclose debt to unauthorized third parties
5. **559.72(5):** Disclose or threaten to disclose information affecting debtor's reputation if false
6. **559.72(6):** Use profane or abusive language
7. **559.72(7):** Claim, attempt, or threaten to enforce a debt when the person knows the debt is not legitimate
8. **559.72(8):** Use threats of arrest, seizure, or attachment without legal right
9. **559.72(9):** Communicate with debtor between 9 PM and 8 AM (NOTE: more restrictive than FDCPA's 9 PM - 8 AM)
10. **559.72(10):** Communicate so frequently as to constitute harassment
11. **559.72(11):** Communicate with debtor if debtor has notified that they are represented by attorney
12. **559.72(12):** Publish or post a "deadbeat list"
13. **559.72(13):** Use any communication that simulates legal or judicial process
14. **559.72(14):** Impersonate an attorney
15. **559.72(15):** Collect unauthorized charges
16. **559.72(16):** Disclose debt to person's employer before final judgment
17. **559.72(17):** Send communication designed to appear as if from a court or government agency
18. **559.72(18):** Communicate with debtor at their place of employment if employer objects

### FCCPA Penalties:

- **Actual damages**
- **Statutory damages** up to $1,000 per violation
- **Attorney's fees and costs** for the prevailing plaintiff
- **Punitive damages** if the violation is willful
- **Class action potential**

---

## 4.3 How to Collect a Balance After the 110% Rule Delivery

### The Scenario:

- Non-binding estimate: $5,000
- Actual charges: $6,200
- Collected at delivery: $5,500 (110% of estimate)
- Balance due: $700

### Step-by-Step Collection Process:

**Day 0 (Delivery Day):**
1. Deliver all goods
2. Collect 110% ($5,500)
3. Provide customer with:
   - Final invoice showing total actual charges ($6,200)
   - Weight tickets (if weight-based)
   - Itemization of all charges
   - Written notice: "Balance of $700 is due within 30 days"
   - Your contact info and payment methods for balance payment

**Days 1-25 (Grace Period):**
4. Send a reminder at day 15 (polite email or letter)
5. Accept payment by any method listed on your estimate
6. Do NOT add interest or fees during the 30-day period (unless your contract explicitly allows it AND state law permits)

**Day 30 (Due Date):**
7. If unpaid, send a formal demand letter:
   - Reference the move, estimate, BOL, and delivery receipt
   - State the exact amount owed
   - Provide 15 additional days to pay
   - State that failure to pay may result in collection action

**Day 45 (If Still Unpaid):**
8. Options:
   a. Send to collections (third-party agency)
   b. File in small claims court
   c. Write off the debt (cost-benefit analysis)
   d. Continue internal collection efforts

---

## 4.4 Sending to Collections -- Rules and Timing

### Can SuperIvan Send the Debt to a Collections Agency?

**Yes.** There is no law prohibiting a mover from assigning a consumer debt to a collection agency. However:

- The collection agency IS subject to FDCPA
- The collection agency must send a validation notice within 5 days of first contact (15 USC 1692g)
- SuperIvan remains liable if the agency violates the law on its behalf
- The agency typically takes 25-50% of the collected amount as commission

### When to Send to Collections:

**Recommended timeline:**
- Day 0: Delivery, balance notice
- Day 30: Balance due date
- Day 45: Formal demand letter
- Day 60: Second demand, final notice
- Day 75-90: Assign to collection agency OR file in small claims court

### Choosing a Collection Agency:

- Must be licensed in the state where the debtor resides
- Florida license: Fla. Stat. 559.553 requires registration with FL Office of Financial Regulation
- Verify they carry errors & omissions insurance
- Review their FDCPA compliance track record
- Moving-specific agencies exist (e.g., agencies that specialize in transportation/logistics)

---

## 4.5 Small Claims Court for Moving Company Debts

### Florida Small Claims Court:

| Element | Details |
|---------|---------|
| Jurisdiction limit | $8,000 (Fla. Stat. 34.01) |
| Filing fee | $55-$300 depending on amount |
| Where to file | County where debtor resides or where service was performed |
| Attorney required? | No (but permitted) |
| Pre-trial mediation | Required in FL small claims |
| Timeline | Typically 30-60 days from filing to hearing |

### Small Claims in Other States (Where Customer Lives):

If the customer lives in another state, SuperIvan typically must file in the customer's county of residence. This creates practical problems:

- SuperIvan must travel to the other state for court (or hire local counsel)
- Different states have different limits:

| State | Small Claims Limit | Notes |
|-------|-------------------|-------|
| New York | $5,000 ($10,000 in NYC) | Can file in county of contract performance |
| California | $10,000 | Businesses limited to $5,000 |
| Texas | $20,000 | Most generous limit |
| New Jersey | $5,000 ($3,000 for some special civil) | |
| Pennsylvania | $12,000 | |
| Illinois | $10,000 | |
| Georgia | $15,000 | |
| Massachusetts | $7,000 | |
| Connecticut | $5,000 | |
| Ohio | $6,000 | |

### Practical Considerations:

- For balances under $500, cost of filing + travel often exceeds the debt -- consider writing it off
- For balances $500-$2,000, evaluate cost-benefit of collection agency vs. small claims
- For balances over $2,000, small claims court is generally worthwhile
- **Consider including an arbitration clause** in the contract to avoid multi-state court issues
- **Consider including a venue/jurisdiction clause** designating Miami-Dade County, FL as the venue for disputes (enforceability varies by state and may be challenged under consumer protection laws)

---

## 4.6 Statute of Limitations for Debt Collection by State

The statute of limitations (SOL) determines how long a creditor has to FILE SUIT to collect a debt. After the SOL expires, the debt is still owed but cannot be enforced through the courts.

**For a moving company debt, the applicable SOL category is typically "written contract" (because the estimate/BOL is a written agreement).**

| State | Written Contract SOL | Oral Contract SOL | Notes |
|-------|---------------------|-------------------|-------|
| Alabama | 6 years | 6 years | |
| Alaska | 3 years | 3 years | |
| Arizona | 6 years | 3 years | |
| Arkansas | 5 years | 5 years | |
| California | 4 years | 2 years | |
| Colorado | 6 years | 6 years | |
| Connecticut | 6 years | 6 years | |
| Delaware | 3 years | 3 years | |
| Florida | 5 years | 4 years | Fla. Stat. 95.11 |
| Georgia | 6 years | 4 years | |
| Hawaii | 6 years | 6 years | |
| Idaho | 5 years | 4 years | |
| Illinois | 10 years | 5 years | |
| Indiana | 10 years | 6 years | |
| Iowa | 10 years | 5 years | |
| Kansas | 5 years | 3 years | |
| Kentucky | 15 years | 5 years | Longest in nation |
| Louisiana | 10 years | 10 years | |
| Maine | 6 years | 6 years | |
| Maryland | 3 years | 3 years | |
| Massachusetts | 6 years | 6 years | |
| Michigan | 6 years | 6 years | |
| Minnesota | 6 years | 6 years | |
| Mississippi | 3 years | 3 years | |
| Missouri | 10 years | 5 years | |
| Montana | 8 years | 5 years | |
| Nebraska | 5 years | 4 years | |
| Nevada | 6 years | 4 years | |
| New Hampshire | 3 years | 3 years | |
| New Jersey | 6 years | 6 years | |
| New Mexico | 6 years | 4 years | |
| New York | 6 years | 6 years | |
| North Carolina | 3 years | 3 years | |
| North Dakota | 6 years | 6 years | |
| Ohio | 8 years | 6 years | |
| Oklahoma | 5 years | 3 years | |
| Oregon | 6 years | 6 years | |
| Pennsylvania | 4 years | 4 years | |
| Rhode Island | 10 years | 10 years | |
| South Carolina | 3 years | 3 years | |
| South Dakota | 6 years | 6 years | |
| Tennessee | 6 years | 6 years | |
| Texas | 4 years | 4 years | |
| Utah | 6 years | 4 years | |
| Vermont | 6 years | 6 years | |
| Virginia | 5 years | 3 years | |
| Washington | 6 years | 3 years | |
| West Virginia | 10 years | 5 years | |
| Wisconsin | 6 years | 6 years | |
| Wyoming | 10 years | 8 years | |
| District of Columbia | 3 years | 3 years | |

### Which State's SOL Applies?

For an interstate move where the contract is signed in FL but performed across state lines:
- Generally, the SOL of the state where the lawsuit is filed applies
- If SuperIvan files in FL: 5-year SOL (written contract)
- If the customer is in another state and SuperIvan files there: that state's SOL
- A contractual choice-of-law provision may govern (but consumer protection laws in some states override choice-of-law provisions)

### When Does the SOL Clock Start?

- **On the date the debt becomes due** (i.e., 30 days after delivery for the balance beyond 110%)
- NOT on the date of the move
- NOT on the date of the last payment
- Partial payment or written acknowledgment of the debt may RESTART the clock in some states ("tolling")

---

# APPENDIX A: KEY REGULATORY CITATIONS

| Citation | Subject |
|----------|---------|
| 49 CFR 375.401 | Written estimate requirements |
| 49 CFR 375.403 | Binding estimate rules |
| 49 CFR 375.405 | Non-binding estimate rules |
| 49 CFR 375.407 | Payment collection at delivery |
| 49 CFR 375.409 | Accepted payment methods |
| 49 CFR 375.501 | Bill of lading requirements |
| 49 CFR 375.505 | BOL content requirements |
| 49 CFR 375.601-609 | Storage-in-transit |
| 15 USC 1692 et seq. | Fair Debt Collection Practices Act |
| Fla. Stat. 559.55-559.785 | Florida Consumer Collection Practices Act |
| Fla. Stat. 501.204 | Florida Deceptive and Unfair Trade Practices Act |
| Fla. Stat. 212 | Florida Sales and Use Tax |
| Fla. Stat. 95.11 | Florida Statutes of Limitation |
| Fla. Stat. 34.01 | Florida Small Claims Court |
| PCI-DSS v4.0.1 | Payment Card Industry Data Security Standard |

---

*This report is for informational purposes only and does not constitute legal advice. SuperIvan LLC should consult with a licensed attorney for legal decisions. Tax rates and state laws are subject to change -- verify current information before relying on this report.*

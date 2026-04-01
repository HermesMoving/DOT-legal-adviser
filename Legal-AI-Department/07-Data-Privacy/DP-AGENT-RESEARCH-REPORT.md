# DATA PRIVACY & CUSTOMER INFORMATION -- COMPREHENSIVE RESEARCH REPORT
## Prepared for DP-AGENT | Super Ivan LLC | Miami, FL
## Date: 2026-03-30

**Company:** Super Ivan LLC
**USDOT:** 4384551 | **MC:** MC-1719325
**Base:** 221 SW 12th St Apt 1521, Miami, FL 33130
**Operations:** Interstate household goods moves, FL origin, delivering to all 50 states

---

# TABLE OF CONTENTS

5. [Privacy Laws Affecting a Miami-Based Mover](#5-privacy-laws-affecting-a-miami-based-mover)
6. [Data Breach Response -- Florida Specific](#6-data-breach-response---florida-specific)
7. [Moving Company Specific Data Risks](#7-moving-company-specific-data-risks)
8. [PCI-DSS for Movers (Detailed)](#8-pci-dss-for-movers-detailed)

---

# 5. PRIVACY LAWS AFFECTING A MIAMI-BASED MOVER

## 5.1 Florida Information Protection Act (FIPA)

**Citation:** Florida Statutes 501.171 (enacted 2014, amended multiple times)

### Overview:
FIPA is Florida's primary data privacy and breach notification law. It applies to ANY entity that acquires, maintains, stores, or uses personal information of Florida residents -- including SuperIvan.

### Key Definitions:

**"Covered entity"** (Fla. Stat. 501.171(1)(b)): A sole proprietorship, partnership, corporation, trust, estate, cooperative, association, or other commercial entity that acquires, maintains, stores, or uses personal information. **SuperIvan IS a covered entity.**

**"Personal information"** (Fla. Stat. 501.171(1)(g)): Either:

**(A) First name or initial + last name COMBINED WITH any of:**
1. Social Security number
2. Driver's license or state ID number
3. Passport number
4. Military identification number
5. Other government-issued ID number
6. Financial account number, credit card number, or debit card number, in combination with any required security code, access code, or password
7. Medical history information
8. Health insurance information
9. Any information regarding an individual's medical history, mental or physical condition, or medical treatment/diagnosis by a health care professional
10. An individual's username or email address, in combination with a password or security question and answer that would permit access to an online account

**(B) Any of the following, standing alone:**
- Username or email address + password or security Q&A
- Full SSN
- Full financial account numbers

### What SuperIvan Data Qualifies as "Personal Information" Under FIPA:

| SuperIvan Data | FIPA Personal Information? | Why |
|---------------|--------------------------|-----|
| Customer name + home address | NO (address alone not covered) | Address not in FIPA's list |
| Customer name + phone/email | NO (phone/email alone not covered) | Not in FIPA's enumerated list |
| Customer name + credit card number + CVV | **YES** | Financial account + security code |
| Customer name + driver's license (if collected) | **YES** | Name + DL number |
| Employee name + SSN | **YES** | Name + SSN |
| Employee name + bank account (direct deposit) | **YES** | Name + financial account |
| Customer name + move date + address | NO (under FIPA specifically) | Not enumerated data elements |
| Customer email + password for portal | **YES** | Email + password combo |

### FIPA Data Security Requirements:

**Fla. Stat. 501.171(2):** Covered entities must take "reasonable measures" to protect and secure data in electronic form containing personal information.

- No specific technical requirements prescribed (unlike PCI-DSS)
- "Reasonable measures" is a flexible standard based on the size, complexity, and nature of the business
- FIPA requires **proper disposal** of customer records containing personal information (Fla. Stat. 501.171(8))

### FIPA Enforcement:

- Enforced by the Florida Attorney General (Department of Legal Affairs)
- Civil penalties: Up to $500,000 per breach event
- Penalty scale:
  - $1,000/day for first 30 days of violation (max $50,000)
  - $50,000 for each subsequent 30-day period (up to 180 days)
  - Maximum: $500,000 per breach
- No private right of action under FIPA (only the AG can enforce)

---

## 5.2 CCPA/CPRA -- Does It Apply to SuperIvan?

### California Consumer Privacy Act (CCPA) as amended by CPRA

**Citation:** Cal. Civ. Code 1798.100-1798.199.100

### Threshold Test -- Does CCPA Apply to SuperIvan?

CCPA applies to a for-profit business that does business in California AND meets ANY ONE of these thresholds:

| Threshold | SuperIvan Status | Likely Met? |
|-----------|-----------------|-------------|
| Annual gross revenue exceeds $25 million | Depends on SuperIvan's revenue | Possible for established mover |
| Buys, sells, or shares personal information of 100,000+ California consumers/households/devices | Very unlikely for a FL-based mover | NO |
| Derives 50%+ of annual revenue from selling/sharing consumers' personal information | Not applicable to movers | NO |

### Analysis for SuperIvan:

**If SuperIvan's annual gross revenue is UNDER $25 million:** CCPA likely does NOT apply, even if SuperIvan has some California customers (e.g., delivering from FL to CA, or picking up from CA customers who moved to FL).

**If SuperIvan's annual gross revenue is $25 million or MORE:** CCPA applies because SuperIvan "does business in California" by delivering to California customers.

**"Doing business in California"** includes:
- Having California customers
- Delivering goods to California
- Advertising to California residents
- Collecting personal information from California residents

### What CCPA Would Require (If Applicable):

1. **Privacy Policy:** Disclose categories of PI collected, purposes, categories of third parties, consumer rights
2. **Right to Know:** Respond to consumer requests about what data is collected (45-day deadline)
3. **Right to Delete:** Honor consumer requests to delete their personal information (45-day deadline)
4. **Right to Opt-Out of Sale/Sharing:** "Do Not Sell or Share My Personal Information" link on website
5. **Right to Non-Discrimination:** Cannot deny services to consumers who exercise privacy rights
6. **Right to Correct:** Honor requests to correct inaccurate personal information
7. **Right to Limit Use of Sensitive PI:** Allow consumers to limit use of sensitive personal information
8. **Data Processing Agreements:** Written agreements with all service providers who access PI
9. **Employee/Job Applicant Rights:** CPRA extends rights to employees and job applicants

### CCPA Definition of "Personal Information" (Much Broader Than FIPA):

CCPA's definition is extremely broad -- Cal. Civ. Code 1798.140(v):

- Name, alias, postal address, email address, phone number
- SSN, driver's license, passport, state ID
- IP address, internet activity, geolocation data
- Biometric information
- Professional/employment information
- Education information
- **Inferences drawn from any of the above** to create a consumer profile
- Commercial information (purchasing/transaction history)
- Audio, electronic, visual, thermal, olfactory information

**For SuperIvan, this means:** Customer names, addresses (origin and destination), phone numbers, email addresses, move dates, inventory lists, payment information, and GPS tracking data are ALL "personal information" under CCPA.

### Recommendation:

Even if SuperIvan currently falls below the $25M threshold, it should:
1. Maintain a CCPA-ready privacy policy (the requirements are best practice anyway)
2. Be prepared to honor California consumer rights requests
3. Monitor revenue -- crossing $25M triggers immediate compliance obligations

---

## 5.3 When Do Destination State Privacy Laws Apply?

### The Multi-State Privacy Problem for Movers:

SuperIvan operates from Florida but delivers to customers in all 50 states. When a customer in Virginia, Colorado, Connecticut, or Texas provides SuperIvan with personal information, does that state's privacy law apply?

### General Framework:

**Most state comprehensive privacy laws apply based on:**
1. Where the CONSUMER resides (not where the business is located)
2. Whether the business "conducts business" in that state
3. Whether the business meets the state's threshold requirements

### State-by-State Applicability for SuperIvan:

| State Law | Threshold | Applies if SuperIvan... |
|-----------|-----------|------------------------|
| Virginia VCDPA | Controls/processes PI of 100K+ VA consumers OR 25K+ consumers + 50% revenue from data sales | Unlikely unless massive VA customer base |
| Colorado CPA | Controls/processes PI of 100K+ CO consumers OR 25K+ consumers + revenue from data sales | Unlikely |
| Connecticut CTDPA | Controls/processes PI of 100K+ CT consumers OR 25K+ consumers + 25% revenue from data sales | Unlikely |
| Utah UCPA | Revenue >$25M AND controls/processes PI of 100K+ consumers OR 25K+ consumers + 50% revenue from data | Very unlikely |
| Texas TDPSA | Conducts business in TX or produces product/service consumed by TX residents; NOT small business (SBA definition) | Possible if SuperIvan is large enough |
| Oregon OCPA | Controls/processes PI of 100K+ OR consumers OR 25K+ consumers + 25% revenue from data | Unlikely |
| Delaware DPDPA | Controls/processes PI of 35K+ DE consumers OR 10K+ consumers + 20% revenue from data | Low threshold -- possible |
| New Jersey NJDPA | Controls/processes PI of NJ consumers; no numeric threshold -- applies to all businesses | **POTENTIALLY APPLICABLE** to any mover delivering to NJ |
| Indiana INCDPA | Controls/processes PI of 100K+ IN consumers OR 25K+ consumers + 50% revenue from data | Unlikely |
| Tennessee TIPA | Revenue >$25M AND controls/processes PI of 175K+ TN consumers or 25K+ consumers + 50% revenue from data | Very unlikely |

### Key Takeaway:

**New Jersey's NJDPA (effective January 2025) is the most broadly applicable** because it does not have a high numeric threshold like other states. Any business that "conducts business" in New Jersey and processes NJ consumer personal information is subject to the law. SuperIvan, by delivering to NJ customers, likely "conducts business" in NJ.

### Practical Approach:

1. **Build a privacy program to the highest standard** (CCPA-equivalent) -- this will satisfy most state laws
2. **Key rights to support:** Right to know, right to delete, right to correct, right to opt-out of data sales
3. **Monitor new state privacy laws** -- at least 5-10 more states are expected to enact comprehensive privacy laws by 2027
4. **Track customer counts by state** to monitor threshold triggers

---

## 5.4 Summary: What Constitutes "Personal Information" Under Each Law

| Data Element | FIPA (FL) | CCPA (CA) | VCDPA (VA) | CTDPA (CT) | NJDPA (NJ) |
|-------------|-----------|-----------|------------|------------|------------|
| Name | Only with other PI | YES | YES | YES | YES |
| Home address | Not alone | YES | YES | YES | YES |
| Phone number | Not alone | YES | YES | YES | YES |
| Email address | Only with password | YES | YES | YES | YES |
| SSN | YES | YES (sensitive) | YES (sensitive) | YES (sensitive) | YES (sensitive) |
| Credit card + security code | YES | YES (sensitive) | YES | YES | YES |
| Driver's license # | YES | YES | YES | YES | YES |
| Move date | Not alone | YES (commercial info) | Possibly | Possibly | Possibly |
| Home inventory list | Not alone | YES (commercial info) | Possibly | Possibly | Possibly |
| GPS/location data | Not alone | YES (geolocation) | YES | YES | YES |
| Access/gate codes | Not alone | YES | YES | YES | YES |
| IP address | Not alone | YES | YES | YES | YES |
| Inferences about consumer | No | YES | YES | YES | YES |

---

# 6. DATA BREACH RESPONSE -- FLORIDA SPECIFIC

## 6.1 Florida Breach Notification Law

**Citation:** Fla. Stat. 501.171

### What Triggers Notification (What Counts as a "Breach")?

**"Breach of security" or "breach"** (Fla. Stat. 501.171(1)(a)): Unauthorized access of data in electronic form containing personal information.

**Key elements:**
- **Unauthorized access:** Any access by a person not authorized to view the data
- **Electronic form:** Paper records are NOT covered by FIPA's breach notification (but may be covered by other laws)
- **Personal information:** As defined in Section 5.1 above (name + SSN/DL/financial account/etc.)
- **Good-faith exception:** Acquisition of PI by an employee or agent of the covered entity is NOT a breach if:
  - The information is not used for an unauthorized purpose
  - The information is not subject to further unauthorized disclosure

### What Does NOT Trigger Notification:

- Unauthorized access to data that does not include "personal information" as defined by FIPA
- Good-faith access by an employee
- Encrypted data IF the encryption key was not also compromised (Fla. Stat. 501.171(1)(a) -- safe harbor for encrypted data)
- Paper records (FIPA covers electronic data only)

---

## 6.2 Timeline for Notification

### To Affected Individuals:

**Fla. Stat. 501.171(4)(a):** Notice must be provided **no later than 30 days** after determination of the breach or reason to believe a breach occurred.

- This is one of the **shortest deadlines** in the nation (many states allow 45-60 days)
- The 30 days runs from the date the entity DETERMINES a breach has occurred (or should have determined it through reasonable diligence)
- A brief delay is permitted for law enforcement purposes if a law enforcement agency determines that notification would impede a criminal investigation (Fla. Stat. 501.171(4)(b))

### To the Florida Department of Legal Affairs (Attorney General):

**Fla. Stat. 501.171(3):** If the breach affects **500 or more individuals**, the entity must notify the Florida Department of Legal Affairs (Attorney General) **within 30 days** of determination.

The notice to the AG must include:
1. A synopsis of the events surrounding the breach
2. The number of individuals affected
3. Services being offered to affected individuals (e.g., credit monitoring)
4. A copy of the notice sent to individuals
5. Contact information for the reporting entity

**How to file:** Florida AG breach notification is submitted online through the Florida Department of Legal Affairs website.

### To Consumer Reporting Agencies (Credit Bureaus):

**Fla. Stat. 501.171(5):** If the breach affects **1,000 or more individuals**, the entity must also notify all consumer reporting agencies (Equifax, Experian, TransUnion) **within 30 days**.

---

## 6.3 Who to Notify -- Summary Table

| Affected Count | Notify Individuals | Notify FL AG | Notify Credit Bureaus |
|---------------|-------------------|-------------|----------------------|
| 1-499 | YES (within 30 days) | NO (optional but recommended) | NO |
| 500-999 | YES (within 30 days) | YES (within 30 days) | NO |
| 1,000+ | YES (within 30 days) | YES (within 30 days) | YES (within 30 days) |

---

## 6.4 Methods of Notification to Individuals

**Fla. Stat. 501.171(4)(c):**

1. **Written notice** (mailed to last known address)
2. **Email notice** (if the entity has the individual's email and has previously obtained consent for electronic communications)
3. **Substitute notice** (if cost exceeds $250,000, more than 500,000 individuals affected, or entity doesn't have sufficient contact information):
   - Conspicuous posting on the entity's website
   - Notification in print and broadcast media in areas where affected individuals reside

---

## 6.5 Content Requirements for Breach Notification

**Fla. Stat. 501.171(4)(e):** The notification must include:

1. Date(s) of the breach (or best estimate)
2. Description of the personal information involved
3. Contact information for the entity providing the notice
4. Contact information for the three major credit bureaus (Equifax, Experian, TransUnion)
5. Statement that the individual can obtain a free credit report
6. Statement advising the individual to remain vigilant by reviewing account statements and monitoring credit reports

---

## 6.6 Breach Notification Template for SuperIvan LLC

```
[SuperIvan LLC Letterhead]
[Date]

NOTICE OF DATA BREACH

Dear [Customer Name],

We are writing to inform you of a data security incident that may have
affected your personal information.

WHAT HAPPENED:
On [date], we discovered that [description of what happened -- e.g.,
unauthorized access to our computer system / a lost device containing
customer data / a phishing attack that compromised our email system].
The breach occurred on or about [date of breach] and was discovered on
[date of discovery].

WHAT INFORMATION WAS INVOLVED:
The personal information potentially affected includes your:
[List specific data elements, e.g.:]
- Full name
- [Credit card number and security code]
- [Address]
- [Other specific data compromised]

WHAT WE ARE DOING:
Upon discovering this incident, we immediately [describe actions taken]:
- [Secured the affected systems]
- [Engaged a cybersecurity firm to investigate]
- [Notified law enforcement]
- [Implemented additional security measures]
- [Describe any ongoing remediation]

WHAT YOU CAN DO:
We recommend you take the following steps to protect yourself:
- Review your financial account statements for any unauthorized activity
- Monitor your credit reports for any unusual activity
- Consider placing a fraud alert or credit freeze on your credit files

You are entitled to a free credit report from each of the three major
credit bureaus once every 12 months. To order yours, visit
www.annualcreditreport.com or call 1-877-322-8228.

The three major credit bureau contacts are:
- Equifax: 1-800-685-1111, www.equifax.com
- Experian: 1-888-397-3742, www.experian.com
- TransUnion: 1-800-916-8800, www.transunion.com

[If offering credit monitoring:]
We are offering [XX months] of complimentary credit monitoring and
identity theft protection through [provider name]. To enroll, please
[instructions].

FOR MORE INFORMATION:
If you have questions about this incident, please contact us at:
Super Ivan LLC
Phone: (786) 747-8516
Email: [privacy@superivanllc.com]
Address: 221 SW 12th St Apt 1521, Miami, FL 33130

We take the security of your personal information very seriously and
sincerely regret any inconvenience or concern this may cause you.

Sincerely,

[Name]
[Title]
Super Ivan LLC
```

---

## 6.7 Multi-State Breach Notification Obligations

If the breach affects residents of states OTHER than Florida (which it likely would, given SuperIvan's interstate operations), SuperIvan must comply with EACH affected state's breach notification law. Key differences:

| State | Deadline | AG Notification Threshold | Notable Requirements |
|-------|----------|--------------------------|---------------------|
| Florida | 30 days | 500+ individuals | See above |
| California | Without unreasonable delay | 500+ CA residents (notify CA AG) | Must use specific format per Cal. Civ. Code 1798.29(d) |
| New York | Most expedient time possible | Any number (notify AG, DFS, ITSEC) | One of broadest definitions of PI; SHIELD Act requires "reasonable safeguards" |
| Texas | Without unreasonable delay (max 60 days) | 250+ TX residents | Must notify TX AG |
| New Jersey | Without unreasonable delay | Any number | Very broad PI definition; health data included |
| Connecticut | 60 days | Any number (notify AG) | Must offer identity theft prevention + mitigation services |
| Pennsylvania | Without unreasonable delay | Any number (notify AG) | Also notify credit bureaus if 1,000+ |
| Illinois | Without unreasonable delay | 500+ IL residents (notify AG) | BIPA applies if biometric data involved |
| Virginia | Without unreasonable delay (max 60 days) | 1,000+ VA residents (notify AG) | |
| Massachusetts | As soon as practicable | Any number (notify AG + Office of Consumer Affairs) | One of the strictest; requires detailed incident report |

### Practical Approach for SuperIvan:

1. **Maintain a customer database organized by state of residence** so you can quickly identify affected individuals by state in the event of a breach
2. **Default to the shortest deadline** (Florida's 30 days) for ALL notifications
3. **Notify the AG in every state** where affected individuals reside (simplest safe approach)
4. **Use the most comprehensive notification content** that satisfies all applicable state requirements
5. **Have a breach response plan READY** -- see Section 7

---

# 7. MOVING COMPANY SPECIFIC DATA RISKS

## 7.1 Customer Home Security -- You Know When Homes Are Empty

### The Risk:

SuperIvan knows:
- The customer's EXACT origin address
- The customer's EXACT move date
- The EXACT time the home will be empty (between pickup and occupancy of new home)
- Whether the home has a security system (customers often mention alarm codes)
- The customer's new address (making the old address clearly vacant)

**This information, in the wrong hands, is a burglar's dream.**

### Risk Scenarios:

1. **Employee theft/tip-off:** A mover or office employee shares move schedule with a criminal associate who burglarizes the home during the move
2. **Data breach:** Dispatch system is compromised, exposing hundreds of move schedules
3. **Paper records:** Move schedules left on a clipboard in the truck cab, visible to anyone
4. **Social engineering:** Someone calls pretending to be the customer and extracts move details

### Required Safeguards:

| Control | Implementation |
|---------|---------------|
| Access restriction | Only dispatch and assigned crew see full move details (address + date) |
| Background checks | All employees and contractors with access to move schedules must pass background checks (FCRA compliant) |
| Device security | Dispatch apps on driver phones/tablets must require login; auto-lock after 2 minutes |
| Data purge | Move details removed from driver devices within 24 hours of move completion |
| Paper security | No paper schedules with full addresses left in vehicles overnight |
| Vendor restriction | Subcontractors receive move details no earlier than 24 hours before the move |
| Monitoring | Log all access to dispatch/scheduling systems |
| Incident protocol | If a customer reports a break-in during/after a move, immediately investigate internally |

---

## 7.2 High-Value Item Information

### The Risk:

SuperIvan collects detailed inventories of customer belongings, including:
- Extraordinary Value Inventory (items worth $100+/lb)
- General inventory with descriptions
- Photos of items (if taken for condition documentation)
- Insurance valuation declarations

This data tells anyone exactly what valuable items a customer owns and where they are stored (origin, in-transit, warehouse, destination).

### Required Safeguards:

| Control | Implementation |
|---------|---------------|
| Access restriction | High-value inventory visible only to operations manager and assigned crew lead |
| Encryption | Extraordinary Value Inventory forms encrypted at rest if digital |
| Paper forms | Stored in locked cabinet; not left on trucks |
| Retention limit | High-value item details deleted/shredded 90 days after move completion (unless active claim) |
| Photo management | Photos of customer items deleted from employee phones within 48 hours of move; uploaded to secure system only |
| Warehouse security | If items stored in SIT, high-value items not identifiable from outside |

---

## 7.3 Access Codes, Gate Codes, Alarm Codes

### The Risk:

Customers routinely provide SuperIvan with:
- Residential gate/access codes (gated communities)
- Building elevator/service entrance codes
- Home alarm system codes
- Garage door codes
- Lockbox combinations
- Key copies (sometimes)

This data provides PHYSICAL ACCESS to customer homes.

### Required Safeguards:

| Control | Implementation | Timeline |
|---------|---------------|----------|
| Temporary storage only | Access codes stored in dispatch system for duration of move ONLY | Day of move only |
| Immediate deletion | All access codes deleted from all systems within 24 hours of move completion | 24 hours post-move |
| No paper trail | Access codes NOT written on BOL, inventory, or any permanent document | Immediately |
| Driver device purge | Codes deleted from driver phones/tablets after move | Same day |
| Customer notification | Tell customers: "We recommend changing your access codes after the move" | At delivery |
| Key return | All keys returned to customer at delivery; log with signature | At delivery |
| Key accountability | If keys are provided, log: who received, when returned, customer signature | At pickup/delivery |
| Lost key protocol | If a key is lost: immediately notify customer, recommend lock change, offer to pay for re-keying | Immediately |

---

## 7.4 GPS/Tracking Data

### The Risk:

SuperIvan's trucks and driver devices generate GPS data showing:
- Where trucks are in real-time (fleet tracking)
- Where customer moves originated and delivered
- Routes taken (may reveal customer patterns)
- Time spent at locations

### Privacy Implications:

- GPS data is "geolocation data" under CCPA (sensitive personal information)
- Can be used to track customer behavior
- Can reveal home addresses of customers even if the formal records are deleted
- Fleet tracking data may be subpoenaed in litigation

### Required Safeguards:

| Control | Implementation |
|---------|---------------|
| Retention limit | GPS logs associated with specific customer moves purged 90 days after completion |
| De-identification | For fleet analytics, remove customer-identifying information |
| Access restriction | GPS tracking data accessible only to dispatch management, not individual drivers |
| Third-party trackers | If using third-party fleet tracking (Samsara, KeepTruckin/Motive, GPS Trackit), ensure DPA in place |
| Customer disclosure | Privacy policy should disclose that GPS tracking is used for fleet management |
| Employee GPS | If tracking employee personal devices, separate consent required under FL law |

---

## 7.5 Employee Access to Customer Data

### The Risk:

Multiple employees across different roles access different types of customer data:

| Role | Data Access | Risk Level |
|------|------------|------------|
| Sales/estimators | Full customer contact info, home address, inventory, move date | HIGH |
| Dispatchers | Full move details, addresses, access codes, crew assignments | CRITICAL |
| Drivers/crew | Customer name, addresses, phone, access codes, inventory | HIGH |
| Office admin | Payment info, full customer records | CRITICAL |
| Warehouse staff | Inventory, storage location, customer name | MEDIUM |
| IT/systems | Access to all systems | CRITICAL |
| Owner/management | Full access to everything | CRITICAL |

### Required Safeguards:

1. **Role-based access control (RBAC):** Each role only sees data necessary for their function
2. **Background checks:** Criminal background check for ALL employees who access customer data
3. **NDAs:** All employees sign non-disclosure agreements covering customer data
4. **Training:** Annual privacy/security awareness training for all staff
5. **Termination protocol:** Immediately revoke all system access when an employee leaves
6. **Access logging:** Log who accesses customer records and when
7. **Clean device policy:** Work data not stored on personal devices (or MDM for BYOD)
8. **Seasonal/temp workers:** Same background checks and NDAs as permanent staff

---

## 7.6 Subcontractor Access to Customer Data

### The Risk:

SuperIvan may use subcontractors (interline carriers, labor helpers) who receive customer data to perform portions of the move. These subcontractors are outside SuperIvan's direct control.

### Legal Requirements:

| Requirement | Source | Details |
|-------------|--------|---------|
| Data Processing Agreement (DPA) | CCPA, state privacy laws | Written contract specifying how subcontractor handles PI |
| Vendor security assessment | Best practice / PCI-DSS | Evaluate subcontractor's security before sharing data |
| Limitation on use | CCPA 1798.140(ag) | Subcontractor may only use PI for the specific service contracted |
| Prohibition on selling/sharing | CCPA, state laws | Subcontractor cannot sell or share customer PI |
| Breach notification | DPA terms | Subcontractor must notify SuperIvan of any breach within 24-48 hours |
| Return/delete data | DPA terms | Subcontractor must return or delete all customer data after service completion |

### Template DPA Terms for Subcontractor Agreements:

Any subcontractor agreement should include:

1. **Scope of data sharing:** Specify exactly what data the subcontractor receives (customer name, addresses, phone, inventory -- no more than necessary)
2. **Purpose limitation:** Data may only be used to perform the contracted moving service
3. **Security requirements:** Subcontractor must implement reasonable security measures
4. **Prohibition on secondary use:** Subcontractor shall not use customer data for marketing, profiling, or any purpose other than performing the move
5. **No selling or sharing:** Subcontractor shall not sell, share, or disclose customer data to any third party
6. **Return/deletion:** Within 7 days of service completion, subcontractor must delete all customer data and certify deletion in writing
7. **Breach notification:** Subcontractor must notify SuperIvan within 24 hours of discovering a data breach
8. **Indemnification:** Subcontractor indemnifies SuperIvan for any losses resulting from subcontractor's data breach or misuse
9. **Audit rights:** SuperIvan may audit subcontractor's data handling practices
10. **Employee controls:** Subcontractor's employees who handle customer data must be background-checked and bound by confidentiality obligations

---

## 7.7 How Long to Retain Move Data

### Retention Schedule by Data Type:

| Data Category | Specific Data | Retention Period | Legal Basis | Destruction Method |
|---------------|---------------|-----------------|-------------|-------------------|
| **Move records** | BOL, estimate, delivery receipt, inventory | 3 years minimum (FMCSA); 7 years recommended (IRS) | 49 CFR 375, IRS | Secure shred (paper) / secure delete (digital) |
| **Payment records** | Invoices, receipts, payment authorizations | 7 years | IRS record-keeping | Secure shred / delete |
| **Credit card data** | Full PAN, CVV, card images | **DO NOT RETAIN** | PCI-DSS | Immediate destruction |
| **Customer contact info** | Name, phone, email, addresses | Duration of service + 3 years | Statute of limitations | Secure delete |
| **Access codes** | Gate codes, alarm codes, key records | **24 hours after move completion** | Privacy best practice | Immediate deletion |
| **High-value inventory** | Extraordinary Value forms, photos | 90 days after move (or resolution of claim) | Privacy best practice | Secure shred / delete |
| **GPS/tracking data** | Move-specific routes, locations | 90 days after move | Privacy best practice | Auto-purge |
| **Claims records** | Claims forms, correspondence, settlement | Resolution + 7 years | Statute of limitations | Secure shred / delete |
| **Customer complaints** | Complaint records, FMCSA filings | Resolution + 3 years | FMCSA | Secure delete |
| **Marketing/lead data** | Lead forms, consent records, communications | If not converted: 90 days; if customer: duration + 5 years | TCPA, CAN-SPAM | Secure delete |
| **Employee records** | Personnel files, I-9, tax forms | Termination + 7 years | IRS, EEOC, FLSA | Secure shred / delete |
| **Drug test results** | Positive: 5 years; Negative: 1 year | Per retention period | 49 CFR Part 40 | Secure destruction |
| **Background checks** | Results and authorization | 5 years from employment decision | FCRA, EEOC | Secure destruction |
| **Video surveillance** | Warehouse/office cameras | 30-90 days (unless incident) | Best practice | Auto-overwrite |
| **Call recordings** | Customer calls | 3 years | TCPA, business records | Secure delete |
| **Website analytics** | Cookies, browsing data | 26 months | GDPR best practice | Auto-purge |

### Key Principles:

1. **Retain the minimum necessary** -- do not keep data "just in case"
2. **Have a documented retention schedule** (this table, formalized as policy)
3. **Implement automated deletion** where possible (configure systems to auto-purge)
4. **Exception: active litigation or claims** -- if a record is relevant to pending litigation or an open claim, retain until resolution regardless of normal schedule (litigation hold)
5. **Document destruction** -- maintain a log of when records were destroyed (but not the content of the destroyed records)

---

# 8. PCI-DSS FOR MOVERS (DETAILED)

## 8.1 SuperIvan's Current Credit Card Form -- The Problem

**From Audit Report Issue #6:**

SuperIvan's Credit Card Authorization Form (Document 05) currently:
- Collects a **photocopy of the credit card (front and back)**
- Collects the **CVV/CVC security code** in a form field
- Stores these on **paper** in company files
- Describes the payment as **"nonrefundable"** in blanket terms

### Why This Is a MAJOR Violation:

**PCI-DSS Requirement 3.3.2:** After authorization, sensitive authentication data must NOT be stored, even if encrypted.

**Sensitive Authentication Data (SAD):**
- Full track data (from magnetic stripe or chip)
- CVV2/CVC2/CID (the 3-4 digit code on the card)
- PIN/PIN block

**A photocopy of the card back captures the CVV.** A photocopy of the card front captures the full PAN, cardholder name, and expiration date in plaintext. Together, these create a complete card cloning package.

### Real-World Consequences if SuperIvan Continues This Practice:

1. **If a data breach occurs** (paper forms stolen, office break-in, employee theft):
   - SuperIvan is liable for ALL fraudulent transactions on compromised cards
   - Card brands (Visa/MC) will fine SuperIvan's acquiring bank, who will pass fines to SuperIvan
   - Forensic investigation cost: $50,000-$500,000
   - Customer notification, credit monitoring: $5,000-$50,000+
   - Lawsuits from affected customers
   - Loss of ability to accept credit cards (merchant account termination)
   - MATCH/TMF blacklist (cannot get a new merchant account for 5+ years)

2. **Even without a breach** (if discovered during PCI assessment or processor audit):
   - Monthly non-compliance fines: $5,000-$100,000
   - Increased processing rates
   - Required to complete full SAQ D assessment (most burdensome)
   - May be required to undergo on-site PCI audit ($20,000-$100,000)

---

## 8.2 The 12 PCI-DSS Requirements (v4.0.1)

PCI-DSS has 12 core requirements organized into 6 goals:

### Build and Maintain a Secure Network and Systems:

**Requirement 1:** Install and maintain network security controls
- Firewalls between cardholder data environment and untrusted networks
- Default passwords changed on all systems
- SuperIvan relevance: Ensure office Wi-Fi is secured; if using any systems that process card data, proper firewall configuration

**Requirement 2:** Apply secure configurations to all system components
- Remove unnecessary services, protocols, and accounts
- SuperIvan relevance: Ensure CRM/payment systems have strong configurations

### Protect Account Data:

**Requirement 3:** Protect stored account data
- **This is where SuperIvan's CVV storage is a violation**
- Do NOT store SAD (CVV, PIN, full track data) after authorization
- If storing PAN, must be encrypted (AES-256) and access restricted
- Mask PAN when displayed (show only first 6/last 4 digits)
- SuperIvan action: STOP storing any card data. Use processor's hosted solution.

**Requirement 4:** Protect cardholder data with strong cryptography during transmission
- Use TLS 1.2 or higher for all transmissions of cardholder data
- Never send card numbers via email, text, chat, or fax
- SuperIvan relevance: If customers email card numbers, this is a violation. Stop immediately.

### Maintain a Vulnerability Management Program:

**Requirement 5:** Protect all systems and networks from malicious software
- Anti-virus/anti-malware on all systems
- SuperIvan relevance: All office computers and devices must have current anti-malware

**Requirement 6:** Develop and maintain secure systems and software
- Patch management -- keep all software updated
- SuperIvan relevance: Regular updates on all business systems

### Implement Strong Access Control Measures:

**Requirement 7:** Restrict access to system components and cardholder data by business need to know
- Only employees who NEED card data for their job should have access
- SuperIvan relevance: Not every employee should see payment information

**Requirement 8:** Identify users and authenticate access to system components
- Unique IDs for every user
- Strong passwords (12+ characters recommended)
- Multi-factor authentication for all access to cardholder data environment
- SuperIvan relevance: No shared logins; MFA on payment system

**Requirement 9:** Restrict physical access to cardholder data
- Physical security for any location where cardholder data is stored
- Media (paper, drives) with cardholder data must be physically secured and tracked
- **SuperIvan critical issue:** Paper CC authorization forms in filing cabinet = inadequate physical control. These forms must be destroyed.

### Regularly Monitor and Test Networks:

**Requirement 10:** Log and monitor all access to system components and cardholder data
- Audit trails for all access to cardholder data
- Logs retained for 12 months (3 months immediately available)
- SuperIvan relevance: Log who processes payments and when

**Requirement 11:** Test security of systems and networks regularly
- Vulnerability scans (quarterly for external, internal as applicable)
- Penetration testing (annually)
- SuperIvan relevance: If using hosted solution (SAQ A), these are the processor's responsibility

### Maintain an Information Security Policy:

**Requirement 12:** Support information security with organizational policies and programs
- Written information security policy
- Annual security awareness training for all staff
- Incident response plan
- SuperIvan relevance: Create a written security policy; train all employees who handle payments

---

## 8.3 How SuperIvan Becomes PCI Compliant -- Step-by-Step

### Phase 1: IMMEDIATE (This Week)

1. **STOP collecting CVV on paper forms** -- remove the CVV field from the Credit Card Authorization Form
2. **STOP collecting card copies** -- remove the requirement for photocopied card front/back
3. **DESTROY all existing paper forms** that contain CVV or card copies -- cross-cut shred every one
4. **STOP accepting card numbers via email, text, or fax**

### Phase 2: SHORT-TERM (Within 30 Days)

5. **Select a PCI-compliant payment processor** (see recommendations in Section 2.7 of the PF report)
6. **Set up a hosted payment page** for online/phone payments -- customers enter card data directly into the processor's secure form, not into a SuperIvan system
7. **Get mobile card readers** for delivery crews (Square Reader, Clover Go, Stripe Terminal)
8. **Redesign the Credit Card Authorization Form** to:
   - Collect ONLY: cardholder name, billing address, authorization signature, last 4 digits of card (for reference)
   - State that card data is processed securely through [processor name]
   - Remove all references to CVV, card copies, or full card numbers
   - Fix the "nonrefundable" language (align with cancellation policy)

### Phase 3: MEDIUM-TERM (Within 60 Days)

9. **Complete the appropriate SAQ** (likely SAQ A or SAQ C-VT after Phase 1-2 changes)
10. **Submit the SAQ** to your acquiring bank/payment processor
11. **Implement a written information security policy** covering payment data handling
12. **Train all employees** who handle payments on PCI-DSS basics:
    - Never write down full card numbers
    - Never ask customers to email/text card numbers
    - Never store card data on personal devices, in spreadsheets, in CRM notes, or anywhere else
    - Use only the approved payment processing system
    - Report any suspected data incidents immediately

### Phase 4: ONGOING

13. **Annual SAQ completion** (required every year)
14. **Annual security awareness training** for all staff
15. **Quarterly review** of payment processing procedures
16. **Immediate response** to any suspected data incident involving payment data

---

## 8.4 Penalties for PCI Non-Compliance -- Detailed

### Card Brand Fines (Assessed to Acquiring Bank, Passed to Merchant):

| Violation Level | Fine Range | Trigger |
|----------------|-----------|---------|
| Level 1 | $5,000-$25,000/month | Non-compliance discovered, no breach |
| Level 2 | $25,000-$50,000/month | Continued non-compliance after notification |
| Level 3 | $50,000-$100,000/month | Persistent non-compliance |
| Data breach (non-compliant) | $50-$90 per compromised card | Breach occurs while non-compliant |
| Forensic investigation | $50,000-$500,000 | Required after breach |
| Fraud reimbursement | Unlimited | Must reimburse issuing banks for fraudulent charges |

### Merchant Account Consequences:

| Consequence | Impact |
|-------------|--------|
| Increased processing fees | 1-2% additional per transaction |
| Required on-site audit | $20,000-$100,000 (QSA assessment) |
| Account termination | Cannot process cards |
| MATCH/TMF listing | Blacklisted from getting new merchant accounts for 5 years |
| Cash-only operations | Loss of 60-80% of customers who prefer card payment |

### State Law Consequences:

- Florida: FIPA penalties (up to $500,000 per breach event)
- Other states: Varying penalties under state data breach laws
- State AG enforcement actions
- Class action lawsuits from affected consumers

---

## 8.5 Recommended Payment Processing Solutions for Movers

### Evaluation Criteria for SuperIvan:

1. **PCI compliance** -- hosted payment page / tokenization
2. **Mobile capability** -- card readers for delivery crews
3. **Virtual terminal** -- for phone payments
4. **Moving industry integration** -- CRM/dispatch integration
5. **Cost** -- processing fees and monthly costs
6. **Chargeback management** -- dispute tools

### Recommended Solutions:

#### Option A: Moving-Industry CRM with Integrated Payments (BEST)

| Platform | Monthly | Processing | Features |
|----------|---------|-----------|----------|
| Supermove | $149-$499 | ~2.9% + $0.30 | CRM, estimates, dispatch, payments, customer portal |
| SmartMoving | $299+ | Varies | Full CRM, lead management, payments, crew app |
| MoverBase | $99-$299 | Varies | CRM, estimates, BOL, payments |
| Oncue | $99-$399 | ~2.9% + $0.30 | CRM, scheduling, payments, customer communication |

**Advantage:** Everything in one system, PCI compliance handled by the platform, customer-facing payment portal.

#### Option B: Standalone Payment Processor + Existing CRM

| Processor | Monthly | In-Person | Keyed/Phone | Online |
|-----------|---------|-----------|-------------|--------|
| Square | $0 | 2.6% + $0.10 | 3.5% + $0.15 | 2.9% + $0.30 |
| Stripe | $0 | 2.7% + $0.05 | 3.4% + $0.30 | 2.9% + $0.30 |
| PayPal/Braintree | $0 | 2.29% + $0.09 | 3.49% + $0.49 | 2.99% + $0.49 |
| Clover | $0-$15 | 2.3-2.6% + $0.10 | 3.5% + $0.10 | 3.5% + $0.10 |

**Advantage:** Lower monthly cost, flexible, good mobile readers.
**Disadvantage:** No moving-specific features; must integrate with separate CRM.

#### Option C: Payment Gateway for Custom Integration

| Gateway | Monthly | Per Transaction | Best For |
|---------|---------|-----------------|----------|
| Authorize.Net | $25 | 2.9% + $0.30 | Custom CRM integration |
| NMI | $25+ | Varies | Enterprise with dev resources |

### SuperIvan Recommendation:

**Best path:** Adopt a moving-industry CRM with integrated payments (Option A). This solves multiple problems simultaneously:
- PCI compliance (payments handled by platform)
- Professional estimates and BOLs
- Customer communication
- Dispatch management
- Payment collection at delivery via mobile app
- Chargeback documentation (all records in one system)

**If budget is a constraint:** Square (Option B) for immediate PCI compliance. Get Square Readers for each delivery crew and use Square's virtual terminal for phone payments. Cost: $0/month, only pay per transaction.

---

# APPENDIX B: KEY PRIVACY LAW CITATIONS

| Citation | Subject |
|----------|---------|
| Fla. Stat. 501.171 | Florida Information Protection Act (FIPA) |
| Fla. Stat. 559.72 | Florida Consumer Collection Practices Act -- prohibited practices |
| Cal. Civ. Code 1798.100-199.100 | California Consumer Privacy Act / CPRA |
| Cal. Civ. Code 1798.140(v) | CCPA definition of "personal information" |
| Va. Code 59.1-575 et seq. | Virginia Consumer Data Protection Act |
| Colo. Rev. Stat. 6-1-1301 et seq. | Colorado Privacy Act |
| Conn. Gen. Stat. 42-515 et seq. | Connecticut Data Privacy Act |
| NJ P.L. 2023, c.266 | New Jersey Data Privacy Act |
| Tex. Bus. & Com. Code 541 | Texas Data Privacy and Security Act |
| 15 USC 6801-6809 | Gramm-Leach-Bliley Act (financial privacy) |
| 15 USC 1681 et seq. | Fair Credit Reporting Act (background checks) |
| 47 USC 227 | Telephone Consumer Protection Act |
| 15 USC 7701-7713 | CAN-SPAM Act |
| PCI-DSS v4.0.1 | Payment Card Industry Data Security Standard |
| FTC Act 5 (15 USC 45) | Unfair or deceptive acts or practices |

---

# APPENDIX C: IMMEDIATE ACTION ITEMS FOR SUPERIVAN

## CRITICAL (Do This Week):

| # | Action | Agent | Priority |
|---|--------|-------|----------|
| 1 | STOP collecting CVV on paper credit card form | PF + DP | CRITICAL |
| 2 | STOP collecting card photocopies | PF + DP | CRITICAL |
| 3 | DESTROY all existing paper forms with CVV/card copies | DP | CRITICAL |
| 4 | Select PCI-compliant payment processor | PF | CRITICAL |
| 5 | Get mobile card readers for delivery crews | PF | CRITICAL |
| 6 | Stop accepting card numbers via email/text/fax | DP | CRITICAL |

## HIGH PRIORITY (Within 30 Days):

| # | Action | Agent | Priority |
|---|--------|-------|----------|
| 7 | Create written privacy policy | DP | HIGH |
| 8 | Create data breach response plan | DP | HIGH |
| 9 | Implement access code deletion policy (24hr after move) | DP | HIGH |
| 10 | Create data retention schedule (formalize as policy) | DP | HIGH |
| 11 | Background checks for all employees with data access | DP + HR | HIGH |
| 12 | NDAs for all employees | DP + HR | HIGH |
| 13 | Register for sales tax in states where required (NY, NJ, TX, etc.) | PF | HIGH |
| 14 | Fix "nonrefundable" language on CC authorization form | PF + CD | HIGH |
| 15 | Add 110% rule disclosure to written estimate | PF + CD | HIGH |
| 16 | Subcontractor data processing agreements | DP | HIGH |

## MEDIUM PRIORITY (Within 60 Days):

| # | Action | Agent | Priority |
|---|--------|-------|----------|
| 17 | Complete PCI SAQ and submit to processor | PF + DP | MEDIUM |
| 18 | Annual security awareness training for all staff | DP | MEDIUM |
| 19 | Role-based access control for CRM/dispatch systems | DP | MEDIUM |
| 20 | GPS data retention policy (90-day purge) | DP | MEDIUM |
| 21 | Reduce CC surcharge to 3% max; exempt CT/MA | PF | MEDIUM |
| 22 | Create collections process documentation | PF | MEDIUM |
| 23 | Employee termination data access revocation protocol | DP + HR | MEDIUM |

---

*This report is for informational purposes only and does not constitute legal advice. SuperIvan LLC should consult with a licensed attorney for specific legal decisions. Laws, regulations, tax rates, and PCI standards are subject to change -- verify current information before relying on this report.*

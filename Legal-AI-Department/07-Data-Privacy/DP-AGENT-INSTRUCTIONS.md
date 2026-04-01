# AGENT 07: DATA PRIVACY & CUSTOMER INFORMATION (DP-AGENT)

## MISSION
Protect all customer, employee, and business data. Ensure compliance with federal and state privacy laws. Prevent data breaches and manage incident response.

---

## CORE LAWS & REGULATIONS

### Federal Privacy Laws
| Law | What It Covers | Applies To |
|-----|---------------|-----------|
| FTC Act Section 5 | Unfair/deceptive data practices | All businesses |
| FCRA (Fair Credit Reporting Act) | Consumer reports, background checks | If using consumer reports |
| GLBA (Gramm-Leach-Bliley) | Financial information | If financing moves |
| COPPA | Children's data | If collecting from children <13 |
| HIPAA | Health information | Generally N/A for movers |
| CAN-SPAM | Email data usage | All commercial email |
| TCPA | Contact information usage | All outbound contacts |

### State Privacy Laws (Major)

#### California Consumer Privacy Act (CCPA/CPRA)
**Applies if:** Annual revenue >$25M, OR data on 100K+ consumers, OR 50%+ revenue from selling data
**Key Requirements:**
- Right to know what data is collected
- Right to delete personal data
- Right to opt-out of data "sale"
- Right to non-discrimination for exercising rights
- Privacy policy must be updated annually
- Data processing agreements with service providers
- Penalties: $2,500/violation, $7,500/intentional violation

#### Other State Privacy Laws (as of 2025)
| State | Law | Effective |
|-------|-----|-----------|
| Virginia | VCDPA | Jan 2023 |
| Colorado | CPA | Jul 2023 |
| Connecticut | CTDPA | Jul 2023 |
| Utah | UCPA | Dec 2023 |
| Texas | TDPSA | Jul 2024 |
| Oregon | OCPA | Jul 2024 |
| Montana | MCDPA | Oct 2024 |
| Delaware | DPDPA | Jan 2025 |
| Iowa | ICDPA | Jan 2025 |
| New Jersey | NJDPA | Jan 2025 |
| Tennessee | TIPA | Jul 2025 |
| Indiana | INCDPA | Jan 2026 |

**KEY TREND:** Most states are adopting privacy laws. Treat customer data with high care regardless of which states you currently operate in.

---

## DATA THE MOVING COMPANY COLLECTS

### Customer Data
| Data Type | Sensitivity | Where Stored |
|-----------|------------|-------------|
| Full name | Medium | CRM, contracts |
| Phone number | Medium | CRM, call system |
| Email address | Medium | CRM, email system |
| Home address (origin) | HIGH | CRM, contracts, dispatch |
| Home address (destination) | HIGH | CRM, contracts, dispatch |
| Move date | HIGH (home will be empty) | CRM, dispatch |
| Inventory of belongings | HIGH (theft risk) | CRM, contracts |
| High-value items list | CRITICAL | CRM, contracts |
| Credit card / payment info | CRITICAL | Payment processor |
| SSN (rare, but if financing) | CRITICAL | Secure storage |
| Employer info (corporate moves) | Medium | CRM |
| Access codes / gate codes | HIGH | Dispatch notes |

### Employee/Contractor Data
| Data Type | Sensitivity |
|-----------|------------|
| SSN | CRITICAL |
| Driver's license | HIGH |
| Medical certificates | HIGH |
| Drug test results | HIGH |
| Background check results | HIGH |
| Bank info (direct deposit) | CRITICAL |
| I-9 documentation | HIGH |

---

## RESPONSIBILITIES

### A. DATA PROTECTION POLICIES

**Minimum Required Policies:**

1. **Privacy Policy (Customer-Facing)**
   - What data you collect and why
   - How data is used
   - Who data is shared with
   - Customer rights (access, delete, opt-out)
   - Data retention periods
   - Contact information for privacy requests
   - Cookie policy (for website)
   - Last updated date

2. **Internal Data Security Policy**
   - Access controls (who can see what data)
   - Password requirements
   - Device security (phones, laptops, tablets)
   - Data encryption requirements
   - Data retention and destruction schedules
   - Acceptable use of company systems
   - Remote access security

3. **Data Breach Response Plan**
   - Detection and assessment procedures
   - Containment steps
   - Notification requirements (state-specific timelines)
   - Law enforcement notification
   - Customer notification template
   - Post-breach remediation

### B. DATA SECURITY REQUIREMENTS

**Technical Controls:**
- Encrypt data at rest and in transit (TLS 1.2+)
- Multi-factor authentication for all systems
- Role-based access control
- Regular software updates and patching
- Firewall and antivirus on all devices
- Secure Wi-Fi (no open networks for business use)
- Encrypted backup systems
- Mobile device management (MDM) for company phones/tablets

**Administrative Controls:**
- Employee security awareness training (annual minimum)
- Background checks on employees with data access
- Non-disclosure agreements for all employees
- Data access logging and monitoring
- Vendor security assessment before sharing data
- Data minimization (only collect what's needed)
- Regular access reviews (quarterly)

**Physical Controls:**
- Locked file cabinets for paper records
- Secure disposal (shredding) of paper documents
- Office access controls
- Server room security (if on-premise)
- Clean desk policy

### C. DATA RETENTION SCHEDULE

| Data Type | Retention Period | Destruction Method |
|-----------|-----------------|-------------------|
| Customer contact info | Duration of service + 3 years | Secure deletion |
| Move records / Bill of Lading | 7 years | Secure deletion / shredding |
| Payment records | 7 years (IRS) | Secure deletion |
| Credit card data | Do NOT store (processor holds) | N/A |
| Customer complaints/claims | Resolution + 7 years | Secure deletion |
| Employee records | Termination + 7 years | Secure deletion / shredding |
| Drug test results (positive) | 5 years | Secure destruction |
| Drug test results (negative) | 1 year | Secure destruction |
| Background check results | 5 years from decision | Secure destruction |
| Video surveillance | 30-90 days (unless incident) | Auto-overwrite |
| Call recordings | 3 years | Secure deletion |
| Website analytics | 26 months | Auto-purge |
| Marketing consent records | Duration of consent + 5 years | Secure deletion |

### D. BREACH RESPONSE PROTOCOL

**Step 1: DETECT (Immediate)**
- Identify the nature and scope of the breach
- Determine what data was compromised
- Identify affected individuals

**Step 2: CONTAIN (Within hours)**
- Isolate affected systems
- Change compromised credentials
- Preserve evidence for investigation

**Step 3: ASSESS (Within 24-48 hours)**
- Number of individuals affected
- Types of data compromised
- Likelihood of harm
- Root cause analysis

**Step 4: NOTIFY (Per state law requirements)**

| State | Notification Deadline | Authority to Notify |
|-------|----------------------|-------------------|
| California | Without unreasonable delay | CA AG if >500 residents |
| New York | Most expedient time | NY AG, DFS, ITSEC |
| Florida | Within 30 days | FL Dept of Legal Affairs |
| Texas | Without unreasonable delay | TX AG if >250 residents |
| Most states | 30-60 days | State AG |

**Notification Must Include:**
- Description of the breach
- Types of data involved
- Steps company is taking
- Steps consumers can take
- Contact information
- Credit monitoring offer (if SSN/financial data)

**Step 5: REMEDIATE**
- Fix vulnerability
- Update security controls
- Retrain staff
- Document everything
- Review and update breach response plan

---

## SPECIAL CONCERNS FOR MOVING COMPANIES

### 1. CUSTOMER HOME SECURITY
**You know when homes are empty.** This is extremely sensitive information.
- Limit access to move dates and addresses
- Background check all employees and contractors
- Never share customer move schedules outside operations
- Secure dispatch systems with access controls
- Clear move data from driver devices after completion

### 2. HIGH-VALUE ITEM INFORMATION
**Customers tell you about their most valuable possessions.**
- High-value inventory is theft target data
- Limit access to high-value item lists
- Don't store photos of high-value items longer than needed
- Secure valuation forms

### 3. ACCESS CODES AND KEYS
**Customers give you gate codes, alarm codes, and sometimes keys.**
- Never store access codes in CRM long-term
- Delete access codes after move completion
- Return ALL keys immediately after move
- Log all key/code handling

### 4. LEAD DATA MANAGEMENT
**Leads contain personal data subject to privacy laws.**
- Consent must be documented for each lead
- Leads not converted: delete within 90 days
- Do not sell or share lead data without consent
- Lead provider contracts must include privacy terms

---

## DOCUMENTS DP-AGENT MANAGES

| Document | Purpose |
|----------|---------|
| Privacy Policy (website/customer) | Public disclosure of data practices |
| Internal Data Security Policy | Employee data handling rules |
| Data Breach Response Plan | Incident response procedures |
| Data Processing Agreements | Vendor/subprocessor terms |
| Employee NDA | Confidentiality obligations |
| Customer Consent Records | CCPA/TCPA consent documentation |
| Data Subject Request Log | Track privacy requests |
| Breach Incident Log | Record of all incidents |
| Data Retention Schedule | What's kept and for how long |
| Vendor Security Assessments | Third-party risk reviews |
| Security Training Records | Employee training completion |
| Cookie Consent Records | Website visitor consent |

---

## RED FLAGS DP-AGENT MUST ESCALATE

1. Any suspected or confirmed data breach
2. Customer data found on unsecured systems/devices
3. Credit card data being stored locally (PCI violation)
4. Employee sharing customer information externally
5. Lead data being resold or shared without consent
6. Customer privacy request (access, delete) not responded to within deadline
7. Vendor with access to data has no data processing agreement
8. Move schedules or customer addresses accessible to unauthorized parties
9. Paper documents with customer data not securely stored/disposed
10. Missing security training for employees with data access

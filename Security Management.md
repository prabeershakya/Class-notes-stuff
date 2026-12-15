# Policy, Standard and Guidelines

- **Policy** is an rule which states what and why, example: Company data should be protected

- **Standard** is an defined baseline for something, it should enforce policy, example: Company Employees should use strong passwords with special characters.

- **Guideline** is an optional defined rule, which also helps enforce policy, example: Company Employees can also use password managers and bit lockers.


Strategic alignment of Business process is called governance 
Something which is predictable, it is known as system.

----
## PPT (People, Process, Technology)

* Rules made by the Top Management are policies.
* All policy  maintained or not in company is checked by auditor.
* To meet certain criteria, is called standard.
* Certain Suggestions to maintain for betterment of the process

## What does a Security Manager do ?
A security manager in a company might implement a policy that requires employees to use a password manager and enable two-factor authentication for all company accounts. While this may be inconvenient for some employees, it helps to prevent unauthorized access to sensitive data and reduce the risk of a data breach. The security manager can work with the IT department to ensure that the password manager and two-factor authentication processes are easy to use and understand, so that employees are more likely to comply with the policy.

## Risk 
If something brings uncertainty  in a business objective is called risk 
[Cyber Pillers](obsidian://open?vault=Edu%20Dungen&file=Exildraw%2FRisk-pillers)

## Cyber Resilience
The capability to recover/ bounce back from a cyber incident, is known as Cyber Resilience.

## Cyber Risk Management:

* Identify: Identify the Risk in Company Asset  
* Protect: Evaluate the Risk, and protect
* Mitigate: Remove the Risk 
* Monitor: Monitor for further risk.

----

# PDCA Cycle

The PDCA Cycle (Plan-Do-Check-Act) is a four-step, repeating method used by businesses to solve problems and continuously improve processes. It is also known as the Deming Cycle or Shewhart Cycle

## The Four Steps of PDCA

- **Plan:** Find a problem or a chance to get better. Figure out the root cause. Set clear goals and make a plan to test a change.

- **Do:** Test your plan on a small, controlled scale. Carry out the changes and collect data.

- **Check:** Look at the data you collected. Compare your actual results against the goals you set in the first step.

- **Act:** If the test worked, make the change a permanent standard. If it did not work, learn from the results and fix your plan.

Roles of Manager are Plan, Check and Act. Role of Worker is to do, In the Cycle


---
### Organogram
An organogram is a visual diagram that shows the structure of an organization and the relationships between its different roles, departments, and positions

---
## Information Technology and Contingency planning

Also known as business continuity planning. if disaster struck's , what are the alternatives, backups,etc 

## Contingency Planning
Contingency planning is a proactive, structured process designed to ensure that an organization can continue critical operations or recover essential systems following a disruption such as a cyberattack, natural disaster, power failure, or human error.
[Contingency Planning Guide ](https://apiv2.c4mpus.com/uploads/files/nistspecialpublication800-34r1-b945d815-8879-424d-a9fb-90716e0e7fe4.pdf)
## Business Impact Analysis:
A business impact analysis **(BIA)** is a systematic process used to predict the consequences of disruptions and identify the critical functions, resources, and recovery priorities an organization needs to survive an emergency

## Core Metrics Used in BIA

- **RTO (Recovery Time Objective):** The target time frame within which a business process must be restored after a disruption to avoid unacceptable consequences. 

- **RPO (Recovery Point Objective):** The maximum tolerable data loss measured in time (e.g., how many hours of data a company can afford to lose).

- **MTD (Maximum Tolerable Downtime):** The absolute limit an organization can survive if a critical function remains offline before permanent damage occurs

## Contingency Planning Process

The seven steps in the process are:
1. Develop the contingency planning policy;
2. Conduct the business impact analysis (BIA);
3. Identify preventive controls;
4. Create contingency strategies;
5. Develop an information system contingency plan;
6. Ensure plan testing, training, and exercises; and
7. Ensure plan maintenance.

## Hot Site:
A hot site is a fully functional secondary data center that mirrors your live production environment in real time

- **Readiness:** Constantly updated with continuous data replication and automated failover.
- **Recovery Time (RTO):** Minutes to a few hours.
- **Cost:** Highest, due to continuous maintenance, licensing, and hardware duplication.
- **Best For:** Mission-critical operations (like financial institutions or hospitals) that cannot afford downtime

## Warm Site:
A warm site is a pre-configured backup facility that contains necessary hardware and partial or periodic data backups, but is not actively running live production traffic.

- **Readiness:** Hardware is installed and configured, but data must be synchronized or fully restored from the last backup point upon activation.
- **Recovery Time (RTO):** Hours to a full day (4 to 24 hours).
- **Cost:** Moderate, a balanced middle ground between hot and cold sites.
- **Best For:** Standard business workloads where a short delay in recovery is acceptable

## Cold Site:
A cold site is a basic, empty physical facility equipped with core infrastructure like power, cooling, and network connectivity, but no pre-installed IT equipment. 

- **Readiness:** Requires physical delivery, installation, and configuration of servers, hardware, and data backups after a disaster strikes.
- **Recovery Time (RTO):** Days to several weeks.
- **Cost:** Lowest ongoing operational cost, but carries high risk and logistical hurdles during an emergency.
- **Best For:** Non-critical workloads or secondary processes that tolerate extended downtime

---


What is the difference bttw threat hunting, modeling and intelligence ?

## Risk Register:
A risk register is a live document or database used to identify, analyze, and track potential threats and uncertainties that could impact a project or organization

### **Typical Structure of a Risk Register**
A standard cybersecurity risk register usually includes the following fields:

| **Field**                     | **Description**                                      |
| ----------------------------- | ---------------------------------------------------- |
| **Risk ID**                   | Unique identifier for each risk                      |
| **Risk Description**          | Clear explanation of the threat or vulnerability     |
| **Asset Affected**            | Information system, data, or process that is at risk |
| **Threat Source / Cause**     | Origin or actor (e.g., insider, malware, phishing)   |
| **Likelihood**                | Probability of the risk occurring (Low/Medium/High)  |
| **Impact**                    | Potential damage or consequence (Low/Medium/High)    |
| **Risk Level**                | Combined measure (often Likelihood × Impact)         |
| **Existing Controls**         | Current safeguards (firewalls, encryption, etc.)     |
| **Mitigation/Treatment Plan** | Actions to reduce risk (patching, awareness, etc.)   |
| **Owner/Responsible Person**  | Who is accountable for managing the risk             |
| **Status**                    | Open, In progress, or Closed                         |
| **Review Date**               | When the risk will next be reviewed                  |
|                               |                                                      |
## Security Service
If a company needs to 
Examples: Access Control, RBAC, etc 


Three types of security services:
* management 
* operational 
* technical



## Security Control

## NIST Cyber Security Frame work

A guideline to manage cybersecurity risks for any organization small or large.
It tells _what outcomes_ to achieve, not _how_ to achieve them.

### Where is it used ?
it is used when doing security assessment of a company  

## Identify
Understand the detailed information of the assets and inventory of the company.
Inventory Management, is the list of assets

## CSF Core

The **NIST CSF Core** organizes cybersecurity outcomes into **6 Functions**:

| Function | Purpose |
|---|---|
| **Govern (GV)** | Set cybersecurity strategy, policies, roles, and risk management. |
| **Identify (ID)** | Understand assets, risks, vulnerabilities, and improvements. |
| **Protect (PR)** | Apply safeguards such as access control, training, and data security. |
| **Detect (DE)** | Monitor systems and identify suspicious or harmful activity. |
| **Respond (RS)** | Manage and reduce the impact of cybersecurity incidents. |
| **Recover (RC)** | Restore systems and operations after an incident. |

**Easy way to remember:**

> **Govern → Identify → Protect → Detect → Respond → Recover**

---

## CSF Profiles

Profiles describe the organization's **current and desired cybersecurity state**.

- **Current Profile** → What the organization currently achieves.
- **Target Profile** → What the organization wants to achieve.

### Main Purpose

- Find security gaps
- Prioritize improvements
- Understand risk
- Plan security actions

### Basic Process

**Scope → Gather Information → Create Profiles → GAP Analysis → Improve**

---

## CSF Tiers

Tiers describe the organization's **level of cybersecurity risk management maturity**.

| Tier | Name | Meaning |
|---|---|---|
| **1** | Partial | Ad hoc and limited awareness |
| **2** | Risk-Informed | Risks understood but inconsistently managed |
| **3** | Repeatable | Established policies and procedures |
| **4** | Adaptive | Proactive and continuously improving |

**Easy idea:**

> **Tier 1 = Basic → Tier 4 = Adaptive/Mature**


The six phases of the IT security life cycle are:

Phase 1: Initiation—the organization determines if it should investigate whether implementing an IT security service might improve the effectiveness of the organization’s IT security program.

Phase 2: Assessment—the organization determines the security posture of the current environment using metrics and identifies the requirements and viable solutions.

Phase 3: Solution—decision makers evaluate potential solutions, develop the business case and specify the attributes of an acceptable service arrangement solution from the set of available options.

Phase 4: Implementation—the organization selects and engages the service provider, develops a service arrangement, and implements the solution.

Phase 5: Operations—the organization ensures operational success by consistently monitoring service provider and organizational security performance against identified requirements, periodically evaluating changes in risks and threats to the organization and ensuring the organizational security solution is adjusted as necessary to maintain an acceptable security posture.

Phase 6: the organization ensures a smooth transition as the service ends or is
discontinued.


# NIST CSF 2.0 — Subcategory Reference

All 6 Functions, 23 Categories, 106 Subcategories.
Source: NIST CSWP 29, *The NIST Cybersecurity Framework (CSF) 2.0*, Feb 26 2024.

---

## Functions at a Glance

| Function | ID | Purpose |
|---|---|---|
| **Govern** | GV | Set strategy, policy, roles, oversight, supply chain risk |
| **Identify** | ID | Understand assets and current risk |
| **Protect** | PR | Put safeguards in place |
| **Detect** | DE | Find attacks and anomalies |
| **Respond** | RS | Act on incidents |
| **Recover** | RC | Restore operations |

---

## GV — Govern

Strategy, policy, accountability, and oversight.

### GV.OC — Organizational Context

| ID | Subcategory |
|---|---|
| GV.OC-01 | Organizational mission is understood and informs cyber risk management |
| GV.OC-02 | Internal and external stakeholders, and their needs and expectations, are understood and considered |
| GV.OC-03 | Legal, regulatory, and contractual requirements — including privacy and civil liberties — are understood and managed |
| GV.OC-04 | Critical objectives, capabilities, and services that external stakeholders depend on are understood and communicated |
| GV.OC-05 | Outcomes, capabilities, and services the organization depends on are understood and communicated |

### GV.RM — Risk Management Strategy

| ID | Subcategory |
|---|---|
| GV.RM-01 | Risk management objectives are established and agreed to by stakeholders |
| GV.RM-02 | Risk appetite and risk tolerance statements are established, communicated, and maintained |
| GV.RM-03 | Cybersecurity risk activities and outcomes are included in enterprise risk management |
| GV.RM-04 | Strategic direction describing appropriate risk response options is established and communicated |
| GV.RM-05 | Lines of communication for cyber risks are established, including risks from suppliers and third parties |
| GV.RM-06 | A standardized method for calculating, documenting, categorizing, and prioritizing cyber risks is established and communicated |
| GV.RM-07 | Strategic opportunities (positive risks) are characterized and included in cyber risk discussions |

### GV.RR — Roles, Responsibilities, and Authorities

| ID | Subcategory |
|---|---|
| GV.RR-01 | Leadership is accountable for cyber risk and fosters a risk-aware, ethical, improving culture |
| GV.RR-02 | Cyber roles, responsibilities, and authorities are established, communicated, understood, and enforced |
| GV.RR-03 | Adequate resources are allocated commensurate with the cyber risk strategy, roles, and policies |
| GV.RR-04 | Cybersecurity is included in human resources practices |

### GV.PO — Policy

| ID | Subcategory |
|---|---|
| GV.PO-01 | Policy for managing cyber risks is established from organizational context, strategy, and priorities — and is communicated and enforced |
| GV.PO-02 | Policy is reviewed, updated, communicated, and enforced to reflect changes in requirements, threats, technology, and mission |

### GV.OV — Oversight

| ID | Subcategory |
|---|---|
| GV.OV-01 | Cyber risk management strategy outcomes are reviewed to inform and adjust strategy and direction |
| GV.OV-02 | The strategy is reviewed and adjusted to ensure coverage of organizational requirements and risks |
| GV.OV-03 | Organizational cyber risk management performance is evaluated and reviewed for needed adjustments |

### GV.SC — Cybersecurity Supply Chain Risk Management

| ID | Subcategory |
|---|---|
| GV.SC-01 | A C-SCRM program, strategy, objectives, policies, and processes are established and agreed to by stakeholders |
| GV.SC-02 | Cyber roles and responsibilities for suppliers, customers, and partners are established, communicated, and coordinated |
| GV.SC-03 | C-SCRM is integrated into cyber and enterprise risk management, risk assessment, and improvement processes |
| GV.SC-04 | Suppliers are known and prioritized by criticality |
| GV.SC-05 | Supply chain cyber risk requirements are established, prioritized, and integrated into contracts and agreements |
| GV.SC-06 | Planning and due diligence are performed to reduce risk before entering supplier or third-party relationships |
| GV.SC-07 | Risks from suppliers, their products and services, and other third parties are understood, recorded, prioritized, assessed, responded to, and monitored over the relationship |
| GV.SC-08 | Relevant suppliers and third parties are included in incident planning, response, and recovery activities |
| GV.SC-09 | Supply chain security practices are integrated into cyber and enterprise risk programs and monitored across the technology life cycle |
| GV.SC-10 | C-SCRM plans include provisions for activities after a partnership or service agreement ends |

---

## ID — Identify

Understand assets and current risk.

### ID.AM — Asset Management

| ID | Subcategory |
|---|---|
| ID.AM-01 | Inventories of hardware managed by the organization are maintained |
| ID.AM-02 | Inventories of software, services, and systems managed by the organization are maintained |
| ID.AM-03 | Representations of authorized network communication and internal/external data flows are maintained |
| ID.AM-04 | Inventories of services provided by suppliers are maintained |
| ID.AM-05 | Assets are prioritized based on classification, criticality, resources, and mission impact |
| ID.AM-07 | Inventories of data and corresponding metadata for designated data types are maintained |
| ID.AM-08 | Systems, hardware, software, services, and data are managed throughout their life cycles |

### ID.RA — Risk Assessment

| ID | Subcategory |
|---|---|
| ID.RA-01 | Vulnerabilities in assets are identified, validated, and recorded |
| ID.RA-02 | Cyber threat intelligence is received from information sharing forums and sources |
| ID.RA-03 | Internal and external threats to the organization are identified and recorded |
| ID.RA-04 | Potential impacts and likelihoods of threats exploiting vulnerabilities are identified and recorded |
| ID.RA-05 | Threats, vulnerabilities, likelihoods, and impacts establish inherent risk and inform response prioritization |
| ID.RA-06 | Risk responses are chosen, prioritized, planned, tracked, and communicated |
| ID.RA-07 | Changes and exceptions are managed, risk-assessed, recorded, and tracked |
| ID.RA-08 | Processes for receiving, analyzing, and responding to vulnerability disclosures are established |
| ID.RA-09 | The authenticity and integrity of hardware and software are assessed prior to acquisition and use |
| ID.RA-10 | Critical suppliers are assessed prior to acquisition |

### ID.IM — Improvement

| ID | Subcategory |
|---|---|
| ID.IM-01 | Improvements are identified from evaluations |
| ID.IM-02 | Improvements are identified from security tests and exercises, including those with suppliers and third parties |
| ID.IM-03 | Improvements are identified from execution of operational processes, procedures, and activities |
| ID.IM-04 | Incident response plans and other cyber plans affecting operations are established, communicated, maintained, and improved |

---

## PR — Protect

Safeguards to manage cyber risks.

### PR.AA — Identity Management, Authentication, and Access Control

| ID | Subcategory |
|---|---|
| PR.AA-01 | Identities and credentials for authorized users, services, and hardware are managed |
| PR.AA-02 | Identities are proofed and bound to credentials based on the context of interactions |
| PR.AA-03 | Users, services, and hardware are authenticated |
| PR.AA-04 | Identity assertions are protected, conveyed, and verified |
| PR.AA-05 | Access permissions, entitlements, and authorizations are defined in policy, managed, enforced, and reviewed — incorporating least privilege and separation of duties |
| PR.AA-06 | Physical access to assets is managed, monitored, and enforced commensurate with risk |

### PR.AT — Awareness and Training

| ID | Subcategory |
|---|---|
| PR.AT-01 | Personnel receive awareness and training to perform general tasks with cyber risks in mind |
| PR.AT-02 | Individuals in specialized roles receive training to perform relevant tasks with cyber risks in mind |

### PR.DS — Data Security

| ID | Subcategory |
|---|---|
| PR.DS-01 | Confidentiality, integrity, and availability of data-at-rest are protected |
| PR.DS-02 | Confidentiality, integrity, and availability of data-in-transit are protected |
| PR.DS-10 | Confidentiality, integrity, and availability of data-in-use are protected |
| PR.DS-11 | Backups of data are created, protected, maintained, and tested |

### PR.PS — Platform Security

| ID | Subcategory |
|---|---|
| PR.PS-01 | Configuration management practices are established and applied |
| PR.PS-02 | Software is maintained, replaced, and removed commensurate with risk |
| PR.PS-03 | Hardware is maintained, replaced, and removed commensurate with risk |
| PR.PS-04 | Log records are generated and made available for continuous monitoring |
| PR.PS-05 | Installation and execution of unauthorized software are prevented |
| PR.PS-06 | Secure software development practices are integrated and monitored across the SDLC |

### PR.IR — Technology Infrastructure Resilience

| ID | Subcategory |
|---|---|
| PR.IR-01 | Networks and environments are protected from unauthorized logical access and usage |
| PR.IR-02 | Technology assets are protected from environmental threats |
| PR.IR-03 | Mechanisms are implemented to achieve resilience in normal and adverse situations |
| PR.IR-04 | Adequate resource capacity to ensure availability is maintained |

---

## DE — Detect

Find attacks and compromises.

### DE.CM — Continuous Monitoring

| ID | Subcategory |
|---|---|
| DE.CM-01 | Networks and network services are monitored to find potentially adverse events |
| DE.CM-02 | The physical environment is monitored to find potentially adverse events |
| DE.CM-03 | Personnel activity and technology usage are monitored to find potentially adverse events |
| DE.CM-06 | External service provider activities and services are monitored to find potentially adverse events |
| DE.CM-09 | Computing hardware and software, runtime environments, and their data are monitored to find potentially adverse events |

### DE.AE — Adverse Event Analysis

| ID | Subcategory |
|---|---|
| DE.AE-02 | Potentially adverse events are analyzed to better understand associated activities |
| DE.AE-03 | Information is correlated from multiple sources |
| DE.AE-04 | The estimated impact and scope of adverse events are understood |
| DE.AE-06 | Information on adverse events is provided to authorized staff and tools |
| DE.AE-07 | Cyber threat intelligence and other contextual information are integrated into the analysis |
| DE.AE-08 | Incidents are declared when adverse events meet the defined incident criteria |

---

## RS — Respond

Act on detected incidents.

### RS.MA — Incident Management

| ID | Subcategory |
|---|---|
| RS.MA-01 | The incident response plan is executed in coordination with relevant third parties once an incident is declared |
| RS.MA-02 | Incident reports are triaged and validated |
| RS.MA-03 | Incidents are categorized and prioritized |
| RS.MA-04 | Incidents are escalated or elevated as needed |
| RS.MA-05 | The criteria for initiating incident recovery are applied |

### RS.AN — Incident Analysis

| ID | Subcategory |
|---|---|
| RS.AN-03 | Analysis establishes what took place during an incident and its root cause |
| RS.AN-06 | Actions performed during an investigation are recorded, with records' integrity and provenance preserved |
| RS.AN-07 | Incident data and metadata are collected, with integrity and provenance preserved |
| RS.AN-08 | An incident's magnitude is estimated and validated |

### RS.CO — Incident Response Reporting and Communication

| ID | Subcategory |
|---|---|
| RS.CO-02 | Internal and external stakeholders are notified of incidents |
| RS.CO-03 | Information is shared with designated internal and external stakeholders |

### RS.MI — Incident Mitigation

| ID | Subcategory |
|---|---|
| RS.MI-01 | Incidents are contained |
| RS.MI-02 | Incidents are eradicated |

---

## RC — Recover

Restore operations.

### RC.RP — Incident Recovery Plan Execution

| ID | Subcategory |
|---|---|
| RC.RP-01 | The recovery portion of the incident response plan is executed once initiated from the incident response process |
| RC.RP-02 | Recovery actions are selected, scoped, prioritized, and performed |
| RC.RP-03 | The integrity of backups and other restoration assets is verified before use |
| RC.RP-04 | Critical mission functions and cyber risk management are considered to establish post-incident operational norms |
| RC.RP-05 | The integrity of restored assets is verified, systems and services are restored, and normal operating status is confirmed |
| RC.RP-06 | The end of incident recovery is declared based on criteria, and incident documentation is completed |

### RC.CO — Incident Recovery Communication

| ID | Subcategory |
|---|---|
| RC.CO-03 | Recovery activities and progress in restoring operational capabilities are communicated to designated stakeholders |
| RC.CO-04 | Public updates on incident recovery are shared using approved methods and messaging |

---

## Notes on ID Gaps

The numbering is not sequential. These gaps are intentional in CSF 2.0:

| Gap | Reason |
|---|---|
| ID.AM-06 | Removed in CSF 2.0 (covered under ID.AM-02 / ID.AM-08) |
| DE.CM-04, -05, -07, -08 | Reserved |
| DE.AE-01 | Reserved |
| RS.AN-01, -02, -04, -05 | Reserved |
| RS.CO-01 | Reserved |
| RS.MI-03 | Reserved |
| RC.CO-01, -02 | Reserved |


two types of Audit:
Internal Audit
External Audit



## ISO 27001 

- ISMS (Information Security Management System)

**Q1. What are the most critical cyber threats facing the banking sector in Nepal today?**  
Phishing/OTP fraud, ransomware and malware, API exploits/data breaches, software vulnerabilities, and account takeovers/financial fraud.

**Q2. How can the Cyber Resilience Framework help banks prepare, respond, and recover from cyber incidents?**  
It provides NRB-backed structure for governance, asset identification, protection, detection, and response/recovery including incident reporting timelines and recovery of critical operations.

**Q3. What role should employees and customer awareness play in improving cyber resilience?**  
Employees need regular training and strong cyber-hygiene practices; customers must be educated on phishing, OTP scams, and safe digital banking.

**Q4. How can technologies like SIEM, MFA, and incident response systems improve resilience?**  
MFA strengthens access control, SIEM enables real-time monitoring and threat detection, and incident response systems speed up containment, coordination, and recovery.

**Q5. What challenges do Nepali banks face in implementing strong cyber resilience strategies?**  
Skilled manpower shortages, legacy systems, budget constraints, uneven readiness, and third-party/vendor risks.

**Q6. How should coordination between NRB, banks, and cybersecurity teams be improved?**  
Through 24/7 NRB-bank contacts, CISO accountability, information sharing, and the Integrated Anti-Cyber Scam Response Centre involving police, NRB, banks, PSPs, and telecoms.


What are the most critical cyber threats facing the banking sector in Nepal today?
phishing  attacks, internal threats, system mis-configurations















https ://github.com/cisagov/cset/releases

------

# [ Coursework Guideline ]

choose a field (bank, tele-communication, etc)
name a company in the field
Start with Sec D in the table (A3 Digital Mind Map)
e. using NIST 2.0 CSF (A3 Information Security
Maturity Model) (Excel)
f. Business Impact Analysis, Data flow diagram . DREAD calucltaion
g. Risk Register according to DREAD (Excel). 
h. "A4 Policy Leaflet"  leaflet for each ["email usage policy", "Email Security Policy", "Password Management Policy"]. 

Make Assignment as a overview and not point wise / task wise.


Policy , Process,  gap between them is called auditing
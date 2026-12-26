# Framework domains and IDs

Verified = confirmed against public sources in the rebuild session. "Unverified" = from memory; confirm against the standard before citing.

## ISO/IEC 27001:2022
Annex A control titles verified against https://www.isms.online/iso-27001/annex-a-2022/ (93 controls: 37/8/14/34). Confirm wording against the licensed standard. Use 2022 IDs such as A.5.15, never 2013 IDs such as A.9.1.1. ISMS clauses 4-10 (context, leadership, planning, support, operation, performance evaluation, improvement) are separate from Annex A; the Statement of Applicability, risk treatment, internal audit and management review are core evidence.

### A.5 Organizational (37)
5.1 Policies for information security | 5.2 Roles and responsibilities | 5.3 Segregation of duties | 5.4 Management responsibilities | 5.5 Contact with authorities | 5.6 Contact with special interest groups | 5.7 Threat intelligence (new) | 5.8 InfoSec in project management | 5.9 Inventory of information and other assets | 5.10 Acceptable use | 5.11 Return of assets | 5.12 Classification | 5.13 Labelling | 5.14 Information transfer | 5.15 Access control | 5.16 Identity management | 5.17 Authentication information | 5.18 Access rights | 5.19 Supplier relationships | 5.20 Supplier agreements | 5.21 ICT supply chain | 5.22 Monitoring, review and change of supplier services | 5.23 Cloud services (new) | 5.24 Incident management planning | 5.25 Assessment and decision on events | 5.26 Response to incidents | 5.27 Learning from incidents | 5.28 Collection of evidence | 5.29 Security during disruption | 5.30 ICT readiness for business continuity (new) | 5.31 Legal, statutory, regulatory, contractual requirements | 5.32 Intellectual property | 5.33 Protection of records | 5.34 Privacy and PII protection | 5.35 Independent review | 5.36 Compliance with policies and standards | 5.37 Documented operating procedures

### A.6 People (8)
6.1 Screening | 6.2 Terms of employment | 6.3 Awareness, education, training | 6.4 Disciplinary process | 6.5 Responsibilities after termination or change | 6.6 Confidentiality/NDAs | 6.7 Remote working | 6.8 Event reporting

### A.7 Physical (14)
7.1 Physical perimeters | 7.2 Physical entry | 7.3 Securing offices and facilities | 7.4 Physical security monitoring (new) | 7.5 Physical and environmental threats | 7.6 Working in secure areas | 7.7 Clear desk and clear screen | 7.8 Equipment siting | 7.9 Off-premises assets | 7.10 Storage media | 7.11 Supporting utilities | 7.12 Cabling | 7.13 Equipment maintenance | 7.14 Secure disposal or re-use

### A.8 Technological (34)
8.1 User endpoint devices | 8.2 Privileged access rights | 8.3 Information access restriction | 8.4 Access to source code | 8.5 Secure authentication | 8.6 Capacity management | 8.7 Malware protection | 8.8 Technical vulnerability management | 8.9 Configuration management (new) | 8.10 Information deletion (new) | 8.11 Data masking (new) | 8.12 Data leakage prevention (new) | 8.13 Information backup | 8.14 Redundancy | 8.15 Logging | 8.16 Monitoring activities (new) | 8.17 Clock synchronization | 8.18 Privileged utility programs | 8.19 Software installation | 8.20 Network security | 8.21 Network services security | 8.22 Network segregation | 8.23 Web filtering (new) | 8.24 Cryptography | 8.25 Secure development life cycle | 8.26 Application security requirements | 8.27 Secure architecture principles | 8.28 Secure coding (new) | 8.29 Security testing | 8.30 Outsourced development | 8.31 Environment separation | 8.32 Change management | 8.33 Test information | 8.34 Protection during audit testing

## SOC 2 (2017 Trust Services Criteria, 2022 points of focus)
Verified series: CC1 Control environment, CC2 Communication and information, CC3 Risk assessment, CC4 Monitoring activities, CC5 Control activities, CC6 Logical and physical access, CC7 System operations, CC8 Change management, CC9 Risk mitigation.
Verified: Security (Common Criteria) is mandatory. Optional: A1 Availability (A1.1-A1.3), C1 Confidentiality (C1.1-C1.2), PI1 Processing integrity (PI1.1-PI1.5), Privacy P1-P8.
Note: AICPA published an exposure draft of revised criteria (Oct 2026); current examinations use 2017 criteria. Type I = design at a date; Type II = operating effectiveness over a period.
Sub-criterion IDs for CC1-CC5 (AICPA numbering, stable): CC1.1-CC1.5 control environment (integrity and ethics, board oversight, structure and authority, competence, accountability); CC2.1-CC2.3 information and communication (quality information, internal communication, external communication); CC3.1-CC3.4 risk assessment (objectives, risk identification and analysis, fraud risk, change assessment); CC4.1-CC4.2 monitoring (ongoing evaluations, communicating deficiencies); CC5.1-CC5.3 control activities (selecting controls, technology controls, policies and procedures).
Sub-criterion IDs for CC6-CC9 (AICPA numbering, stable): CC6.1 Logical access security; CC6.2 User registration and authorization; CC6.3 Role-based access and removal; CC6.4 Physical access; CC6.5 Disposal of assets; CC6.6 External threats to the system boundary; CC6.7 Movement and removal of information; CC6.8 Malicious software; CC7.1 Detect configuration changes and new vulnerabilities; CC7.2 Monitor for anomalies; CC7.3 Evaluate events as incidents; CC7.4 Respond to incidents; CC7.5 Recover from incidents; CC8.1 Change management; CC9.1 Business disruption risk; CC9.2 Vendor and partner risk. Titles are paraphrased from secondary sources; confirm exact wording in AICPA TSP 100.

## PCI DSS v4.0.1
Verified: 12 requirements, unchanged by v4.0.1 (no new or deleted requirements). R1 Install and maintain network security controls. R2 Apply secure configurations to all system components.
Unverified titles: R3 Protect stored account data; R4 Protect cardholder data with strong cryptography during transmission over open, public networks; R5 Protect all systems and networks from malicious software; R6 Develop and maintain secure systems and software; R7 Restrict access by business need to know; R8 Identify users and authenticate access; R9 Restrict physical access to cardholder data; R10 Log and monitor all access; R11 Test security of systems and networks regularly; R12 Support information security with organizational policies and programs.
Unverified sub-requirements (commonly cited): 6.4.3 and 11.6.1 payment page scripts and tamper detection; 8.4.2 MFA into the CDE; 11.4 penetration testing; 12.10 incident response.

## HIPAA Security Rule (45 CFR Part 164, Subpart C)
Verified sections: 164.308 Administrative safeguards (security management process 164.308(a)(1), workforce security, information access management, awareness and training, incident procedures, contingency plan, evaluation, business associate contracts 164.308(b)); 164.310 Physical (facility access, workstation use, workstation security, device and media controls); 164.312 Technical (access control, audit controls, integrity, person or entity authentication, transmission security); 164.314 Organizational (BA contracts, group health plans); 164.316 Policies and documentation.
Verified: implementation specifications are Required or Addressable; risk analysis is part of the security management process.
Note: proposed rule changes are not in force unless verified.

## GDPR (Regulation (EU) 2016/679)
Article titles verified at https://gdpr-info.eu/ .
- Art. 5 Principles (lawfulness, purpose limitation, minimization, accuracy, storage limitation, integrity and confidentiality, accountability)
- Art. 6 Lawfulness of processing | Art. 7 Conditions for consent
- Art. 12 Transparent information and modalities | Art. 13 and 14 Information to be provided (collected from, or not obtained from, the data subject)
- Art. 15 Access | 16 Rectification | 17 Erasure | 18 Restriction | 19 Notification of recipients | 20 Portability | 21 Object | 22 Automated decision-making and profiling
- Art. 25 Data protection by design and by default
- Art. 28 Processor (contract required) | Art. 30 Records of processing activities
- Art. 32 Security of processing
- Art. 33 Breach notification to supervisory authority: 33(1) without undue delay and, where feasible, within 72 hours of becoming aware (verified), 33(2) processor notifies controller, 33(3) content, 33(4) phased notice, 33(5) documentation | Art. 34 Communication to data subject (34(1) high risk, 34(3) exceptions) | Art. 56 lead supervisory authority (one-stop-shop)
- Art. 35 Data protection impact assessment | Art. 37 Designation of the DPO
- Art. 44 General principle for transfers (also see Arts. 45 to 49 for adequacy, safeguards, derogations)
- Art. 83 Administrative fines (unverified here)

Technical-control mapping: Art. 32 (encryption, pseudonymization, resilience, testing), Art. 25 (privacy by design), Art. 30 (data inventory), Art. 33 (incident response), Art. 28 (vendor contracts). Whether GDPR applies and which lawful basis fits are legal questions: refer to counsel/DPO.

## NIST CSF 2.0
Verified functions: Govern (GV), Identify (ID), Protect (PR), Detect (DE), Respond (RS), Recover (RC). Verified categories: GV.OC, GV.RM, GV.RR, GV.PO, ID.AM.
Unverified categories: GV.OV, GV.SC; ID.RA, ID.IM; PR.AA, PR.AT, PR.DS, PR.PS, PR.IR; DE.CM, DE.AE; RS.MA, RS.AN, RS.CO, RS.MI; RC.RP, RC.CO. Category totals vary by source; confirm in the NIST document.
Cross-mapping to SP 800-53 Rev. 5 or other catalogs: approximate only.


# Zoho CRM Implementation & Operational Transformation

> Designing a structured CRM operating model for customer identification, data integrity, investigation management and operational scalability in the Australian energy sector.

**Author:** Aneeba Malik  
**Project period:** 2025  
**Role:** Internal CRM Implementation Owner | Operations Analyst  
**Industry:** Energy & Utilities  
**Project type:** Real-world implementation retrospective

---

## 1. Executive Summary

In 2025, I was entrusted with the implementation of a Zoho CRM solution supporting customer identification and verification operations within the Australian energy sector.

The business needed a structured system to consolidate incoming account data, manage unidentified customers, coordinate investigations, track communications and improve operational visibility.

My responsibilities covered CRM architecture, implementation coordination, customization, business requirements, vendor management and operational documentation.

According to my 2024–2025 performance review, the end-to-end implementation was completed in under 30 days, despite my having no previous Zoho CRM experience.

This work was undertaken alongside my existing operational responsibilities.

| Project dimension | Scope |
|---|---|
| Implementation period | Under 30 days, as recorded in my performance review |
| CRM platform | Zoho CRM |
| Industry | Australian energy and utilities |
| Data sources | Daily and weekly structured files |
| Communications | Twilio integration coordination |
| Operating model | Investigation, verification and customer onboarding |
| Delivery model | Internal implementation ownership and vendor collaboration |

---

## 2. Business Problem

The organization received recurring data about energy service locations where the responsible customer was not always identified.

These records required investigation, validation, enrichment and follow-up before they could progress toward customer verification and onboarding.

The operating model needed to address several challenges:

- Fragmented account and service-location information.
- Multiple source files with different update frequencies.
- Unidentified customers requiring investigation.
- Inconsistent visibility of investigation progress.
- Communication and follow-up tracking requirements.
- Workload distribution across operational teams.
- Limited centralized performance visibility.
- The need for repeatable procedures and data quality controls.

The objective was to transform this activity into a structured, traceable CRM operating model.

---

## 3. My Responsibilities

I operated as the internal execution owner for the CRM initiative, working across business operations, system requirements and external implementation support.

My responsibilities included:

- Translating operational requirements into CRM functionality.
- Defining the required customer and investigation information.
- Coordinating CRM architecture and customization.
- Developing structured operational workflows.
- Coordinating with Zoho implementation vendors.
- Supporting communications integration planning.
- Coordinating Twilio vendor selection and integration requirements.
- Developing operational documentation and internal guides.
- Supporting data integrity and process standardization.
- Maintaining existing operational delivery responsibilities.

The implementation was collaborative. External vendor responsibilities included technical development, testing and deployment.

---

## 4. Solution Architecture

The documented solution design consolidated two recurring source files with internally generated investigation information.

The following diagram is a simplified reconstruction of the historical requirements.

```mermaid
flowchart TD
    A["Daily account data"] --> C["Data matching and validation"]
    B["Weekly service-location data"] --> C
    C --> D{"Record matched?"}
    D -->|Yes| E["Consolidated CRM record"]
    D -->|No| F["Exception review"]
    F --> C
    E --> G["Customer identification"]
    G --> H["Investigation and enrichment"]
    H --> I["Communication and follow-up"]
    I --> J["Verification and onboarding"]
    E --> K["Operational reporting"]
    H --> K
    J --> K

    style E fill:#2563eb,color:#fff,stroke:#1d4ed8
    style J fill:#059669,color:#fff,stroke:#047857
    style F fill:#b45309,color:#fff,stroke:#92400e
```

### Architecture objectives

- Establish a consolidated operational record.
- Preserve account and service-location identifiers.
- Support controlled investigation and enrichment.
- Improve visibility of ownership and next actions.
- Provide a foundation for workflow automation and reporting.

---

## 5. Data Integration and Field Mapping

The documented architecture used two primary data sources.

| Source | Frequency | Purpose |
|---|---|---|
| Account metadata | Daily | Account identity, product, network and account information |
| Service-location data | Weekly | Address information and updated account status |
| Internal CRM data | Ongoing | Investigation findings, ownership, contact details and communication |

The matching design used Account Number or NMI/MIRN, subject to appropriate exception handling.

NMI and MIRN are identifiers associated with electricity and gas service locations.

Identifiers were specified as text fields to preserve their original formatting and checksum characters.

### Representative field mapping

The following is an anonymized subset of the documented schema.

| Field | Source | Data type |
|---|---|---|
| Account Number | Daily file | Text |
| Previous Account Number | Internal | Text |
| Account Name | Daily file | Text |
| Product Type | Daily file | Picklist |
| Account Status | Daily file | Picklist |
| Account Start Date | Daily file | Date-time |
| Service Identifier | Daily file | Text |
| Supply Address | Weekly file | Text |
| Latest Status | Weekly file | Picklist |
| Investigation Status | Internal | Picklist |
| Usage Classification | Internal | Picklist |
| Contact Name | Internal | Text |
| Assigned To | Internal | CRM user lookup |
| Investigation Date | Internal | Date |
| Investigation Summary | Internal | Multiline text |

The design distinguished externally supplied account information from internally maintained investigation findings.

---

## 6. Conceptual Data Model

The following entity relationship diagram demonstrates the intended relationship between service-location information, account records and operational activity.

It is a conceptual reconstruction, not an export of the original Zoho database.

```mermaid
erDiagram
    SERVICE_LOCATION ||--o{ ACCOUNT : associated_with
    ACCOUNT ||--o{ INVESTIGATION : requires
    ACCOUNT ||--o{ COMMUNICATION : records
    ACCOUNT ||--o{ TASK : generates
    CRM_USER ||--o{ INVESTIGATION : owns
    CRM_USER ||--o{ TASK : assigned_to

    SERVICE_LOCATION {
        string service_identifier
        string supply_address
        string product_type
    }

    ACCOUNT {
        string account_number
        string account_status
        datetime account_start_date
    }

    INVESTIGATION {
        string investigation_status
        date investigation_date
        string summary
    }

    COMMUNICATION {
        string channel
        string outcome
        datetime activity_date
    }

    TASK {
        string task_type
        string task_status
    }

    CRM_USER {
        string user_id
        string role
    }
```

---

## 7. Investigation Lifecycle

The operational workflow supported the identification and verification of customers associated with service locations.

```mermaid
flowchart TD
    A["Unknown customer"] --> B["Assign investigation"]
    B --> C["Review account and service history"]
    C --> D["Research and enrich record"]
    D --> E{"Customer identified?"}
    E -->|No| F["Continue investigation or escalate"]
    F --> C
    E -->|Yes| G["Contact and verify customer"]
    G --> H{"Verified and onboarded?"}
    H -->|No| I["Follow-up or exception review"]
    I --> G
    H -->|Yes| J["Win - verified customer"]

    style A fill:#475569,color:#fff
    style J fill:#059669,color:#fff
```

Investigation activity was supported by structured information relating to:

- Account and service history.
- Property and occupancy information.
- Usage classification.
- Customer and third-party contact information.
- Investigation ownership.
- Communication history.
- Investigation findings and escalation requirements.

### Investigation status model

| Status | Operational meaning |
|---|---|
| New | Investigation has not started |
| In Progress | Investigation is underway |
| Completed | Investigation work has been completed |
| Escalated | Further specialist or management review is required |

Investigation completion and successful customer onboarding are distinct outcomes.

---

## 8. Workflow Automation Design

A key requirement was to connect investigation findings with communication and follow-up activity.

The documented scope specified automated task creation when an unidentified customer record was updated to Active.

```mermaid
flowchart TD
    A["Unknown customer record"] --> B["Status updated to Active"]
    B --> C["Create follow-up call task"]
    C --> D["Assign task to sales user"]
    D --> E["Complete call and log outcome"]
    E --> F{"Customer verified?"}
    F -->|Yes| G["Progress toward onboarding"]
    F -->|No| H["Create additional follow-up task"]
    H --> D
    G --> I["Win after verification and onboarding"]

    style C fill:#2563eb,color:#fff
    style H fill:#b45309,color:#fff
    style I fill:#059669,color:#fff
```

### Representative automation specification

| Component | Documented requirement |
|---|---|
| Trigger | Unknown customer status updated to Active |
| Action | Create follow-up call task |
| Assignment | Sales team member |
| Task information | Account, address and contact details |
| Outcome tracking | Record whether the call was completed |
| Follow-up | Create another task if verification is unsuccessful |
| Visibility | Shared task view or dashboard |

This illustrates how operational findings can initiate the next business action without relying entirely on manual reminders.

The original rule configurations and execution logs are no longer available for independent inspection.

---

## 9. CRM Record Demonstration

The following record uses entirely synthetic information to demonstrate how the documented field structure supports operational work.

### Account overview

| Field | Demonstration value |
|---|---|
| Account Number | DEMO-10001 |
| Account Name | Unknown Customer |
| Product Type | Electricity |
| Supply Address | 10 Example Street |
| Service Identifier | DEMO-NMI-001 |
| Investigation Status | In Progress |
| Usage Classification | Significant |
| Assigned To | Demo Analyst |
| Current Property Status | Active |

### Investigation information

| Field | Demonstration value |
|---|---|
| Suspected Occupier Category | SME |
| New Contact Name | Example Business |
| Investigation Summary | Potential occupier identified; verification pending |
| Next operational action | Follow-up call |
| Customer outcome | Not yet verified |

This demonstration is not an original CRM screenshot and contains no real customer information.

---

## 10. Data Quality and Governance

The documented implementation requirements included controls for maintaining reliable CRM information.

| Control area | Design requirement |
|---|---|
| Record matching | Match incoming account and service identifiers |
| Exception handling | Review unmatched records |
| Import validation | Check required fields and invalid information |
| Error visibility | Maintain import error information |
| Unknown customer classification | Apply consistent identification criteria |
| Access management | Define Admin, Team Member and Viewer roles |
| Sensitive actions | Restrict record deletion to administrators |
| Data continuity | Schedule periodic data exports |
| Documentation | Maintain consistent operational procedures |

These controls were intended to support data reliability, operational accountability and maintainability.

---

## 11. Reporting and Performance Management

The reporting requirements focused on operational throughput, customer identification and communication effectiveness.

### KPI framework

| KPI | Business question |
|---|---|
| New unknown customers | How much new investigation work is entering the system? |
| Open investigations | What remains unresolved? |
| Verification turnaround | How long does identification and verification take? |
| Unknown-to-Win conversion | What proportion of eligible records reach successful onboarding? |
| Communication activity | How much outreach is required? |
| Pending follow-ups | Which records require further action? |
| Common delays | Where are operational bottlenecks occurring? |

### Illustrative operational dashboard

The following diagram uses synthetic values solely to demonstrate the intended reporting model.

```mermaid
pie showData
    title Demo Investigation Portfolio - 100 Records
    "New" : 20
    "In Progress" : 35
    "Completed" : 35
    "Escalated" : 10
```

These figures are illustrative and do not represent historical company performance.

---

## 12. Vendor Coordination and Implementation Governance

The project involved translating business requirements into a deliverable CRM solution while coordinating external implementation support.

The documented delivery framework included:

- Functional requirements and scope definition.
- Vendor communication and coordination.
- CRM access and data requirements.
- Implementation documentation.
- User acceptance testing requirements.
- Deployment acceptance criteria.
- Post-deployment support arrangements.
- Data confidentiality requirements.
- Administrative access and system handover.

The original scope distinguished internal business ownership from external technical delivery responsibilities.

This experience developed my ability to bridge operational needs and technical implementation.

---

## 13. Operational Documentation and Enablement

CRM implementation was supported by broader process documentation and operational standardization.

My work included developing guidance for:

- Account and service-location investigation.
- Address and identifier validation.
- Customer information enrichment.
- Usage-related investigation scenarios.
- Communication and activity logging.
- Exception identification and escalation.
- Consistent investigation notes.
- Operational knowledge transfer.

The purpose was to make operational work repeatable, understandable and less dependent on individual knowledge.

---

## 14. Implementation Outcomes

My 2024–2025 performance review records the following outcomes:

- End-to-end Zoho CRM implementation completed in under 30 days.
- CRM architecture, customization and vendor coordination responsibilities undertaken alongside existing operational work.
- Core CRM and SOP foundations established.
- Reusable operational documentation developed.
- Vendor coordination channels established for CRM and communications requirements.
- Continued delivery of high-volume investigation and data integrity responsibilities.

The implementation provided a foundation for structured customer investigation, operational visibility and future automation.

Historical CRM exports, production screenshots and feature-level acceptance records are no longer available. Consequently, this retrospective does not claim independently verified automation execution rates, quantified efficiency improvements or measured financial returns.

---

## 15. Transferable Skills

This project demonstrates experience relevant to:

| Professional area | Demonstrated capability |
|---|---|
| CRM Operations | CRM architecture and operational customization |
| Revenue Operations | Connecting identification, outreach and conversion processes |
| Business Analysis | Requirements definition and process mapping |
| Data Operations | Field mapping, record matching and data integrity |
| Systems Implementation | Vendor coordination and delivery ownership |
| Automation Design | Trigger, action and follow-up logic |
| Operational Governance | Access controls, exceptions and documentation |
| Reporting | KPI definition and performance visibility |
| Implementation Consulting | Translating business requirements into system functionality |

---

## 16. Evidence and Reconstruction Notice

This case study is based on retained historical business process documentation, CRM implementation requirements and my professional performance review.

The original Zoho environment is no longer accessible following its retirement.

All diagrams are simplified retrospective reconstructions. Demonstration records and dashboard figures are synthetic.

Confidential customer data, internal commercial terms, proprietary documents and identifying client information have been excluded.

Documented requirements are distinguished from reported implementation outcomes.

---

**Aneeba Malik**

CRM Systems | Revenue Operations | Business Operations | Process Improvement

[Return to Portfolio](../README.md)

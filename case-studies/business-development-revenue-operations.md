# Business Development & Revenue Operations

> Turning prospect research, outreach and follow-up into a structured commercial operating model for a B2B talent services initiative.

**Author:** Aneeba Malik  
**Role:** Operations Analyst | Business Development Process Owner  
**Project type:** Historical work retrospective  
**Domain:** B2B Services | CRM | Sales Operations

---

## 1. Overview

I supported a B2B talent services initiative targeting companies hiring technology professionals.

My contribution combined practical business development activity with the design of a repeatable sales operating model: identifying prospects, researching decision-makers, conducting outreach, structuring CRM stages and documenting the journey from initial contact to delivery handover.

This case study separates work I performed from the broader operating model I proposed. It does not claim that every designed process was deployed or that the initiative achieved validated commercial scale.

## 2. Business Challenge

The initiative needed a consistent way to answer:

- Which companies should we approach?
- Who is the appropriate decision-maker?
- What makes a prospect worth prioritizing?
- What happened during previous contact?
- What action should happen next?
- When should a prospect move forward or leave the pipeline?
- What information should transfer to delivery after a sale?

Research, messaging, CRM tracking and follow-up needed to operate as one coordinated process.

## 3. My Contribution

| Workstream | My contribution | Evidence boundary |
|---|---|---|
| Market research | Researched target companies, hiring needs and international markets | Historical activity described in my review |
| Prospect databases | Built and researched targeted prospect lists | Original private databases are not published |
| Outreach | Conducted outbound calls, emails, LinkedIn outreach and follow-ups | No audited send or conversion totals claimed |
| Messaging | Developed scripts, email formats and follow-up approaches | Internal scripts are not reproduced |
| CRM design | Designed stages, workflows, reporting and follow-up structure in a personal Zoho environment | Original configuration is no longer available |
| Process documentation | Created an end-to-end acquisition process map and business development playbook | Documents establish design, not deployment of every component |
| Integration planning | Mapped Zoho Flow, Twilio and analytics requirements | Planning and coordination, not proof of live integrations |
| Market feedback | Collected prospect responses and surfaced buying concerns | Qualitative feedback, not validated product-market fit |

## 4. Operating Model

The following is a simplified reconstruction of the documented process.

```mermaid
flowchart TD
    A["Target market and buyer profile"] --> B["Research companies and contacts"]
    B --> C["Qualify and prioritize"]
    C --> D["Conduct relevant outreach"]
    D --> E{"Response received?"}
    E -->|No| F["Review follow-up or close"]
    F --> D
    E -->|Yes| G["Assess fit and buying needs"]
    G --> H{"Suitable opportunity?"}
    H -->|No| I["Record reason and disposition"]
    H -->|Yes| J["Discovery and proposal"]
    J --> K["Commercial decision"]
    K --> L["Delivery handover if won"]
```

The full journey represents the operating model I designed. It is not a claim that every stage was reached by actual prospects.

## 5. Targeting and Qualification

The original acquisition plan focused on technology businesses with relevant hiring needs and identifiable decision-makers.

I connected market research with practical outreach preparation rather than treating a contact list as a finished sales pipeline.

| Qualification dimension | Business question |
|---|---|
| Company fit | Does the company match the intended service audience? |
| Hiring signal | Is there evidence of a relevant hiring need? |
| Buyer relevance | Can this person influence or own the decision? |
| Service fit | Could the proposed delivery model address the need? |
| Timing | Is the opportunity relevant now or later? |
| Constraints | Are location, procurement or legal requirements a barrier? |
| Contact route | Is there a suitable professional channel for outreach? |

These are reconstructed qualification considerations, not a historical scoring algorithm.

## 6. Research-to-Outreach Handoff

Useful prospect research needs to support an informed conversation.

A practical research record should explain why the prospect is relevant, which contact route is appropriate and what the next action should be.

### Synthetic demonstration record

| Field | Example |
|---|---|
| Prospect ID | DEMO-P001 |
| Company | Example Workflow Ltd |
| Contact | Demo Operations Director |
| Email | director@example.com |
| Hiring signal | Public vacancy for a technical role |
| Research note | Assess whether external delivery support is relevant |
| Pipeline stage | Cold |
| Owner | Demo Analyst |
| Next action | Send a tailored introduction |
| Outcome | Not yet contacted |

This example is newly created for the portfolio. It is not an export of the historical CRM.

## 7. Outreach Execution

My historical work included calls, emails, LinkedIn outreach and follow-ups.

I developed messaging for different situations, including introductions, post-call follow-ups, prospect re-engagement and low-commitment offers.

The operational purpose was to connect the message to the prospect's context and preserve the result for the next interaction.

```mermaid
flowchart TD
    A["Review prospect context"] --> B["Choose suitable channel and message"]
    B --> C["Complete outreach"]
    C --> D["Record response or outcome"]
    D --> E{"Further action appropriate?"}
    E -->|Yes| F["Assign next action and date"]
    E -->|No| G["Record closure or restriction"]
    F --> A
```

### Communication principles

- Use a relevant reason for contacting the prospect.
- Make the requested next step clear.
- Record meaningful responses and objections.
- Avoid treating silence as buying interest.
- Respect requests to stop contact.
- Reassess follow-up when fit or timing changes.

These principles explain the reconstructed approach without publishing internal scripts or confidential sequences.

## 8. CRM Pipeline Design

The acquisition process map specified the following stages.

| Stage | Intended meaning |
|---|---|
| Cold | Prospect identified; meaningful engagement not established |
| Warm | Engagement indicates possible interest |
| Call Booked | A conversation has been scheduled |
| Proposal Sent | A relevant proposal has been shared |
| Closed Won | Commercial agreement reached |
| Closed Lost | Opportunity closed without agreement |

The stage names come from the historical process map. The descriptions clarify their intended operational use.

### Reconstructed transition model

```mermaid
stateDiagram-v2
    [*] --> Cold
    Cold --> Warm: Relevant engagement
    Warm --> CallBooked: Meeting confirmed
    CallBooked --> ProposalSent: Fit assessed and proposal shared
    ProposalSent --> ClosedWon: Agreement reached
    ProposalSent --> ClosedLost: Opportunity declined
    Cold --> ClosedLost: Disqualified
    Warm --> ClosedLost: No suitable fit
    CallBooked --> ClosedLost: No suitable opportunity
    ClosedWon --> [*]
    ClosedLost --> [*]
```

This is a design demonstration. It does not report historical deal progression or closed sales.

## 9. Follow-Up and Ownership

I designed follow-up structure to connect activity with an explicit next action.

| Operational question | Record or control |
|---|---|
| Who owns the prospect? | Assigned owner |
| What happened last? | Dated activity note |
| What should happen next? | Specific next action |
| When should it happen? | Follow-up date |
| Why is the prospect at this stage? | Supporting stage evidence |
| Why did the opportunity stop? | Closure reason |
| Should contact continue? | Contact preference or restriction |

These fields are a reconstructed demonstration schema. Exact historical field names and mandatory-field settings are not available.

## 10. Discovery, Proposal and Delivery Handover

The documented operating model extended beyond initial outreach.

Discovery was intended to establish the hiring requirement, urgency, decision process, budget and service fit before a proposal.

The proposed handover connected commercial context with delivery responsibilities.

```mermaid
flowchart TD
    A["Qualified discovery"] --> B["Document requirement and constraints"]
    B --> C["Prepare relevant proposal"]
    C --> D{"Agreement reached?"}
    D -->|No| E["Record outcome and next decision"]
    D -->|Yes| F["Confirm commercial scope"]
    F --> G["Transfer brief to delivery owner"]
    G --> H["Confirm ownership and kickoff"]
```

### Proposed handover information

| Information | Purpose |
|---|---|
| Client requirement | Explain the actual hiring need |
| Agreed scope | Prevent ambiguity about the service |
| Timeline | Align commercial and delivery expectations |
| Key contacts | Establish communication ownership |
| Constraints | Preserve important commitments and limitations |
| Next milestone | Make the first delivery action explicit |

This handover is part of the documented design. Completed client onboarding and delivery outcomes are not established by the retained evidence.

## 11. Reporting Design

The process map included reporting on leads, sources, conversion and booked calls.

A useful reporting model distinguishes activity from commercial outcomes.

| Measure | Decision supported | Boundary |
|---|---|---|
| Prospects researched | Research workload and coverage | Not qualified pipeline |
| Qualified prospects | Targeting relevance | Requires a consistent qualification definition |
| Outreach activity | Execution volume | Does not establish buyer interest |
| Relevant responses | Messaging and audience feedback | Requires response classification |
| Booked calls | Progress toward discovery | Not completed meetings or revenue |
| Proposals | Commercial progression | Not signed agreements |
| Closed outcomes | Win/loss learning | Requires verified commercial evidence |

Paid acquisition and its associated metrics were included in the broader process design, with execution assigned to another workstream. I do not claim ownership of deployed advertising campaigns or their results.

## 12. Market Feedback and Adaptation

In my performance review, I described receiving prospect feedback about legal concerns and the use of third-party hiring services.

I also described practical challenges around market saturation and outreach timing, followed by a shift in market focus.

These observations demonstrate the need to connect outreach activity with learning:

1. Record the objection or constraint accurately.
2. Distinguish a single prospect's concern from a market-wide conclusion.
3. Assess whether targeting, messaging or the service model needs adjustment.
4. Carry the learning into future qualification and outreach.

Qualitative responses informed the work. They do not establish statistically validated market demand.

## 13. Illustrative Process Checks

The following checks are proposed acceptance criteria for a reconstructed demonstration, not historical UAT results.

| Scenario | Expected behavior |
|---|---|
| Prospect has no relevant hiring need | Do not classify as a qualified opportunity |
| Contact requests no further communication | Record restriction and stop outreach |
| Meeting is suggested but not confirmed | Do not move to Call Booked |
| Proposal has not been sent | Do not move to Proposal Sent |
| Opportunity is closed | Preserve the reason and final outcome |
| A handover lacks a delivery owner | Flag the handover as incomplete |

No new CRM automation or technical test execution is claimed in this retrospective.

## 14. Deliverables and Outcomes

My work produced practical assets and experience across:

- Target market and prospect research.
- Prospect databases.
- Outbound calls, emails and LinkedIn outreach.
- Messaging and follow-up formats.
- CRM stage and workflow design.
- End-to-end acquisition process documentation.
- Business development playbook preparation.
- Integration and analytics requirements planning.
- Prospect feedback collection and interpretation.

The retained evidence supports the work and operating model described above.

It does not independently verify closed revenue, conversion improvements, advertising performance or deployment of every proposed workflow.

## 15. Transferable Capabilities

| Area | Capability demonstrated |
|---|---|
| Revenue Operations | Connecting acquisition activity with process ownership and reporting |
| Sales Operations | Pipeline stages, follow-up structure and activity visibility |
| Business Analysis | Translating commercial needs into process requirements |
| CRM Design | Structuring stages, records and next actions |
| Business Development | Research, outreach and prospect conversations |
| Implementation Planning | Identifying integration, automation and handover requirements |
| Commercial Judgment | Interpreting objections, fit and market constraints |
| Documentation | Creating reusable operating models and playbooks |

## 16. Evidence and Confidentiality

This retrospective draws on a retained acquisition process map and my professional review account of the work.

Diagrams and demonstration records are reconstructed for this portfolio. They are not screenshots or exports of the original CRM.

Employer and prospect identities, internal scripts, commercial terms and private contact databases are excluded.

Executed work, reported configuration and proposed processes are distinguished throughout. No invented customer wins, financial returns or technical deployment results are presented.

---

**Aneeba Malik**

Revenue Operations | CRM Systems | Sales Operations | Business Process Design

[Return to Portfolio](../README.md)

# EPWR Case Management Tool

## Initial Product Discovery and PRD Draft

Prepared from observation notes taken on May 21, 2026, EPWR intake materials, the de-identified 2026 workbook, and follow-up clarifications.

This document is designed to be a readable product brief. Detailed evidence, unresolved questions, and provisional data-model ideas are included in the appendices so they remain available without overwhelming the main narrative.

## 1. Project Context

EPWR has asked Civic Tech WR to help replace a manual case-management workflow that currently depends on copying and pasting information across email, spreadsheets, documents, folders, and calendars.

EPWR needs a tool that:

- keeps staff in the same working context as much as possible
- reduces duplicate entry and existing failure points
- makes the stages clients move through clearer
- supports both short-term contacts and longer-term case work
- captures information consistently enough to support service delivery and reporting
- produces aggregate statistics that demonstrate impact and support funding
- provides a place for documentation and playbooks

## 2. Problem Statement

EPWR's current process has more structure than the tools make visible. Staff use scripts, intake guidance, spreadsheet tabs, a shared inbox, and a calendar to manage the work, but much of the workflow depends on manual copying, moving records between tabs, and remembering what each spreadsheet location represents.

This creates several problems:

- information is copied manually between systems
- staff need to switch between multiple tools and tabs
- a contact's status is often implied by where their record lives
- incoming communications related to existing cases do not have a clearly documented routing process
- important information is stored in free text or inconsistent shorthand
- it is difficult to understand process bottlenecks, response times, workload, and outcomes
- reporting depends on manually reconciling inconsistently structured information

## 3. Current Workflow

### Intake sources

EPWR receives contacts through:

- voicemail transcribed and emailed by VOIP.ms
- direct email
- social workers and community organizations calling on behalf of tenants
- live drop-in support
- partner organizations and community locations
- bulk or building-level tenant-organizing matters

### Intake and assessment

1. Staff review transcribed voicemails and other messages in the shared EPWR inbox.
2. If the message relates to a new contact, staff contact the person back and complete an intake form.
3. The contact moves from `Incoming` to `Contact Tracking`.
4. While the contact is in `Contact Tracking`, staff assess whether the support will remain short-term or become a longer-term case.

### Short-term and longer-term support

- If support remains short-term, the contact stays in `Contact Tracking` until that support concludes.
- If longer-term support is needed and EPWR has capacity, the contact moves directly to `Ongoing cases` and is assigned to a social worker.
- If longer-term support is needed and EPWR does not have capacity, the contact moves to `Waitlist`.
- When capacity becomes available, a waitlisted case moves to `Ongoing cases` and is assigned to a social worker.
- If a waitlisted matter resolves before becoming ongoing, it moves to `Closed Cases`.
- Some clients return to EPWR after earlier support or a previously closed case.

### Current-state workflow map

```text
New voicemail, email, call, referral, or drop-in
                    |
                    v
Check whether it relates to a current case
          |                         |
          | no                      | yes
          v                         v
Incoming / callback / intake        Route to existing case
          |                         Exact process needs validation
          v
Contact Tracking
Assessment and short-term support
          |
          +---------------------+----------------------+
          |                     |                      |
          v                     v                      v
Remains short-term       Long-term support       Long-term support
          |              No capacity             Capacity available
          v                     |                      |
Support concludes               v                      v
Closing method             Waitlist                Ongoing case
needs validation                |                   Assigned worker
                                v
                           Ongoing case
                           Assigned worker
```

### Product interpretation

The spreadsheet tabs contain useful workflow distinctions, but they are also workarounds for the limitations of spreadsheets. The new product should preserve the actual operating logic without reproducing the tabs as disconnected storage areas.

The future product should use:

- one connected client/contact/case history
- explicit lifecycle stages
- filtered workflow views
- visible transition history
- a clear capacity-based waitlist

## 4. What We Observed

### Intake practices

- EPWR has an intake script, voicemail script, intake checklist, and question-positioning guidance.
- Intake questions cover notices received, the tenant's situation, contact information, housing details, landlord/property manager, email consent, accessibility needs, and household composition.
- Demographic questions are framed as optional and self-identified.
- Guidance states that identifying information is removed before demographic information is shared with the Region of Waterloo.
- The verbal-consent wording is still in progress.

### Ongoing case work

- Ongoing work may include eviction notices, preventative support, systems navigation, partner referrals, crisis cleaning, hearing preparation, room booking, and adjournment coordination.
- Hearing dates often determine urgency more strongly than the explicit priority field.
- Hearing dates are recorded in both the workbook and the Eviction Prevention WR calendar.
- Capacity is tracked manually.
- The intended maximum is 12 cases and 2 complex cases, although workers may communicate when they have more capacity.

### Third-party callers and referrals

- Social workers and community organizations sometimes contact EPWR on behalf of tenants.
- The spreadsheets do not have dedicated fields for a third-party caller or referring contact.
- Third-party information is stored inconsistently in names, contact information, transcripts, notes, referral text, or unrelated fields.
- The existing materials do not clearly define what EPWR can record, discuss, or share before obtaining consent directly from the tenant.

### Specialized guidance

- EPWR has a sheriff-calls workflow for distinguishing landlord notices, LTB orders, actual sheriff paperwork, and other situations.
- Referral information and playbooks exist but are separate from the case-management workflow.
- EPWR peer workers are not legal representatives and cannot provide legal advice.

## 5. Main Pain Points

### Operational pain points

- Heavy copy/paste between the inbox, intake form, workbook, folders, and calendar
- Manual movement of records between spreadsheet tabs
- Mixed-purpose shared inbox that adds triage overhead
- No clearly documented routing process for messages related to an existing case
- Hearing coordination and capacity tracking spread across tools
- Scripts and playbooks separated from the case-management workflow

### Data pain points

- Intake questions are partly standardized, but answers are often stored as free text or inconsistent shorthand.
- Household composition can collapse adult tenants, adult occupants, children/dependents by age range, pets, and access needs into one loosely structured field.
- The spreadsheets do not clearly model the distinction between clients, tenants, occupants, household members, and the primary contact.
- Third-party callers and referring organizations are not represented consistently.
- Blank accessibility or consent fields do not clearly mean no, unknown, declined, not asked, or missing.
- Outcomes, referrals, barriers, hearing information, and closing information are not consistently structured.

### Reporting and management pain points

- Difficult to see the full client and case history in one place
- Difficult to measure response time, repeated follow-up, and process obstacles
- Difficult to summarize caseload, capacity, referrals, outcomes, and lifecycle transitions
- Difficult to produce reliable funding and impact reports without manual reconciliation

## 6. Users and Roles

Working assumptions:

- intake workers or staff reviewing voicemail and email
- social workers supporting longer-term clients
- organizers coordinating hearings and rooms
- managers or leads monitoring capacity and workload
- third-party callers and referring organizations
- funders or reporting audiences receiving aggregate information

## 7. Product Principles

- Preserve the distinction between assessment, short-term support, waiting for capacity, and active longer-term case work.
- Replace spreadsheet tab movement with explicit lifecycle stages and filtered views.
- Keep the complete history of a client and their support episodes connected.
- Allow incoming communications to be linked to an existing client or case without creating a duplicate intake.
- Separate the caller/referrer from the person receiving support.
- Keep intake lightweight and defer information until it becomes necessary.
- Combine structured data needed for workflow and reporting with readable narrative notes.
- Make consent status, source, and purpose visible.
- Preserve optional and trauma-informed wording for sensitive questions.
- Support playbooks without implying that EPWR provides legal advice.
- Make data export and offboarding possible.

## 8. Proposed Product Lifecycle

This is a first-pass lifecycle for validation with EPWR:

1. New intake
2. Assessment / needs triage
3. Waiting for client or third-party follow-up
4. Short-term support
5. Waiting for longer-term support / capacity
6. Active case
7. Monitoring
8. Closed
9. Out of scope / referred elsewhere

Hearing coordination, sheriff-related support, referrals, and tenant organizing may be better represented as case attributes, tasks, or guided workflows rather than universal lifecycle stages.

## 9. Product Opportunities

### Likely core capabilities

- Convert an inbound email or voicemail into a draft intake without retyping it.
- Link an incoming communication to an existing client or case.
- Keep contacts, notes, status, tasks, referrals, and case history in one interface.
- Make lifecycle stages and transition history explicit.
- Support assessment, short-term support, capacity waitlisting, and active cases.
- Assign a longer-term case directly when capacity exists.
- Distinguish caller/referrer, client, household members, and primary contact.
- Provide guided intake based on EPWR's existing scripts.
- Track hearing dates, follow-ups, consent, referrals, and outcomes.
- Preserve readable household summaries while capturing structured details where useful.
- Produce basic operational, outcome, and funding reports.

### Possible later capabilities

- Gmail and Google Calendar integration
- automated parsing of voicemail emails
- automated reminders and task lists
- suggested referral options based on case context
- guided sheriff-call workflow and other playbooks
- advanced analytics and complex reporting
- partner portal features

## 10. Reporting Opportunities

- Intake volume by source
- Response time from intake to first follow-up
- Number of contacts and clients by lifecycle stage
- Short-term versus longer-term support volume
- Waitlist size and time waiting for capacity
- Caseload and complex-case load by worker
- Cases with upcoming hearing dates
- Common notice types
- Referrals made and referral outcomes
- Outcomes by type
- Common barriers and process obstacles
- Household composition trends using appropriate de-identified data

## 11. Known Product Direction

The following points have been clarified:

- The current spreadsheets are the source of truth.
- The intake form can be replaced.
- Gmail and Google Calendar integration would be useful but is not required for MVP.
- EPWR wants the new workflow to be as easy as possible and appears open to substantial workflow changes.
- The future product needs an explicit assessment/triage stage that serves the useful purpose currently handled by `Contact Tracking`.
- Longer-term cases should be assignable directly from assessment when capacity exists, or placed into a capacity waitlist when it does not.
- The system needs an export/offboarding path.

## 12. Risks and Constraints

- privacy and confidentiality requirements
- consent requirements, especially for third-party callers
- de-identification of demographic data used for reporting
- storage of sensitive housing, legal, health, and accessibility information
- avoiding product flows that imply EPWR is providing legal advice
- preserving optional and trauma-informed intake wording
- shared inbox and Google Workspace integration constraints
- multi-user permissions and access control
- data export and offboarding requirements
- long-term maintenance capacity
- risk of over-structuring intake and increasing staff workload

## 13. Suggested MVP

### Working MVP definition

An internal EPWR tool that lets staff capture and route incoming contacts, connect communications to clients and cases, manage assessment, short-term support, capacity waitlisting, and longer-term cases from one interface, and track notes, tasks, key dates, consent, referrals, outcomes, and basic reports without manual spreadsheet reconciliation.

### Suggested MVP focus

- intake capture
- link new communications to existing clients/cases
- assessment and lifecycle-stage management
- short-term support tracking
- capacity waitlist and worker assignment
- active case management
- notes and activity timeline
- follow-up and hearing-date tracking
- third-party caller/referral representation
- consent tracking
- basic structured outcomes and reporting
- data export

### Likely later-phase work

- advanced automation
- Gmail and Google Calendar integration
- partner portal features
- complex analytics
- full playbook engine

### Working success criteria

- fewer copy/paste steps and fewer places where the same information is entered
- fewer existing workflow failure points
- staff can find the full history of a client and support episode in one place
- incoming communications can be connected to existing cases without duplicate intake
- assessment, short-term, waitlist, and active-case stages are visible and consistently understood
- third-party callers and referrals are represented clearly
- EPWR can generate useful aggregate statistics from structured data
- data can be exported if EPWR later changes systems

## 14. Recommended Product Management Steps

1. Validate the current-state workflow using real short-term, waitlist, ongoing, returning-client, third-party-caller, and bulk-intake examples.
2. Agree on product lifecycle stages and transition criteria without relying on spreadsheet tab names.
3. Define the MVP workflow before finalizing the data model.
4. Create a data dictionary that distinguishes required, optional, deferred, unknown, declined, and reporting-only information.
5. Confirm reporting and funding metrics.
6. Convert the validated workflow and requirements into a prioritized product backlog.
7. Evaluate build options based on privacy, maintainability, timeline, budget, and EPWR's internal capacity.

## Appendix A: Important Evidence and Uncertainties

This appendix preserves details that are important for decision-making but can make the main brief harder to scan.

### Evidence labels

- **Documented:** explicitly stated in an EPWR resource
- **Observed:** seen during workflow observation or in the de-identified workbook
- **Clarified:** confirmed through follow-up discussion
- **Interpretation:** a reasonable explanation that still needs validation
- **Proposed:** a recommendation for the future product
- **Unknown:** an important question that the available materials do not answer

### Confirmed or clarified workflow evidence

- **Clarified:** For a new contact, staff call back and complete an intake form before the contact moves into `Contact Tracking`.
- **Clarified:** New contacts move from `Incoming` to `Contact Tracking` after intake information is gathered.
- **Clarified:** `Contact Tracking` is both the assessment stage and the location for short-term support.
- **Clarified:** Longer-term support moves directly to `Ongoing cases` when capacity is available.
- **Clarified:** Longer-term support moves to `Waitlist` when capacity is unavailable.
- **Documented:** A waitlisted case that resolves before becoming ongoing moves to `Closed Cases`.
- **Documented:** Hearing dates are recorded in both the workbook and the EPWR calendar.

### Important uncertainties

- What exactly counts as a current case when staff review a new message?
- How is a new message related to an existing short-term contact, waitlist case, or active case routed?
- Are records moved, copied, deleted, or recreated when their spreadsheet location changes?
- What criteria determine that support should become long-term?
- What concludes short-term support, and how is it retained for reporting?
- What exactly qualifies a case as closed?
- How should monitoring differ from an active or closed case?
- Is tenant organizing a separate workflow, a case type, or both?

## Appendix B: Open Discovery Questions

This question set has not yet been reviewed by Jess.

### Workflow and lifecycle

- How should a message related to an existing short-term contact, waitlist case, or active case be routed?
- What criteria determine during assessment that a contact requires longer-term support?
- Beyond available capacity and worker assignment, are there other requirements for opening an active case?
- What concludes a short-term contact, and how should it be retained for reporting?
- What exactly qualifies a case as closed?
- How should monitoring differ from an active or closed case?
- How should repeat clients and multiple support episodes be represented?
- How do bulk/building-level tenant-organizing matters differ from individual cases?

### Third-party callers and consent

- What can EPWR record or discuss before speaking directly with the tenant?
- How should tenant consent to communicate with a social worker or other third party be obtained and recorded?
- Can a third party be the primary contact?
- Which updates, if any, can a third party receive?
- How should referrals into EPWR differ from callers acting as ongoing representatives or supports?

### Intake and data

- Which intake questions are mandatory, optional, or context-dependent?
- Which information should be deferred until longer-term support is likely?
- How should household composition be structured without overburdening intake?
- How should blank, unknown, declined, and not-yet-asked values be distinguished?
- Which free-text fields should become structured categories?
- What data should never be collected or should only be collected later?

### Reporting

- What statistics does EPWR currently report to funders?
- What outcomes and barriers would be meaningful to standardize?
- Which demographic breakdowns are useful and appropriate?
- How should referrals and referral outcomes be measured?
- How should repeated contact, response time, and back-and-forth be measured?

### Playbooks and service delivery

- Which parts of the sheriff-calls workflow should become structured prompts or tasks?
- Which guidance should remain reference material?
- Who will maintain playbooks, referral information, and field definitions?
- How does hearing scheduling and room booking work end to end?

## Appendix C: Provisional Data-Model Inspiration

This section is included for inspiration only. It should not drive product decisions until the workflow has been validated.

### Contact / interaction

Any inbound or outbound communication, potentially linked to an existing client or case.

Possible fields:

- date/time, direction, method, and source
- caller/referrer
- linked client or case
- transcript or summary
- staff member
- contact attempt/result
- next follow-up date

### Person and household

Possible roles:

- client/tenant
- primary contact
- occupant
- dependent
- third-party caller
- social worker or support worker
- landlord/property manager

Possible household details:

- readable household summary
- adult tenants and adult occupants
- children/dependents by age range
- pets
- access/accommodation needs
- address and housing type

### Case / support episode

A period of support connected to a client or household. A returning client may have multiple support episodes over time.

Possible fields:

- case ID and lifecycle stage
- support type
- assigned worker
- dates opened and closed
- notice, order, and hearing information
- urgency indicators
- landlord/property manager
- linked contacts, people, tasks, referrals, and outcomes

### Consent, referrals, and outcomes

Possible consent details:

- type, purpose, status, date, method, and who provided it
- consent to communicate with a third party

Possible referral details:

- referred by, referred to, reason, consent, date, and outcome

Possible closure details:

- outcome category, closing reason, closing summary, date closed, and unresolved barriers

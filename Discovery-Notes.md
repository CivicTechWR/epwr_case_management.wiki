# EPWR Case Management Tool

## Discovery and Product Notes

Prepared from:

- observation notes taken on May 21, 2026
- EPWR's centralized intake instructions
- EPWR's intake script and intake question-positioning guidance
- EPWR's sheriff-calls workflow
- the de-identified 2026 centralized intake and reporting workbook
- follow-up clarifications and product notes

This document is intended to become the working source of truth for discovery, while preserving uncertainty where the current process is not yet clear.

## 1. Evidence Labels

The following labels are used throughout this document:

- **Documented:** explicitly stated in an EPWR resource.
- **Observed:** seen during workflow observation or in the de-identified workbook.
- **Clarified:** confirmed through follow-up discussion.
- **Interpretation:** a reasonable explanation that still needs validation.
- **Proposed:** a recommendation for the future product, not a description of the current process.
- **Unknown:** an important question that the available materials do not answer.

## 2. Project Context

EPWR has asked Civic Tech WR to help replace a manual case-management workflow that depends on copying and pasting information across email, spreadsheets, documents, and calendars.

EPWR wants a tool that:

- keeps staff in the same working context as much as possible
- reduces duplicate entry and existing failure points
- makes the stages clients move through clearer
- supports short-term contacts and longer-term case work
- captures information consistently enough to support service delivery and reporting
- produces aggregate statistics that can demonstrate impact and support funding
- provides a place for documentation and playbooks

## 3. Current Process: Confirmed Understanding

### Intake sources

- **Documented/Observed:** The centralized intake line receives voicemail messages through VOIP.ms, which transcribes them and emails the transcription.
- **Observed:** Staff manually add voicemail details and phone numbers to the centralized workbook.
- **Observed:** The shared EPWR inbox contains intake messages as well as other email.
- **Observed:** Calls from social workers and community organizations are added to the spreadsheet.
- **Observed:** Other contact sources include direct email, partner organizations, live drop-in support, and calls from locations such as St. John's Kitchen.
- **Observed:** Some people contact EPWR on behalf of one or more tenants.

### Current workbook

- **Observed:** The workbook includes `Incoming`, monthly `Contact Tracking`, `Waitlist`, `Ongoing cases`, `Closed Cases`, `Tenant Organizing`, and `VM Archive`.
- **Clarified:** New contacts move from `Incoming` to `Contact Tracking` after staff make contact and gather intake information.
- **Clarified:** `Contact Tracking` is the assessment and short-term-support stage. While a contact is there, staff determine whether their support will remain short-term or become a longer-term case.
- **Clarified:** Longer-term cases move from `Contact Tracking` to `Waitlist` when there is no capacity, or directly to `Ongoing cases` when there is capacity and the case is assigned to a social worker.
- **Clarified:** Sometimes a case is simply closed because the person no longer needs help or has been evicted.
- **Clarified:** These tab names and record movements are spreadsheet workarounds. The future product should represent the underlying workflow clearly rather than reproduce them literally.

### Centralized intake instructions

- **Documented:** Staff reads transcribed voicemails which are sent to a shared inbox. They will leave it as unread if someone else needs to view it (this is the default behaviour of their inbox),  or if it is a new case they will contact the person back and fill out an intake form.
- **Documented:** Staff contact clients and record notes.
- **Documented:** The centralized intake instructions say staff record the contact in the current month's `Contact Tracking` or in `Waitlist`.
- **Clarified:** In practice, new contacts move into `Contact Tracking`, where staff determine whether support is short-term or long-term.

### Intake guidance

- **Documented:** EPWR has an intake script, voicemail script, intake checklist, and question-positioning guidance.
- **Documented:** Intake prompts include notices received, the tenant's account of what is happening, name, address, housing type, landlord/property manager, contact information, email consent, accessibility needs, and household composition.
- **Documented:** Staff should get consent for the conversation if someone else is in the room.
- **Documented:** Demographic questions are framed as optional and based on the tenant's self-identification.
- **Documented:** Intake guidance explains that identifying information is removed before demographic information is shared with the Region of Waterloo.
- **Documented:** The current verbal-consent wording is still in progress.
- **Observed:** A Google Doc intake form is filled out by a social worker.

### Short-term and long-term support

- **Clarified:** After the first callback and intake information gathering, a contact moves from `Incoming` to `Contact Tracking`.
- **Clarified:** `Contact Tracking` represents both the assessment period and short-term support.
- **Clarified:** If the matter will remain short-term, it stays in `Contact Tracking` until support concludes.
- **Clarified:** If the matter requires longer-term support and capacity is unavailable, it moves to `Waitlist`.
- **Clarified:** If the matter requires longer-term support and capacity is available, it moves directly from `Contact Tracking` to `Ongoing cases` and is assigned to a social worker.
- **Clarified:** A waitlisted case moves to `Ongoing cases` when capacity becomes available and it is assigned to a social worker.
- **Documented:** If a waitlist case resolves before becoming ongoing, it is moved to `Closed Cases` with `WAITLIST` as the EP worker, plus notes and a verdict/outcome.
- **Observed:** Some clients return through the process after earlier support or a closed case.

### Hearings and ongoing case work

- **Documented:** When staff learn of a hearing date, they add it to the appropriate workbook column and the Eviction Prevention WR calendar.
- **Observed:** Hearing dates often determine urgency more strongly than the explicit priority field.
- **Observed:** Hearing-related work can include scheduling rooms, sending booking requests to an organizer, and coordinating adjournments with the client and others.
- **Observed:** Ongoing cases may include eviction notices, preventative support, partner referrals, crisis cleaning, hearing preparation, and systems navigation.
- **Observed:** Capacity tracking is maintained manually at the top of the ongoing-cases sheet.
- **Observed:** The intended maximum is 12 cases and 2 complex cases, although workers may communicate when they have additional capacity.

### Specialized guidance

- **Documented:** EPWR has a sheriff-calls workflow that helps staff distinguish between landlord notices, LTB orders, actual sheriff paperwork, and other situations.
- **Documented:** The sheriff workflow asks about matters such as notice/order type, RTA context, hearings, whether the tenant can pay to stay, and possible referrals.
- **Documented:** Referral guidance includes emergency shelter, First Connect, Families in Transition, Starling, OW emergency assistance, and other community supports.
- **Documented:** EPWR peer workers are not legal representatives and cannot provide legal advice.

## 4. Third-Party Callers and Referrals

### What is known

- **Observed:** Social workers and community organizations sometimes contact EPWR on behalf of tenants.
- **Observed:** One `Incoming` transcript contains a Starling worker calling on behalf of clients and seeking to arrange an intake.
- **Observed:** A waitlist note records an employment-support worker seeking help for a client.
- **Observed:** Some closed-case notes record who referred the client.
- **Observed:** The spreadsheets do not have dedicated fields for a third-party caller or referring contact.
- **Observed:** Third-party information is currently stored inconsistently in names, contact information, transcripts, notes, referral text, or unrelated fields.

### What is unknown

- Whether EPWR can create a client record before speaking directly with the tenant.
- What consent is required before EPWR discusses the case with or provides updates to the third party.
- Whether the third party or tenant should be the primary contact.
- Whether different rules apply when the tenant is present during the call.
- How a third-party message related to an existing case should be routed.

### Proposed product treatment

Separate the person initiating contact from the person receiving support.

Suggested fields:

- caller type
- caller name
- caller organization
- caller contact information
- relationship to tenant
- client/tenant name, if known
- tenant present during contact
- consent to communicate with caller
- caller may receive updates
- preferred primary contact
- referral source

## 5. Current-State Workflow

The following combines documented steps and clarified observations without assuming undocumented spreadsheet mechanics.

```text
New voicemail, email, call, referral, or drop-in
                    |
                    v
Check whether it relates to a current case
          |                         |
          | no                      | yes
          v                         v
Add pending item to Incoming        Route to existing case
          |                         Exact process unknown
          v
Contact tenant / gather intake information / record notes
          |
          v
Contact Tracking
Assessment and short-term support
          |
          +---------------------+----------------------+
          |                     |                      |
          v                     v                      v
Remains short-term       Needs long-term support  Needs long-term support
          |              No capacity              Capacity available
          v                     |                      |
Support concludes               v                      v
Exact closing method       Waitlist                Ongoing case
unknown                         |                   Assigned to social worker
                                +----------+-----------+
                                           |
                                           v
                                      Ongoing case
                                      Assigned to social worker
                                           |
                                           v
                                      Support concludes
                                      Closing process needs validation
```

### Important workflow uncertainties

- **Unknown:** What exactly counts as a "current case" when staff review the inbox.
- **Unknown:** How messages related to an existing ongoing, waitlist, or short-term contact are routed and recorded.
- **Unknown:** Whether records are moved, copied, deleted, or recreated when their spreadsheet location changes.
- **Unknown:** What criteria determine that support should become long-term, beyond the examples already observed.
- **Unknown:** How concluded short-term support is retained or reported.
- **Unknown:** Whether `Tenant Organizing` is a separate workflow, a case type, or both.
- **Interpretation:** `VM Archive` appears to be archival storage rather than a case stage.

## 6. Main Pain Points

### Workflow

- Staff manually copy and paste information between voicemail emails, the inbox, forms, workbook tabs, folders, and the calendar.
- A person's status is often implied by where their record lives rather than represented by a clear lifecycle stage.
- Staff must manually move, copy, remove, or recreate information as work progresses.
- Incoming communications related to existing cases do not have a clearly documented routing process.
- The inbox contains mixed content, adding triage overhead.
- Hearing coordination and capacity tracking require manual work across tools.
- Scripts and playbooks exist, but they are separate from the case-management workflow.

### Data quality and representation

- Intake questions are partly standardized, but answers are often represented as free text or inconsistent shorthand.
- Household composition is a key example: staff may need to know adult tenants, adult occupants, children/dependents by age range, pets, and access needs, but these details may be collapsed into one loosely structured field.
- All tenants are clients, but there is one primary contact; the spreadsheets do not clearly model this relationship.
- Tenants and occupants need to be distinguished because tenants are responsible for paying rent and occupants are not.
- Third-party callers and referring organizations are not represented consistently.
- Accessibility information is asked about, but blank or inconsistent entries do not show whether there were no needs, the question was not asked, the person declined, or information is missing.
- Hearing dates, outcomes, barriers, referrals, and closing information are not consistently structured.
- Consent and de-identification rules are not clearly represented by the current data structure.

### Reporting and management

- It is difficult to see the complete client and case history in one place.
- It is difficult to measure response time, repeated follow-up, back-and-forth, and other process barriers.
- It is difficult to summarize caseload, workload, referrals, outcomes, and lifecycle transitions.
- Funding and impact reporting depends on manual reconciliation and inconsistently structured data.

## 7. Product Principles

These principles should guide product decisions.

- **Proposed:** Maintain one underlying client/contact/case history rather than treating spreadsheet tabs as separate records.
- **Proposed:** Use explicit lifecycle stages and filtered workflow views instead of moving records between storage locations.
- **Proposed:** Preserve the distinction between short-term support and longer-term case management.
- **Proposed:** Allow new communications to be connected to an existing client or case without creating a duplicate intake.
- **Proposed:** Separate the caller, client, household members, and referring organization.
- **Proposed:** Keep intake lightweight and defer information until it becomes necessary.
- **Proposed:** Combine structured fields needed for workflow/reporting with readable narrative notes.
- **Proposed:** Make consent status, source, and purpose visible.
- **Proposed:** Preserve trauma-informed, optional wording for sensitive questions.
- **Proposed:** Support playbooks without implying that EPWR provides legal advice.
- **Proposed:** Make it possible to export or offboard data from the system.

## 8. Rough Data Model (leaving here for inspo but I don't think we should use this to make decisions until after workflow is decided)

This is a proposal for discussion, not a finalized schema.

### Contact / interaction

Any inbound or outbound communication.

Possible fields:

- date/time
- direction: inbound or outbound
- method
- source
- caller/referrer
- client or case linked to the contact
- transcript or summary
- staff member
- contact attempt/result
- next follow-up date

### Person

An individual connected to EPWR.

Possible roles:

- client/tenant
- primary contact
- occupant
- dependent
- third-party caller
- social worker or support worker
- landlord/property manager
- other involved person

### Household

A group of people connected to the same housing situation.

Possible fields:

- readable household summary
- adult tenants
- adult occupants
- children/dependents by age range
- pets
- access/accommodation needs
- address and housing type

### Case / support episode

A period of support connected to a client or household. A returning client may have multiple cases over time.

Possible fields:

- case ID
- lifecycle stage
- support type: short-term or longer-term
- assigned worker
- date opened and closed
- notice/order information
- hearing information
- urgency indicators
- landlord/property manager
- case summary
- linked contacts, people, tasks, referrals, and outcomes

### Consent

Possible fields:

- consent type and purpose
- status: yes, no, declined, unanswered, or not yet asked
- date obtained
- method
- who provided consent
- staff member recording consent
- consent to communicate with a third party

### Activity / task

Possible fields:

- date
- activity type
- staff member
- summary
- next step
- due/follow-up date
- completion status

### Referral

Possible fields:

- referred by
- referred to
- reason
- consent status
- date
- referral outcome

### Outcome / closure

Possible fields:

- outcome category
- closing reason
- closing summary
- date closed
- unresolved barriers
- referrals made

### Playbook / guided workflow

Possible fields:

- playbook type
- triggering condition
- key decision points
- recommended prompts
- referral options
- required disclaimers or consent reminders

## 9. Proposed Product Lifecycle

The future lifecycle should describe the work, not reproduce spreadsheet tab names.

Possible stages:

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

The exact stages and transition rules still need to be validated with EPWR staff using real scenarios.

## 10. Product Opportunities

### Likely core capabilities

- Convert inbound email or voicemail into a draft contact/intake without retyping it.
- Link an incoming communication to an existing client or case.
- Keep contacts, notes, status, tasks, referrals, and case history in one interface.
- Make lifecycle stages and transition history explicit.
- Support both short-term contacts and longer-term cases.
- Distinguish caller/referrer from client and primary contact.
- Provide guided intake based on EPWR's existing scripts.
- Preserve readable household summaries while capturing structured details where useful.
- Surface hearing dates and upcoming follow-ups.
- Produce basic operational, outcome, and funding reports.

### Possible later capabilities

- Gmail and Google Calendar integration; desirable but not currently considered necessary for MVP.
- Automated parsing of voicemail emails.
- Automated reminders and task lists.
- Suggested referral options based on case context.
- Guided sheriff-call workflow and other playbooks.
- Advanced analytics and complex reporting.
- Partner portal features.

## 11. Risks and Constraints

- Privacy and confidentiality requirements
- Consent requirements, especially for third-party callers
- De-identification of demographic data used for reporting
- Storage of sensitive housing, legal, health, and accessibility information
- Avoiding product flows that imply EPWR is providing legal advice
- Preserving optional and trauma-informed wording
- Integration constraints associated with the shared inbox and Google Workspace
- Multi-user permissions and access control
- Data export and offboarding requirements
- Long-term maintenance capacity
- Risk of over-structuring intake and increasing staff workload

## 12. Known Product Direction

The following points have been clarified through discussion:

- The current spreadsheets are the source of truth.
- The intake form can be replaced.
- Gmail and Google Calendar integration would be useful but is not required for MVP.
- EPWR wants the new workflow to be as easy as possible and appears open to substantial workflow changes.
- Success includes reducing copying/pasting, reducing existing failure points, and making client stages explicit.
- The future product needs an explicit assessment/triage stage that serves the useful purpose currently handled by `Contact Tracking`, without relying on a spreadsheet tab as an implicit status.
- Longer-term cases should be assignable directly from assessment when capacity exists, or placed into a capacity waitlist when it does not.
- The system needs an export/offboarding path.

## 13. Open Discovery Questions (not reviewed by Jess)

### Workflow and lifecycle

- How should a message related to an existing short-term contact, waitlist case, or active case be routed?
- What criteria determine during `Contact Tracking` that a contact requires longer-term support?
- Beyond available capacity and worker assignment, are there any other requirements for opening an ongoing case?
- What concludes a short-term contact, and how should it be retained for reporting?
- What exactly qualifies a case as closed?
- How should monitoring differ from an active or closed case?
- How do repeat clients and multiple support episodes need to be represented?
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

## 14. Recommended Next Steps

1. Review this consolidated document with EPWR and correct any inaccurate documented/observed statements.
2. Validate the current-state workflow using real short-term, waitlist, ongoing, returning-client, third-party-caller, and bulk-intake examples.
3. Agree on product lifecycle stages and transition criteria without relying on spreadsheet tab names.
4. Create a data dictionary that distinguishes required, optional, deferred, unknown, declined, and reporting-only information.
5. Confirm reporting and funding metrics before finalizing the MVP.
6. Convert the validated workflow and data model into a prioritized product backlog.

## 15. Working MVP Definition

An internal EPWR tool that lets staff capture and route incoming contacts, connect communications to clients and cases, manage short-term and longer-term support from one interface, track notes, tasks, key dates, consent, referrals, and outcomes, and produce basic operational and funding reports without manual spreadsheet reconciliation.

### Working success criteria

- Fewer copy/paste steps and fewer places where the same information is entered
- Staff can find the full history of a client and support episode in one place
- Incoming communications can be connected to existing cases without duplicate intake
- Short-term and longer-term support stages are visible and consistently understood
- Third-party callers and referrals are represented clearly
- EPWR can generate useful aggregate statistics from structured data
- Data can be exported if EPWR later changes systems

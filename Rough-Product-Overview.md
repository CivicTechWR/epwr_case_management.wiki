# EPWR Case Management Tool

## Initial PRD

Prepared from observation notes taken on May 21, 2026 and follow-up review of EPWR intake materials.

## 1. Project Context

EPWR has asked Civic Tech WR to help replace a manual workflow that currently depends on copying and pasting information across spreadsheets, email, and supporting documents. The goal is not just to save time. EPWR also needs a clearer case-management process that:

- keeps staff in one working context as much as possible
- reduces duplicate entry and missed follow-ups
- supports short-term and ongoing case work
- captures information in a more consistent way
- produces aggregate statistics EPWR can use for reporting and funding

## 2. Problem Statement

EPWR currently handles intake and case management through a shared inbox, voicemail-to-email messages, Google forms/docs, a centralized spreadsheet workbook, calendars, and manual note-taking. Their process has more structure than the tools make visible, but the structure is implemented through manual movement between tabs and documents. This creates several problems:

- information is copied manually between systems
- staff need to switch between multiple tools and tabs
- some fields are inconsistently represented after they are captured
- the status of a client depends on where the record lives in the workbook, rather than a clear lifecycle state
- it is hard to summarize process bottlenecks, response times, and outcomes
- reporting depends on data that may be incomplete or not standardized

## 3. What We Observed

### Intake sources

- Centralized intake line receives voicemails through VOIP.ms.
- VOIP.ms transcribes voicemail and sends it to the shared email inbox.
- Staff manually paste message details and phone numbers into the centralized workbook.
- Calls from social workers are also added manually.
- Other contact sources include direct email, live drop-in, and partner organizations.

### Information captured at intake

- Name, if provided
- Caller ID
- Message or transcript
- Phone number, if available
- Contact method
- Initial point of contact
- Email consent
- Verbal consent
- Accessibility needs
- Household composition
- Notice or hearing information, if known

### Intake processing

- Shared inbox contains more than just intakes.
- Staff add relevant voicemail/email items to `Incoming` after confirming the person is not already a current case.
- Messages are intentionally marked as read only after the intake is filled out.
- Follow-up calls are used to gather missing information using an intake script, voicemail script, checklist, and question-positioning guidance.
- The intake process is partly standardized, but still manually executed across inboxes, spreadsheets, scripts, and calendars.

### Case progression

- `Incoming` is the working queue for new voicemail/email items.
- Monthly `Contact Tracking` tabs are used for short-term support, early follow-up, out-of-scope contacts, and contacts that have not become longer-term cases.
- Contacts that need longer-term support move out of `Contact Tracking` into `Waitlist` or `Ongoing cases`.
- Waitlist cases can move to `Ongoing cases` or to `Closed Cases` if they resolve before becoming active.
- Ongoing cases move to `Closed Cases` when active support ends.
- Some intakes are bulk intakes tied to whole-building issues and tenant organizing.
- These spreadsheet tabs are current workflow containers, not necessarily the right product language for the future tool.

### Ongoing case work

- Ongoing cases may involve eviction notices, legal information, partner referrals, crisis cleaning, hearing preparation, room booking, and adjournment coordination.
- Hearing dates often determine urgency more than the explicit priority field.
- Hearing dates are added to both the workbook and the Eviction Prevention WR calendar when known.
- Capacity tracking is currently managed manually.
- Some clients re-enter the system after a case has previously closed.
- EPWR has specialized playbooks, including a sheriff-calls workflow that helps staff distinguish LTB notices/orders, actual sheriff enforcement, landlord letters, and related urgent situations.

### Reporting needs

- EPWR wants to be able to easily create reports on their impact, which will help them secure more funding for the important work they do.
- They would like a place to put documentation and playbooks for common case patterns.
- Intake guidance already frames some demographic data collection as optional, self-identified, de-identified for reporting, and useful for understanding how eviction affects different communities.

## 4. Current Tools and Workflow

The current workflow appears to span:

- shared email inbox
- VOIP.ms voicemail transcription emails
- intake form in Google Docs that is filled out by the social worker
- centralized workbook tabs including `Incoming`, monthly `Contact Tracking`, `Waitlist`, `Ongoing cases`, `Closed Cases`, `Tenant Organizing`, and `VM Archive`
- calendar for hearing dates and room booking
- folders and naming conventions for case IDs
- intake scripts, question-positioning guidance, and specialized playbooks

### Current-state workflow draft

1. A client, social worker, od sent to the shared inbox.
3. Staff review the inbox and confirm whether the person is already a current case.
4. New or unresolved items are manually added to `Incoming`.
5. Staff call or email back using the intake script and record notes.
6. Once captured elsewhere, the item is removed from `Incoming`.
7. Short-term support, early follow-up, and contacts that do not become longer-term cases are tracked in the current month's `Contact Tracking` tab.
8. Contacts that appear to need longer-term support move to `Waitlist`.
9. Waitlist cases move to `Ongoing cases` when they become active, or to `Closed Cases` if they resolve first.
10. Ongoing cases move to `Closed Cases` when active support ends.
11. Hearing dates are tracked in both the workbook and the EPWR calendar.

Product interpretation: the spreadsheet tabs are a workaround for case-state management. The new product should preserve the useful workflow distinctions while replacing tab movement with one underlying record, explicit lifecycle stages, and filtered views.

## 5. Main Pain Points

### Operational pain points

- Heavy copy/paste between inbox, forms, spreadsheets, and calendar
- Many status transitions are manual and depend on moving records between spreadsheet tabs
- Important context may live in email subject tags, folder names, or notes rather than structured fields
- Intake scripts and checklists exist, but the process is still manually executed and spread across tools
- Capacity and urgency are tracked manually
- The inbox contains mixed content, which adds triage overhead
- Specialized workflows such as sheriff calls depend on playbook knowledge that is not built into the case-management system

### Data pain points

- Some fields are optional or inconsistently filled
- Free-text notes hold important information that is hard to report on later
- Intake questions are partly standardized, but some answers are still represented as free text or inconsistent shorthand
- Household composition is a key example: staff may need to know adult tenants, adult occupants, children or dependents by age range, pets, and access needs, but the current field can collapse those details into one loosely structured note
- Accessibility needs are asked about, but may not be captured consistently in structured fields across all records
- Hearing date is critical but may not be represented consistently across tools
- Outcomes are free text, making aggregate reporting difficult
- Consent, de-identification, and demographic reporting rules need to be represented clearly in the tool

### Product/reporting pain points

- Hard to see where clients get stuck in the process
- Hard to measure response time, volume, or workload by case stage
- Hard to quantify common barriers or service patterns
- Hard to use current data for funding and performance reporting

## 6. Users and Roles

Working assumptions:

- Intake workers or staff reviewing voicemail and email
- Case workers supporting longer-term clients
- Organizers coordinating hearings and rooms
- Managers or leads monitoring capacity and workload
- Funders or reporting audiences who need aggregate statistics

## 7. Key Entities To Model (ROUGH DRAFT)

A useful next step is to organize the workflow around a few core entities.

### Contact

Any inbound or outbound interaction.

Suggested fields:

- contact date/time
- contact method
- source
- contact name (if calling on behalf of someone)
- client name (individual receiving assistance)
- phone
- email
- transcript or message summary
- initial point of contact
- verbal consent status
- email consent status
- callback status

### Client / household

The person or household receiving support.

Suggested fields:

- primary contact
- city
- address
- pronouns
- access needs
- household summary
- adult tenants
- adult occupants
- children/dependents by age range
- pets
- income information

### Case

The main record used to track support over time.

Suggested fields:

- case ID
- stage
- assigned worker
- date opened
- date closed
- urgency
- hearing date
- notice type
- order type
- RTA tenancy context
- sheriff involvement status
- landlord name
- case summary

### Activity / note

Every follow-up, action, or update attached to a case.

Suggested fields:

- date
- staff member
- activity type
- summary
- next step
- next follow-up date

### Outcome

A structured record of how the case ended.

Suggested fields:

- outcome category
- date closed
- reason closed
- referral made
- unresolved barriers

### Playbook / guided workflow

Reusable decision support for common case patterns.

Suggested fields:

- playbook type
- triggering condition
- key decision points
- recommended prompts
- referral options
- required disclaimers or consent reminders

## 8. Draft Case Lifecycle

This is a first-pass lifecycle that can be tested with EPWR.

1. New intake
2. Needs triage
3. Waiting for client follow-up
4. Short-term support
5. Waitlist
6. Active case
7. Hearing coordination
8. Closed
9. Out of scope / referred elsewhere

This lifecycle is important because it creates the foundation for both workflow automation and reporting. The new product should not simply recreate `Incoming`, `Contact Tracking`, `Waitlist`, and `Ongoing cases` as disconnected storage areas. Those should become views over records with explicit stage/status fields.

Some case types may also need guided branches rather than a single linear path. Sheriff-related calls are the clearest example: staff need to determine whether the tenant has an LTB notice, an LTB order, an actual sheriff order, a landlord letter, or a non-RTA situation before choosing the next steps.

## 9. Product Opportunities

### Core workflow improvements

- Convert inbound email or voicemail into an intake record without copy/paste
- Keep intake, notes, status, and case history in one interface
- Provide guided intake based on EPWR's existing script and question-positioning guidance
- Make stage changes explicit and trackable
- Generate a case ID automatically
- Show all contacts and notes in a single timeline
- Preserve a readable household summary while capturing structured household details when needed
- Add playbook support for specialized workflows such as sheriff calls

### Automation opportunities

- Parse voicemail emails into draft intake records
- Flag inbox items that still need conversion into intake
- Remind staff about overdue follow-ups
- Surface upcoming hearing dates
- Trigger task lists based on case type or notice type
- Pre-fill repeated information when a client returns
- Suggest relevant referral options based on household type, urgency, and case context

### Reporting options

- Intake volume by source
- Response time from intake to first follow-up
- Number of clients by stage
- Number of cases with hearing dates
- Common notice types
- Common barriers or obstacles
- Outcomes by type
- Caseload by worker
- Household composition trends using de-identified, structured data
- Referrals made by type
- Process barriers such as repeated follow-up or unresolved document/access issues

## 10. Risks and Constraints

These need validation early because they affect product scope and tooling choices.

- Privacy and confidentiality requirements
- Consent handling
- De-identification of demographic data used for reporting
- Storage of sensitive housing and legal information
- Avoiding product flows that imply EPWR is providing legal advice
- Preserving trauma-informed and optional wording for sensitive intake questions
- Shared inbox access and integration constraints
- Dependence on Google Workspace
- Whether EPWR needs multi-user permissions
- Whether aggregate reporting needs to be exportable for funders
- Whether the team can realistically maintain a custom-built tool

## 11. Open Questions For Discovery

### Workflow questions

- Which intake script questions are mandatory, optional, or context-dependent?
- Which fields are truly required at first contact, and which should be deferred until longer-term support is likely?
- What are the rules for moving someone from short-term support to waitlist to active case work?
- What counts as a closed case?
- How are repeat clients identified today?
- What is the expected response-time standard?
- Does EPWR contact partner organizations directly on behalf of clients, or mainly refer out?
- Which current spreadsheet tab movements are true lifecycle changes, and which are just spreadsheet maintenance?

### Data questions

- What reporting fields does EPWR need for funding today?
- Which free-text fields could be turned into structured categories?
- How should household composition be represented so it captures tenants, occupants, dependents, age ranges, pets, and access needs without overburdening intake?
- How should accessibility needs be captured safely and usefully?
- What outcome categories would actually be meaningful?
- Which sheriff-call decision points should be structured fields versus playbook guidance?
- What data must never be collected or should only be collected later?

### Tooling questions

- Is the goal to replace spreadsheets entirely, or keep them as exports/backups?
   - Need ability to offboard
- Does the team need Gmail/Google Calendar integration?
   - Would be nice but not MVP
- Can the intake form be replaced, or must it stay in Google Workspace?
   - Yes it can be
- Is there already a source of truth for client records?
   - Currently it's the spreadsheets

### Organizational questions

- Who will maintain playbooks and field definitions?
- What is the maximum acceptable change to current staff workflow?
   - expressed a desire to just make it as easy as possible so seems like its okay to change it dramatically.
- What would make this project feel successful after 3 months?
   - reducing copying and pasting
   - reducing existing failure points
   - making stges that clients move through more clear (e.g. not using contact tracking as an implicit short term storage)

## 12. Recommended Product Management Steps

### Step 1: Clean up the discovery material

Turn raw notes into four clearly separated sections:

- confirmed observations
- inferred workflow
- pain points
- open questions

This prevents assumptions from getting mixed with facts.

### Step 2: Build a current-state workflow map

Create a single visual or table showing:

- intake source
- who handles it
- where data is entered
- decisions made
- where the record moves next

Do this before discussing features in detail.

### Step 3: Define the data model

List the core records that need to exist:

- contacts
- clients or households
- cases
- activities or notes
- outcomes

Then define which fields are:

- required at intake
- optional
- collected later
- only needed for reporting

### Step 4: Standardize lifecycle definitions

Agree on exact meanings for:

- new intake
- needs follow-up
- short-term support
- waitlist
- active case
- closed
- out of scope

Use current spreadsheet tabs as evidence, but avoid copying hacky tab names into the product model. If lifecycle definitions are not stable, the tool will be confusing and the reporting will be weak.

### Step 5: Identify MVP vs later-phase features

Suggested MVP focus:

- intake capture
- case record creation
- status/stage management
- notes timeline
- hearing date tracking
- structured household composition and consent fields
- guided intake prompts based on the existing script
- simple dashboard/reporting

Defer for later unless clearly needed:

- advanced automation
- partner portal features
- complex analytics
- full playbook engine, while possibly including a lightweight sheriff-call checklist in MVP if urgency requires it

### Step 6: Validate with staff using scenarios

Walk through 3 to 5 real examples:

- simple one-time contact
- client needing follow-up but not long-term support
- ongoing eviction case with hearing
- repeat client
- bulk building intake

Use these to test whether the proposed workflow actually fits reality.

### Step 7: Convert discovery into a product backlog

Write user stories such as:

- As an intake worker, I want to turn an email into an intake record without retyping information.
- As a case worker, I want to see every contact and note for a client in one place.
- As a coordinator, I want upcoming hearing dates surfaced automatically.
- As a manager, I want to see caseload and outcomes without manually combining spreadsheets.

### Step 8: Decide build strategy

Before solutioning too far, decide whether the best path is:

- extending Google Workspace with scripts and forms
- using a lightweight no-code or low-code case-management system
- building a custom web app

That choice should depend on privacy, maintainability, timeline, budget, and internal capacity.

## 13. Suggested MVP Definition

Working MVP:

An internal EPWR tool that lets staff create and manage intakes and cases from one interface, track status and notes over time, store key dates and assignments, and produce basic operational and funding reports without manual spreadsheet reconciliation.

### MVP success criteria

- Fewer copy/paste steps
- Fewer places where the same data is entered
- Staff can find a full case history in one place
- Intake-to-case transitions are visible and consistent
- EPWR can generate basic aggregate statistics from structured data

## 14. Suggested Next Deliverables

1. Current-state workflow map
2. Data dictionary for fields and definitions
3. Open questions list for next stakeholder interview
4. MVP requirements document
5. Initial backlog with priorities

## 15. Sample Agenda For Next EPWR Session

1. Validate the current-state workflow
2. Review the proposed case stages
3. Confirm required data fields at intake and later stages
4. Review 3 to 5 real case examples
5. Confirm reporting and funding metrics
6. Identify privacy and tooling constraints
7. Decide what belongs in MVP

## 16. Notes Needing Validation

These appeared important in observation but should be confirmed explicitly:

- which current tab transitions represent actual workflow state changes
- how hearing scheduling and room booking currently work end to end
- whether “priority” should exist if hearing date already determines urgency
- whether accessibility information should be required, optional, or deferred
- how consent is captured and stored
- how bulk intakes differ structurally from normal cases
- whether out-of-scope contacts need the same level of recordkeeping
- how EPWR wants to categorize outcomes for reporting
- which household composition details should be structured versus left as a summary note
- how much of the sheriff-calls workflow should be embedded in the product

## 17. Short Recommendation

Do not jump straight into designing screens or picking a tech stack yet. First, stabilize the workflow, lifecycle stages, required fields, reporting goals, and playbook needs. The new product should preserve EPWR's real operating logic while replacing spreadsheet-era workarounds with explicit statuses, structured fields, and workflow views.

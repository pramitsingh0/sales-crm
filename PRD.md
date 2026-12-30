# Product Requirements Document: Sales CRM

**Version:** 0.1 · **Status:** Draft for stakeholder review · **Date:** 21 December 2026  
**Release:** MVP (v1.0) · **Owner:** To be confirmed with the client  
**Product:** Responsive web-based customer relationship management system

## 1. Product overview

A CRM for sales teams to manage customer information, track leads from initial contact to closure, coordinate follow-ups and tasks, and monitor sales performance. It provides a centralized, role-aware workspace on desktop and mobile.

The client brief establishes the need for these capabilities but does not describe the existing workflow, company structure, user volume, or integration systems. The problem statements, detailed business rules, estimates, and targets below are proposed for validation, not confirmed client commitments.

### Problem statement

Sales personnel need a consistent way to maintain customer and prospect records, know what action is due next, and record the outcome of sales interactions. Managers need visibility into pipeline progress and team performance without relying on disconnected records or manual status collection.

### Objectives and success measures

| Objective | Proposed measure |
|---|---|
| Establish a shared view of the sales pipeline | Percentage of open leads assigned to an owner and showing a valid stage |
| Improve follow-up discipline | Percentage of scheduled follow-ups completed by their due time |
| Improve sales visibility | Lead conversion rate, won/lost counts, and stage distribution available by date range and salesperson |
| Support secure collaboration | All role and record-level authorization acceptance tests pass before launch |
| Make the CRM usable across devices | Core workflows pass desktop and supported mobile browser acceptance tests |

Business performance baselines and numeric adoption/improvement targets will be agreed during discovery. Do not promise a conversion or revenue uplift without baseline data.

## 2. Users and access

| Role | Primary responsibilities |
|---|---|
| Administrator | Manage users, roles, teams and business settings; view all authorized records, reports and activity |
| Sales manager | Assign leads, supervise assigned teams, manage team tasks and monitor team sales performance |
| Sales representative | Manage assigned leads and customers, update stages, log interactions, and complete follow-ups |

### Proposed permission matrix

| Capability | Admin | Sales manager | Sales representative |
|---|---|---|---|
| Manage users and assign roles | All | No | No |
| Create/manage teams | All | No | No |
| View customer and lead records | All | Own teams | Assigned/owned |
| Create customers and leads | Yes | Yes | Yes; self-owned by default |
| Edit records and pipeline stages | All | Own teams | Assigned/owned |
| Assign or reassign leads and tasks | All | Own teams | No; self-create tasks |
| Archive/restore records | All | Own teams, if approved | No |
| View and manage tasks and activities | All | Own teams | Assigned/owned |
| View reports and dashboards | Organization | Team | Personal |
| Read business audit history | All | Own teams, if approved | No |

**Proposed operating model:** One business organization per deployment. Each representative belongs to a team; managers see only their authorized teams. Record access must be enforced through backend authorization and record ownership, not simply by hiding UI controls. Team sharing, manager exceptions, and administration rules require client confirmation.

## 3. Release scope

### In scope (must-have MVP)

- Secure staff authentication and three access roles.
- Customer and contact records, searchable lists and record details.
- Lead management, ownership, and the specified pipeline.
- Tasks, scheduled follow-ups and recorded sales interactions.
- In-app, email and supported mobile web push reminders.
- Role-specific dashboards, sales reporting and analytics.
- Responsive, accessible desktop/mobile web interface.
- Secure PostgreSQL database, authenticated API, and integration-ready architecture.

### Out of scope unless separately agreed

- Native Android/iOS apps, offline synchronization, public signup, or a multi-tenant SaaS platform.
- Billing, invoicing, payments, accounting, inventory, order management, marketing automation or other unspecified business modules.
- WhatsApp/SMS delivery, telephony, email inbox synchronization, custom integrations, and bulk data migration.
- Custom report builders, AI forecasting, workflow automation builders, and multiple configurable pipelines.
- CSV imports/exports and attachments unless the client confirms them as MVP needs.

“Core business operations” and “API integration” are not sufficiently defined to commit to additional modules or external integrations. Clarify both before signing off on scope.

## 4. Functional requirements and acceptance criteria

Priority: **Must** = included in MVP; **Should** = valuable proposed addition, subject to scope approval. Each requirement below is testable.

### 4.1 Authentication and administration

| ID | Priority | Requirement / acceptance criteria |
|---|---|---|
| AUTH-01 | Must | Staff can sign in, sign out and reset passwords securely. Invalid or expired sessions cannot access protected APIs. Failed logins show a generic error. |
| AUTH-02 | Must | Every protected request enforces the current user's role and record/team permissions. A representative cannot retrieve another representative's restricted lead by changing its URL or API identifier. |
| AUTH-03 | Must | Admin can provision or invite staff, assign a role and team, and deactivate access. A deactivated user's requests are denied even if an old session remains. |
| AUTH-04 | Must | Authorization and ownership changes are validated server-side and recorded with actor and timestamp. The system does not allow an unauthorized user to grant themselves privileges. |

### 4.2 Customer management

| ID | Priority | Requirement / acceptance criteria |
|---|---|---|
| CUS-01 | Must | Authorized staff can create, view and update a customer with name, at least one contact method, company (optional), owner and notes. Required fields and formats are validated. |
| CUS-02 | Must | Paginated lists support searching by customer name, company, email or phone and filtering by owner. Results include only accessible records. |
| CUS-03 | Must | A customer detail screen displays related leads, upcoming tasks, and activity history. Creating an interaction or task updates the record's visible history. |
| CUS-04 | Must | Authorized users can archive a customer with explicit confirmation. History is retained and archived records are excluded from default lists. |
| CUS-05 | Should | Warn users about probable duplicate contact records; allow authorized confirmation or linking. Automatic merging is excluded. |

### 4.3 Lead management

| ID | Priority | Requirement / acceptance criteria |
|---|---|---|
| LEAD-01 | Must | Users can create a lead with prospect/contact information, owner, stage, source (optional), notes, and expected value (if used). New leads default to New lead. |
| LEAD-02 | Must | Leads support the exact client-requested stages: New lead, Contacted, Qualified, Proposal sent, Won and Lost (separate closure outcomes). |
| LEAD-03 | Must | Authorized users can update stages using a pipeline board or stage selector. Each change saves the previous/new stage, actor and timestamp. Failed updates leave the original stage intact. |
| LEAD-04 | Must | Admins and managers can assign leads to eligible sales representatives. Assignment changes update visibility and responsibility without losing prior activity history. |
| LEAD-05 | Must | Users can search, filter and sort leads by stage, owner, team, and date. The board and list show consistent data within the user's access scope. |
| LEAD-06 | Must | On closure, the system records the outcome and closure date. A Won lead can be linked to an existing customer or create one after duplicate checking; the original lead remains for reporting. Lost leads retain history. Loss reason is proposed. |
| LEAD-07 | Should | Reopening closed leads requires an authorized action and reason, preserving prior closure events. |

**Pipeline (proposed default):**

New lead → Contacted → Qualified → Proposal sent → Won **or** Lost.

The client must decide whether users may skip stages, move backward, close early, or reopen a lead. For estimating the MVP, assume authorized staff may move between open stages and close an open lead; reopening is subject to LEAD-07 approval. Store stage history to support accurate reporting.

### 4.4 Tasks, follow-ups and sales activities

| ID | Priority | Requirement / acceptance criteria |
|---|---|---|
| TASK-01 | Must | Users can create and update tasks and follow-ups linked to a lead or customer, with title, assignee, due date/time, and optional notes/priority. Assignments must respect access permissions. |
| TASK-02 | Must | Task states include Open, Completed and Cancelled; overdue is derived from due time for unfinished tasks. Completing a task records who completed it and when. |
| TASK-03 | Must | Users can view upcoming, due today, overdue and completed tasks, filtered by accessible assignee/date. Rescheduling updates the displayed due time and reminder schedule. |
| ACT-01 | Must | Users can log sales activities (call, email, meeting, note and other) with timestamp, actor, linked record, outcome and notes. These are manual records, not automatically synchronized external messages. |
| ACT-02 | Must | Activity history is chronological and shows stage changes, logged interactions, assignment changes and task completion. An unauthorized user cannot read the history. |

### 4.5 Reminders and notifications

| ID | Priority | Requirement / acceptance criteria |
|---|---|---|
| NOT-01 | Must | A scheduled reminder is sent to the active assigned user at the configured reminder time through the CRM notification inbox, email and supported push channels. Default reminder timing is to be agreed. |
| NOT-02 | Must | Cancelling, completing or rescheduling a task invalidates outstanding reminders for the old schedule; workers recheck the task before sending. |
| NOT-03 | Must | A persistent in-app inbox shows unread/read state, timestamp and a link to the accessible record. If a user loses access, the notification link does not bypass authorization. |
| NOT-04 | Must | Supported devices can opt in to push notifications. Denied permissions, expired device subscriptions, or unsupported browsers must not prevent email/in-app notifications. |
| NOT-05 | Must | Reminder jobs use a unique delivery key per task revision, recipient and channel. Retries avoid duplicate logical sends where possible; failures are logged and retried within configured limits. Provider-level delivery cannot be guaranteed. |

**Mobile delivery caveat:** v1 uses an installable progressive web app (PWA), not native apps. FCM web push requires HTTPS, browser support and permission. On supported iOS/iPadOS devices, Web Push requires adding the web app to the Home Screen. Test target devices/browser versions with the client; email and in-app reminders are fallbacks if push is unavailable. Native notification requirements would change the scope.

### 4.6 Dashboards, reports and analytics

| ID | Priority | Requirement / acceptance criteria |
|---|---|---|
| DASH-01 | Must | Admin dashboard shows customer totals, lead counts by stage, open and closed outcomes, due/overdue tasks, recent activity and sales performance. Each widget uses authorized database records. |
| DASH-02 | Must | Managers see team-scoped metrics and sales representative performance. Representatives get their own active pipeline, upcoming work and performance. |
| REP-01 | Must | Reports support date range, stage, team and salesperson filters where permitted. Chart/KPI totals match the underlying filtered records on a test dataset. |
| REP-02 | Must | Report empty states, unavailable values and zero denominators clearly. A record changed or archived follows the agreed inclusion rules rather than silently corrupting historical counts. |
| REP-03 | Should | CSV export of predefined reports, using the same authorization and filters as the report UI. |

**Proposed metric definitions (validate with client):**

- Open pipeline: count of current non-closed, non-archived leads in the accessible scope.
- Won and Lost: leads with respective outcomes whose closure dates fall within the selected interval; do not double count a lead from repeated closure events without an agreed rule.
- Win rate: Won / (Won + Lost) for the same closure-date interval; display N/A if there are no closed leads.
- Follow-up completion rate: tasks due within the reporting interval completed by the due timestamp / non-cancelled tasks due within that interval.
- Sales value: sum of values recorded on Won leads in the interval, if value and business currency are confirmed. This represents recorded deal value, not collected revenue.
- Activity volume: logged sales interactions during the selected interval.

## 5. Key user journeys and interface

1. **Admin onboarding:** Sign in → invite staff → set roles/team → verify team visibility.
2. **Lead lifecycle:** Create prospect → assign owner → qualify/update stage → record proposal → close Won/Lost → link a customer when Won.
3. **Follow-up:** Open a lead → schedule call → receive reminder → log outcome → complete or reschedule task.
4. **Management:** Open team dashboard → inspect pipeline/overdue work → filter by representative → open source records → reassign follow-up if needed.

### Proposed application screens

- Login / password reset
- Dashboard (role-specific)
- Customers list and customer detail
- Leads pipeline / list and lead detail
- Tasks and follow-ups
- Activity timeline
- Reports and analytics
- Notification inbox
- User/team management and settings (admin)

Desktop uses clear navigation, tables and a pipeline board. Mobile uses a compact navigation pattern and touch-friendly lists/cards; all essential actions must work without desktop-only drag-and-drop. Detailed wireframes follow scope approval.

## 6. Data and business rules

Conceptual entities (not a finalized SQL schema):

| Entity | Key relationships |
|---|---|
| User, role, team | Auth identity mapped to an active staff record and authorized team(s) |
| Customer/contact | Owner; linked leads, tasks and activities |
| Lead | Owner, pipeline stage, optional customer, optional deal value and closure outcome |
| Lead stage / assignment history | Lead, actor, prior/new state and timestamp |
| Task/follow-up | Assignee, lead or customer, due time, status and completion metadata |
| Activity | Actor, lead or customer, event type and time |
| Notification, device subscription, reminder delivery | Recipient, source task, channel, delivery state |
| Audit event | Actor, action, affected entity and timestamp |

- Enforce foreign keys and required fields; protect historical records with archiving rather than routine hard deletion.
- Store timestamps in UTC and display using the agreed business/user timezone. Use appropriate fixed-precision numeric types and an agreed currency for deal values.
- Use indexed owner, stage, due-date and report-date queries; paginate lists.
- Use database transactions for operations that must succeed together (e.g. closing a lead and writing its history), and idempotency for retried jobs.
- Define data retention, personal-data deletion and restore procedures with the client before production.

## 7. Non-functional requirements

The performance and operational values below are proposed acceptance targets; validate against expected data volumes, usage and budget.

| ID | Requirement |
|---|---|
| NFR-01 Security | HTTPS everywhere; backend token verification, deny-by-default authorization, parameterized database access, input validation, secret management, and rate limiting on sensitive endpoints. Database credentials remain server-side. |
| NFR-02 Access isolation | No unauthorized read or mutation is permitted in cross-user/team and privilege-escalation tests. Audit access and administrative changes; avoid logging sensitive customer data. |
| NFR-03 Performance | Target p95 API latency ≤ 500 ms for typical list/detail operations after warm-up, with a representative dataset and agreed concurrent workload. Track cold-start performance separately; agree report-specific targets. |
| NFR-04 Reliability | Scheduled reminders are durable, recover from retryable failures, and have monitoring for persistent errors. Proposed target: 95% of reminders handed to available delivery providers within five minutes of schedule; delivery to end devices is outside system control. |
| NFR-05 Responsive UX | Core workflows work at 360 px mobile width and common desktop sizes on the agreed current browsers. Keyboard access, labeled controls, sensible contrast and actionable error/loading/empty states are required. |
| NFR-06 Data protection | Automated backups on the production plan; verify a restore before launch. Recovery point/time objectives and retention require agreement. |
| NFR-07 Maintainability | Version-controlled code and migrations, separate development/staging/production configuration, CI checks and deploy/runbook documentation. |
| NFR-08 Observability | Structured logs and alerts for API failures, reminder failures, database connection issues and abnormal resource usage. |

## 8. Proposed technical approach

This is an implementation proposal, separate from the product acceptance requirements. Prefer a modular monolith initially rather than microservices.

| Layer | Proposed technology |
|---|---|
| Responsive web app | React, TypeScript, Vite; PWA/service worker |
| UI | Tailwind CSS, shadcn/ui |
| Client server-state | TanStack Query |
| API | Express.js and Node.js/TypeScript on Firebase Cloud Functions Gen 2 |
| Database | Managed Neon PostgreSQL; Singapore if acceptable |
| ORM and migrations | Drizzle ORM + Drizzle Kit; local PostgreSQL via Docker for development |
| Auth | Firebase Authentication; backend checks active staff membership, roles and record ownership |
| Background jobs | Cloud Tasks and Cloud Scheduler; PostgreSQL as source of reminder state |
| Notifications | Firebase Cloud Messaging, Resend (email), SQL-backed in-app inbox |
| Charts | Recharts |
| Hosting | Firebase Hosting |
| Validation and testing | Zod, Vitest, Playwright |

```text
Staff browser / PWA
    ├── Firebase Auth (identity)
    └── HTTPS API (verified token)
            ├── Authorization + CRM modules
            ├── Drizzle → Neon PostgreSQL
            └── Scheduled/task workers
                    ├── PostgreSQL notification inbox
                    ├── FCM web push
                    └── Resend email
                        ↑
                  Cloud Tasks / Scheduler
```

**Deployment decisions:** Co-locate backend and database in Singapore to reduce round trips. Use pooled runtime database connections and a separate migration connection. If India-only data hosting is required, evaluate Cloud SQL for PostgreSQL and Functions in Mumbai; separately verify residency of authentication, push/email services, backups and logs. Do not assume all services meet India-only requirements merely because the database does.

Use an authenticated, versioned REST API for the web app and documented integration-ready endpoints. The estimate includes the API used by the CRM; any named third-party integration, public API or webhook contract needs separate definition.

## 9. Delivery plan and indicative cost

Estimated for one developer implementing an agreed, bounded MVP. Effort includes core implementation and testing; client feedback, complex integrations, data migration and new features may extend it.

| Phase | Estimated effort | Deliverable |
|---|---:|---|
| Discovery and design | 16–20 h | Approved scope, workflows, wireframes, schema and API outline |
| Foundation and user access | 24–32 h | Project setup, auth, role/team controls, staging |
| Customer and lead management | 32–44 h | Customer records, pipeline, assignment and stage history |
| Tasks, activities and notifications | 36–52 h | Follow-ups, activity timeline, durable reminders, three channels |
| Dashboards and reporting | 24–36 h | Role dashboards and agreed filtered KPIs |
| QA, UAT and deployment | 28–36 h | Security/access tests, responsive tests, fixes, production release and handover |
| **Total** | **160–220 h** | **MVP** |

**Indicative calendar:** 5–7 weeks, assuming roughly 32 hours/week and timely feedback. Review estimates after discovery and design approval.

- Client's listed budget: ₹400–750/hour.
- Estimate at a proposed ₹750/hour: **₹1,20,000–₹1,65,000**.
- At ₹400/hour, the same estimated effort would cost ₹64,000–₹88,000.
- Excludes recurring cloud/database/email charges, taxes (if applicable), paid integrations, and ongoing support after the agreed handover/defect-fix period. The final duration, rate, change-control terms and payment milestones require client approval.

## 10. Release and acceptance

- Client signs off on MVP scope, stage rules, fields, permissions, metrics and design.
- Unit, integration and end-to-end tests pass, including authorization, closure/assignment, and notification retry/rescheduling cases.
- UAT: admin, manager and representative complete the core journeys on desktop and agreed mobile browsers; report counts reconcile with a known dataset.
- Production-like backup/restore is tested; deploy secrets, monitoring and rollback instructions are configured.
- No critical security or blocking functional defects remain.
- Deliver source code, migration files, deployment/configuration instructions, user guide and administrator handover. Confirm ownership of production accounts, domain, billing and maintenance.

## 11. Open questions and risks

Resolve before final estimation or implementation:

1. Is this an internal CRM for one organization, or a product for multiple independent businesses? How are teams and managers structured?
2. Which customer and lead fields, mandatory validations, lead source values, and duplicate handling rules are required?
3. Can leads skip stages, regress, close early or reopen? Are Lost reasons and Won deal values mandatory? How does a Won lead relate to a customer?
4. Who may view, reassign, edit or archive records outside their own team? Do customers have multiple contacts or owners?
5. Which task types, reminder offsets, recurring schedules, escalation rules, time zones and notification preferences are required?
6. Is a PWA acceptable for mobile notifications, including the iOS installation requirement, or are native apps expected?
7. Which KPIs, filters, historical reporting periods, deal currencies and report exports are needed?
8. What does “core business operations” include? Which specific external systems must be integrated, and what API operations are required?
9. Is there existing customer/lead data to migrate? What approximate user count, records, traffic, data residency, retention and backup requirements apply?
10. Which client-owned accounts, branding, domain, browser/device support, acceptance process and post-launch support arrangements are expected?

**Principal risks:** scope expansion through undefined operations/integrations; mismatch between PWA and native notification expectations; unreliable permission rules if team ownership is unspecified; database cost/latency at sustained usage; and inaccurate cost or performance estimates without workload data. Resolve the questions above and validate with an early end-to-end pilot before committing to the full build.

## 12. References and source boundary

Product requirements are derived from the client's supplied CRM brief. Additional behaviors, metrics, permissions, exclusions, estimates and implementation choices are proposals for stakeholder validation.

PRD methodology (purpose, goals, assumptions, requirements, scope and measurable acceptance):

- Atlassian, [How to create a product requirements document](https://www.atlassian.com/agile/product-management/requirements).
- Atlassian, [Product requirements document template](https://www.atlassian.com/software/confluence/templates/product-requirements).
- ProductPlan, [Product Requirements Document](https://www.productplan.com/glossary/product-requirements-document).
- Pendo, [PRD template and review workflow](https://www.pendo.io/product-led/artifacts/product-requirements-document-prd-template/).

Technical dependencies:

- Firebase, [Get started with FCM in web apps](https://firebase.google.com/docs/cloud-messaging/web/get-started).
- WebKit, [Web Push for web apps on iOS and iPadOS](https://webkit.org/blog/13878/web-push-for-web-apps-on-ios-and-ipados/).
- Neon, [Regions](https://neon.com/docs/introduction/regions), [connection pooling](https://neon.com/docs/connect/connection-pooling).
- Firebase, [Cloud Functions locations](https://firebase.google.com/docs/functions/locations).

**Revision policy:** Keep this PRD updated as the client resolves assumptions. Any new scope after approval should be assessed for effort, cost, impact and acceptance criteria before being added to the release.

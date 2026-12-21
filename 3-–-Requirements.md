# Requirements

Each requirement has an ID, a testable statement, and a status.

| Status | Meaning |
| --- | --- |
| **Done** | Works end to end in the UI |
| **API only** | The API and database support it, but there is no UI yet |
| **Planned** | Not built. Details are in [Future Roadmap](7-%E2%80%93-Future-Roadmap) |

## Functional requirements

### Accounts and access

| ID | Requirement | Status |
| --- | --- | --- |
| AC-1 | A user can sign in with email and password and is assigned one role: student, supervisor or admin | Done |
| AC-2 | After sign-in, each user lands on their own home page (`/student-home`, `/supervisor-home` or `/admin-home`) | Done |
| AC-3 | A signed-out user who opens a protected page is sent to sign-in and returned to that page afterwards | Done |
| AC-4 | A user who opens a page for another role is redirected to their own home. The API and database also refuse the data | Done |
| AC-5 | Users sign in with their uOttawa Microsoft account (or creates their account separately)| Planned |

### Students

| ID | Requirement | Status |
| --- | --- | --- |
| ST-1 | A student can start a request about a project with a message of up to 2000 characters | Done |
| ST-2 | The creator can add friends by email, up to the admin-set group size. An email that is not a registered student is rejected | Done |
| ST-3 | A student keeps one PDF résumé and one PDF transcript on their profile, 2 MB each at most. A supervisor can read them once the student is on a request that has been sent | Done |
| ST-4 | A member can send the request, which opens a prefilled Outlook message to the supervisor and records that it was sent once the student confirms | Done |
| ST-5 | A member can accept or decline an offer. Accepting one offer is permanent, unless its project is later deleted: the student's other pending offers become ineligible and they can't join new requests, after asking them to confirm | Done |
| ST-6 | A member can leave a request. A creator can remove a friend from a draft | Done |
| ST-7 | A student can see their requests with their status | Done |
| ST-8 | A student can browse, search and filter projects and supervisors by topic, status and date | Done |
| ST-9 | A student can save and unsave projects | Done |
| ST-10 | A student can edit their profile and topic interests | Done |
| ST-11 | A student receives project recommendations based on their interests | Planned |
| ST-12 | The student who made a request can withdraw it while it is sent or offered, until any student has accepted. Withdrawing closes it and ends the supervisor's access to the files | Done |
| ST-13 | A supervisor's page has a Contact supervisor button that opens an Outlook message to them. Nothing is saved in the portal | Done |

### Supervisors

| ID | Requirement | Status |
| --- | --- | --- |
| SU-1 | A supervisor can see the requests sent to them | Done |
| SU-2 | A supervisor can open a request, read its message, see its students and view every member's files | Done |
| SU-3 | A supervisor can offer a match on a sent request, or close any request | Done |
| SU-4 | A supervisor can create, edit, archive and delete their own projects, with topic tags and a status. Topics come from a fixed set of nine plus Other, for projects that fit none | Done |
| SU-5 | A supervisor can edit their profile (contact email, external link, about me, topics) and set whether they accept inquiries | Done |
| SU-4a | A supervisor deleting a project also deletes its requests and releases any student who had accepted it, so they can request again | Done |
| SU-6 | A supervisor cannot edit another supervisor's projects or profile | Done (API and database) |

### Admins

| ID | Requirement | Status |
| --- | --- | --- |
| AD-1 | An admin can view all projects, students, supervisors and inquiries, and edit or delete projects (including changing a project's supervisor) and edit student and supervisor profiles | Done |
| AD-2 | The admin project, student and supervisor lists load 25 rows at a time, with search, filters and sorting applied across all projects | Done |
| AD-3 | An admin can archive all projects or unarchive all projects. Each asks for confirmation first | Done |
| AD-4 | An admin can set the maximum group size from 1 to 10. Lowering it never removes existing members | Done |
| AD-5 | An admin can view insights: project, supervisor, topic and inquiry statistics, and the flow of inquiries by status | Done |
| AD-6 | An admin can export any table as CSV, Excel, JSON or PDF. Supervisor email addresses are included only if the admin ticks the option | Done |

### Requests (rules)

| ID | Requirement | Status |
| --- | --- | --- |
| RQ-1 | A request moves only through these statuses: draft, sent, offered, matched, closed | Done |
| RQ-2 | A request becomes `matched` only when every remaining member has answered and at least one accepted | Done |
| RQ-3 | A request is closed when the supervisor closes it, the student who made it withdraws it, or every member declines | Done |
| RQ-4 | A member who declines is removed from the request, along with their files | Done |
| RQ-5 | Deleting a project deletes its requests and releases any students who had accepted it | Done |
| RQ-6 | A project becomes taken once any student accepts it. It then accepts no new requests, and the supervisor's own status for it is unchanged | Done |
| RQ-7 | A student can accept only one project. Their other pending offers become ineligible | Done |

## Non-functional requirements

| ID | Area | Requirement |
| --- | --- | --- |
| NF-1 | Security | Access is enforced by Postgres row-level security as well as by the API. A request that the API wrongly allowed is still refused by the database |
| NF-2 | Security | Passwords are stored by Supabase Auth only. The app and its database never see or store them |
| NF-3 | Security | The secret key bypasses row-level security. It is never used in the browser or committed to the repository |
| NF-4 | Privacy | Uploaded files are in a private bucket. Viewing needs a signed link that expires after 5 minutes and is issued only to the request's members, its supervisor and admins |
| NF-5 | Privacy | Student emails are visible only to members of the same request, the supervisor of that request and admins |
| NF-6 | Sessions | Login tokens expire after 1 hour |
| NF-7 | Input limits | Messages are at most 2000 characters, files are PDF only and at most 2 MB, and a group has 1 to 10 members |
| NF-8 | Cost | The system runs within the Supabase free tier: 500 MB database, 1 GB storage, 5 GB egress per month |
| NF-9 | Scalability | List endpoints are paged (the admin project list allows up to 100 per page), so large tables do not load at once |
| NF-10 | Maintainability | The schema is plain versioned SQL, and the API follows Controller, Service, Repository layering |
| NF-11 | Quality | Every pull request runs the C# tests and, when the database changes, the row-level-security tests. A failure blocks the check |
| NF-12 | Portability | A new developer can run the project on macOS, Linux or Windows (WSL) in about 15 minutes, with tool versions pinned by mise |
| NF-13 | Usability | The interface follows `frontend/BRAND.md` and works in current desktop browsers |
| NF-14 | Accessibility | Meets WCAG 2.2 AA and is usable on mobile. Below 700px wide the sidebar becomes a bottom icon bar, with a top bar for the logo and Sign out. Neither has been audited yet |

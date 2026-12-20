# System Architecture 

## Feature List

### Priority Levels

- **Must Have**: Required for the core system to function.
- **Should Have**: Important, but not required for the minimum viable product.
- **Could Have**: Useful enhancement if time permits.
- **Won't Have**: Out of scope for the current version.

### Feature Matrix

| ID | Feature | Description | Priority | Primary User |
|---|---|---|---|---|
| F-01 | User Authentication | A base level of authentication should be established letting users sign in as a student, supervisor, or admin. True authentication will not be the focus of the MVP; however, users must be able to assume the aforementioned roles in order to properly use the interface. The landing page will let users either sign in or create an account. Creating an account (for now) will allow users to pick their roles rather than have them assumed through Microsoft. Authentication will use a cloud database (likely Supabase). | Must Have | All Users |
| F-02 | Application Database | Refer to [Database Design](#database-design). | Must Have | N/A |
| F-03 | Supervisor Profile | A details page containing supervisor metadata and project information. The metadata will contain: Supervisor Name, Supervisor Contact Information, Topic Interests, External URL, and an About Me. The project information will have all the relevant details about the supervisor's projects (same as shown in the project table). Supervisors will also have the ability to add, edit, or delete projects from here. Students will have a read-only version of this page, where they can take actions to apply to projects or reach out to professors directly. | Must Have | Supervisors |
| F-04 | Supervisor Inquiry Status | Allows supervisors to toggle whether they are accepting inquiries. Supervisors can set this on their details page. Any professors who are not accepting inquiries will have their information greyed out on the supervisor and/or project tables. | Should Have | Students |
| F-05 | Project Creation | A wizard/form where supervisors can create new project postings. The form will contain the same project information as described in the project table. | Must Have | Supervisors |
| F-06 | Project Edit | A wizard/form where supervisors can edit their existing project postings. Supervisors can edit all project information here. | Must Have | Supervisors |
| F-07 | Change Project Status | An inline drop-down list on the supervisor details page where supervisors can update/change the status of their projects (i.e. available, unavailable, etc.). | Could Have | Supervisors |
| F-08 | Project Browsing | A table with the following columns: Project Name, Project Description, Date Posted, Professor Name/Details, External URL (optional), Availability, and Topic Tags. This is where students will go to see posted projects and take actions towards applying for them. | Must Have | Students |
| F-09 | Project Searching/Filtering | A toolbar where users can search by Project Name and Professor Name. Users can also filter the projects by Date Posted, Availability, and Topic Tags. | Should Have | Students |
| F-10 | Project/Supervisor Inquiry | Allows students to contact supervisors through a form. Students can include a message, and the form may be linked to a specific project or submitted as a general inquiry. | Must Have | Students |
| F-11 | File Attachments | Allows students to attach supporting documents, such as a CV or transcript, when submitting a project application or contacting a supervisor. | Could Have | Students |
| F-12 | Student Inquiries | A table containing the supervisors and their projects that a student has inquired about. After sending an inquiry, this table is automatically updated to the current list of inquiries. This feature could also contain functionality to remove or disable projects from the project table when they have already been inquired about. | Could Have | Students |
| F-13 | Data Exports | An export feature allowing users (likely just the Admin) to download the projects and professor data as a spreadsheet (.xlsx/.csv). | Could Have | Admin |

# Authentication

## Overview

A user logs in. Supabase Auth issues a token at that moment. This is the one-time step where the access-token hook runs, looks up the user's role, and writes it onto the token before handing it back. That token now represents "this specific user, with this role," and gets reused for every request until it expires.

From there, per request:

1. The request goes out with that token attached.
2. The API verifies the token is genuine and pulls the user's real id (and role) out of it.
3. Before running any query, the API opens a transaction and tells Postgres who's asking — sets the session's identity to that verified id, scoped to just this one transaction.
4. The API runs the actual query.
5. Postgres checks the result against its policies, using that identity. A policy like "you can only touch rows that belong to you" now has something real to check against, because the session knows who's asking.

## Users & Roles

`public.users` extends `auth.users` (Supabase-managed) with the one column everything else depends on: role.

**Responsibilities:**

- store id (FK -> auth.users), email, and role (student/supervisor/admin)
- provisioned upon signup

**Example:**

```
User signs up (role passed in signup metadata)
      ↓
 auth.users insert
      ↓
 handle_new_user() trigger
      ↓
 public.users row created
```

## Row Level Security

Enforced inside the database (Postgres) regardless of what's calling it.

**Responsibilities:**

- restrict each table's rows to the users allowed to see or edit them
- provide an admin bypass via a small helper function
- stand as the enforced record of intended access, even where a mediating API also authorizes

**Note:** RLS only protects a caller that connects as the authenticated user. A shared-connection API must propagate identity for it to be load-bearing rather than decorative. For example, `auth.uid()` just reads a session-local setting (`request.jwt.claims`). Supabase's own client sets it per request with `SET LOCAL request.jwt.claims = '...'` right before each query, scoped to that one transaction so it can't leak across pooled connections. A mediating API would need to do the same: verify the JWT, then run that `SET LOCAL` on the same transaction as the actual query for RLS to resolve real users instead of nothing. The API must support this.

## Auth Hook

Where schema data becomes an identity claim — runs once, at token issuance, not on every request.

**Explained:**

A JWT gets made once, when you log in. After that it just gets reused on every request until it expires an hour or so later.

So there's a choice about when to figure out someone's role. You could check it every single time a request comes in: pull the user id off the token, hit the database, ask "student or supervisor?" Works fine, but it's a database trip on every request for an answer that basically never changes.

Or you check once, right when the token gets made, and just write the answer into the token. That's the hook. At login, Supabase calls your function, it looks up the role one time, and stamps it onto the token as `user_role`. From then on the role is just sitting there in the token. Nothing downstream has to ask again, it's already known.

One thing worth knowing: if someone's role changes while they're still logged in, their current token still has the old role until it expires and they get a new one. Doesn't come up much for this app though.

**Responsibilities:**

- fire when Supabase Auth issues a token
- read the signing-in user's role from `public.users`
- write it onto the JWT as a `user_role` claim, so downstream consumers never need a DB round-trip to know who someone is

**Example:**

```
Sign-in
      ↓
 Supabase Auth issues token
      ↓
 custom_access_token_hook()
      ↓
 reads public.users.role
      ↓
 user_role claim written onto JWT
```

## Terraform

Provisions the platform the schema and hook run on top of.

**Responsibilities:**

- provision the Supabase project
- configure auth settings (site URL, JWT expiry, signup rules)
- register the custom access token hook with Auth
- pre-stage the Azure AD app registration for future uOttawa SSO, ahead of actually having access

## Schema at a Glance

| Object | Type | Purpose |
| --- | --- | --- |
| `auth.users` | table (Supabase-managed) | Login credentials — email, password hash. Not ours to edit; `public.users` extends it |
| `public.users` | table | App identity: id, email, role |
| `user_role` | enum | `student` \| `supervisor` \| `admin` |
| `handle_new_user()` | trigger fn | Provisions `public.users` row on signup |
| `set_updated_at()` | trigger fn | Maintains `updated_at` on any row change |
| `custom_access_token_hook()` | Auth hook fn | Stamps `user_role` onto the JWT |
| `current_user_role()` | helper fn | Non-recursive role lookup for admin policies |

| RLS policy | Table | Meaning | Rule |
| --- | --- | --- | --- |
| `users_select_own` | `users` | You can see your own row, nobody else's | `auth.uid() = id` |
| `users_update_own` | `users` | You can edit your own row, nobody else's | `auth.uid() = id` |
| `users_admin_full_access` | `users` | Admins can see and edit every row | `current_user_role() = 'admin'` |

## File Structure

```
db/migrations/
  0001_users_and_role.sql
  0002_handle_new_user.sql
  0003_rls_users.sql
  0004_custom_access_token_hook.sql

infra/modules/supabase-cloud/
  main.tf          → project provisioning
  auth.tf          → auth config + hook registration
  variables.tf
  outputs.tf       → project_ref, api_url, db_connection_string

infra/azuread/
  tbd  → uOttawa SSO scaffold
```

# Database & Schema

The database is where posted projects, supervisor and student profiles, and the communication between them actually live. It builds directly on top of the identity layer (`public.users`, see [auth.](#authentication)). We have decided to use Supabase to house the data layer for this project, as it provides a generous free tier in both database & object storage:

500MB database, 1GB file storage, 5GB egress/month. Every design choice below (for example, a size-cap on attachments) is measured against these numbers. These numbers are verified as of Sept 22, 2026.

- Schema source of truth: `db/migrations/`
- General flow: `Migration file -> Postgres schema`, to keep the solution simple and portable should the database provider switch

**Ordering note:** The migration numbers below pick up at `0005`, after the four identity migrations found in the 'Authentication' section.

## Profiles

Two role-specific extensions of `users`: 1 for students, 1 for supervisors, since the two roles carry almost entirely different fields.

**Responsibilities:**

- store the metadata each role actually needs (contact info, about-me, availability toggle for supervisors; program for students)
- stay 1:1 with `users`
- own no relationships to other domains directly; projects and inquiries reference the profile, not `users`, so this table doesn't need to know about anything downstream of it

## Topics & Tagging

A single shared vocabulary of topics, reused across 3 relationships: what a supervisor is interested in, what a student is interested in, and what a project is tagged with.

**Responsibilities:**

- keep one canonical `topics` table so "Machine Learning" isn't duplicated as five similar strings
- 3 join tables connect it to supervisors, students, and projects independently to reduce cardinality in the larger tables
- insert-or-reuse a topic by name (case-insensitive) whenever any of the three relationships is edited

**Example:**

```
Supervisor adds interest "NLP"
      ↓
 topics: insert if not exists
      ↓
 supervisor_topic_interests: link supervisor_id + topic_id
```

## Projects

Owned entirely by the supervisor who created them, and available to browse by students.

**Responsibilities:**

- hold the postable content (title, description, external URL, status)
- enforce that only the owning supervisor can create/edit/delete their own postings
- carry a status a supervisor can change inline, separate from a full edit form

**Example:**

```
Supervisor changes dropdown to "unavailable"
      ↓
 UPDATE projects SET status
      ↓
 browsing table greys the row without a full edit
```

## Inquiries & Attachments

A student's interest becomes one outbound record; the actual back-and-forth happens over email, in the supervisor's own inbox, not inside the app. The database only needs to track that the inquiry happened and where it stands.

**Responsibilities:**

- record the message, its status (pending/viewed/responded/closed), and who it's between
- allow `project_id` to be null for a general inquiry, and to survive the referenced project later being deleted
- let the student attach a resume/CV directly to Storage — the file bytes never pass through the app's own server or function memory, only the resulting metadata reaches Postgres
- keep attachments small by policy (<=2MB/file), so the free-tier storage budget stays a non-issue rather than something to monitor

**MVP email sending:** without real uOttawa auth, the app can't send _as_ the student, so mail goes out from a shared service account (e.g. `noreply@<portal-domain>` via Resend/SendGrid). To keep the reply path usable, the email sets `Reply-To` to the student's own address, CCs the student on the send (so they have their own copy/confirmation it went out), and states the student's email in the message body as a plain-text fallback — so a supervisor hitting "reply" reaches the student directly even though the message didn't technically originate from them.

**Ideal architecture:** an authorized service account that will fulfill the same responsibility as the MVP

**Example:**

```
Student submits inquiry, attaches CV
      ↓
 CV uploads client → Storage directly (signed URL)
      ↓
 inquiries: insert (student_id, supervisor_id, project_id?, message)
      ↓
 inquiry_attachments: insert (storage_path, mime_type, size_bytes)
      ↓
 email sent via service account
   From: noreply@portal · Reply-To: student's email · CC: student
   Body includes student's email as plain-text fallback
      ↓
 supervisor replies — lands in student's inbox directly, not back through the app
```

## Saved Projects (Wishlist)

A student's own shortlist, separate from inquiries, since saving isn't the same act as applying.

**Responsibilities:**

- a simple join between student and project, with nothing beyond when it was saved
- the "projects already inquired about" view is a query over `inquiries`, not a separate table — this is the only table this domain actually needs

## Schema at a Glance

| Table | Key columns | Owner / access |
| --- | --- | --- |
| `student_profiles` | `user_id` (PK/FK), `display_name`, `program` | Student, own row only |
| `supervisor_profiles` | `user_id` (PK/FK), `display_name`, `contact_email`, `accepting_inquiries` | Supervisor, own row only |
| `topics` | `id`, `name` (unique, case-insensitive) | Shared, read by all |
| `supervisor_topic_interests` | `supervisor_id`, `topic_id` | Supervisor, own rows |
| `student_topic_interests` | `student_id`, `topic_id` | Student, own rows |
| `projects` | `id`, `supervisor_id`, `title`, `status` | Supervisor, own rows; readable by all |
| `project_topic_tags` | `project_id`, `topic_id` | Owning supervisor |
| `inquiries` | `id`, `student_id`, `supervisor_id`, `project_id?`, `status` | Student & supervisor involved |
| `inquiry_attachments` | `id`, `inquiry_id`, `storage_path`, `size_bytes` | Inherits from parent inquiry |
| `student_saved_projects` | `student_id`, `project_id` | Student, own rows |

## Storage vs. Database

`inquiry_attachments` only ever holds a path and some metadata — the file itself lives in a separate system with its own quota, never in Postgres.

| | Lives in | Free-tier cap | What's there |
| --- | --- | --- | --- |
| File bytes | Supabase Storage (object storage, S3-compatible) | 1GB | The actual PDF |
| `storage_path`, `mime_type`, `size_bytes` | Postgres (`inquiry_attachments`) | 500MB (shared with every other table) | A ~200-byte row pointing at the file |

Bucket layout: `inquiry-attachments/<student_id>/<inquiry_id>/<file_name>`

**Upload flow** — the file never touches the app's own server or function memory:

```
Browser requests a signed upload URL
      ↓
 Browser uploads PDF directly to Storage (not through the API)
      ↓
 Browser reports success + path back to the API
      ↓
 inquiry_attachments: insert (storage_path, mime_type, size_bytes) — metadata only
```

## File Structure

```
db/migrations/
  0005_profiles.sql
  0006_topics.sql
  0007_projects.sql
  0008_project_topic_tags.sql
  0009_inquiries.sql
  0010_inquiry_attachments.sql
  0011_saved_projects.sql
  0012_topic_tags.sql
  0013_app_settings.sql
```

`app_settings` holds the admin-editable settings, currently the maximum inquiry group size (1 to 10, default 3). Migrations continue after `0001–0004`. RLS policies for each table are defined in the same migration as the table itself, following the pattern set in `0003_rls_users.sql`, not deferred to a separate pass.



# API Design

## Overview

The API provides the interface between the frontend application and backend services.

* Base route: `/api/v1`

* General request flow: `Client -> Controller -> Service -> Repository -> Postgres`

The full endpoint list with examples is in the [backend README](https://github.com/AlexSeiffert/CSI4900-Project-Portal/blob/main/backend/README.md).

## Architecture

### Controllers
Controllers are the entry point for API endpoints.

Responsibilities:
* receive HTTP requests
* read route/query/body parameters
* perform basic request validation
* call the appropriate service or orchestration
* return the HTTP response

Controllers should remain thin and not contain complex business logic. 

Example:

`POST /projects -> ProjectsController -> ProjectService`

### Services

Services handle logic for a single application domain/ resource.

Typical responsibilities:
* CRUD operations
* domain-specific validation
* reading/ writing data
* enforcing resource related rules

Examples:
```
ProjectService
SupervisorService
InquiryService
StudentService
SavedProjectService
SettingsService
TopicService
```

Each service talks to the database through a repository in `Repositories/`. As a general rule: **services should not call other services**.

### Orchestrations

Orchestrations handle workflows involving multiple services. The `Orchestrations/` folder exists but is empty, because no workflow has needed one yet. Inquiries are handled by `InquiryService` alone, and the student sends the email themselves through Outlook.

General rule: **controllers handle HTTP, services handle one domain, and orchestrations coordinate multiple services.**

## Endpoint Conversations 
### Base Route

All endpoints use:

`/api/v1`

### Resource Naming

Routes should use:
* lowercase resource name
* plural resource names
* no verbs in paths, because the HTTP method is the action
* filters as sub-resources, such as `/projects/supervisors/{id}`

The convention is `/{resource}` and `/{resource}/{id}`.

### HTTP Methods

The HTTP method says what the request does.

Need | Endpoint
-- | --
Get all projects | GET /projects
Get project by ID | GET /projects/{id}
Get projects by supervisor | GET /projects/supervisors/{supervisorId}
Get projects by status | GET /projects/statuses/{status}
Get projects by topic | GET /projects/topics/{topicId}
Create a project | POST /projects
Update a project | PUT /projects/{id}
Delete a project | DELETE /projects/{id}

## Request and Response Conventions 

Using: `Content-Type: application/json`

For successful requests:

```
200 OK
201 Created
204 No Content
```

## Error Handling

Errors use the standard ASP.NET Core problem-details JSON (`status`, `title`, `detail`, `traceId`). `ApiExceptionHandler` in `Middleware/` turns exceptions into these codes:

```
400 Bad Request
401 Unauthorized
403 Forbidden
404 Not Found
409 Conflict
503 Service Unavailable (attachment storage not configured)
500 Internal Server Error
```

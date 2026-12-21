# Architecture

uoProjects has three parts. A Blazor WebAssembly frontend calls an ASP.NET Core API. The API reads and writes a Supabase Postgres database, which enforces access with row-level security (RLS).

```
Browser (Blazor WASM) ──JWT──▶ API (ASP.NET Core) ──caller identity──▶ Postgres (Supabase, RLS)
        │                                                                    ▲
        └── signed URL, PDFs only ──────────────▶ Supabase Storage ───────────┘ (access checked by RLS)
        └── sign-in ───────────▶ Supabase Auth (stamps the role on the token)
```

| Layer | Where | Responsibility |
| --- | --- | --- |
| Frontend | `frontend/uoProjects` | Pages, role-based routing, calls the API |
| API | `backend/API` | Validates requests, applies business rules, passes the caller's identity to Postgres |
| Database | `db/migrations` | Schema, RLS policies, triggers. This is the source of truth for access rules |
| Infrastructure | `infra/` | Terraform for the Supabase project and its auth settings |

# Authentication

## Flow

1. The user signs in with Supabase Auth from the frontend.
2. At token issue, the `custom_access_token_hook()` looks up the role in `public.users` and writes it onto the JWT as `user_role`. The role is read once at login, so a role change applies at the user's next sign-in.
3. The frontend sends the token on every API call.
4. The API verifies the token, then opens a transaction and sets the verified user id as the Postgres session identity (`request.jwt.claims`), scoped to that transaction.
5. Postgres checks every query against its RLS policies using that identity.

In Development the API also accepts an `X-Dev-User-Id` header, which Swagger's "Development" login uses. It is not available in production.

## Users and roles

`public.users` extends Supabase's `auth.users` with the `role` (`student`, `supervisor` or `admin`). The `handle_new_user()` trigger creates the row at signup from the role in the signup metadata, and a second trigger creates the matching profile row. A trigger blocks role changes made by ordinary users.

**Known gap:** because the role comes from signup metadata, a public signup can request `admin`. See [Deployment](6-%E2%80%93-Deployment#before-going-public).

## Row-level security

RLS is the enforced record of who may see or change what. The API also authorizes requests, but the database does not rely on it. `current_user_role()` is a non-recursive helper that admin policies use, and every table's policies are defined in the same migration as the table.

## Frontend routing

`RoleGate` sends signed-out users to `/login?returnUrl=…`, which returns them after sign-in. It sends users with the wrong role to their own home page: `/student-home`, `/supervisor-home` or `/admin-home`.

## Infrastructure

Terraform (`infra/modules/supabase-cloud`) creates the Supabase project, sets the auth options (site URL, 1-hour JWT expiry, signup rules) and registers the access-token hook. `infra/azuread` is an inactive scaffold for uOttawa Microsoft sign-in. It is blocked on tenant access.

# Database

The schema lives only in `db/migrations/*.sql`, applied in order by `node db/seed/database.mjs`. EF Core does not manage it. Postgres and Storage run on Supabase's free tier (500 MB database, 1 GB files, 5 GB egress a month), which is why attachments are capped at 2 MB.

## Tables

| Table | Key columns | Who can use it |
| --- | --- | --- |
| `users` | `id`, `email`, `role` | Own row. Admins see all |
| `student_profiles` | `user_id`, `display_name` | The student. Admins |
| `supervisor_profiles` | `user_id`, `display_name`, `contact_email`, `external_url`, `about_me`, `accepting_inquiries` | The supervisor edits. Everyone reads |
| `topics` | `id`, `name` (unique ignoring case) | Everyone reads. Written only through `get_or_create_topic()` |
| `supervisor_topic_interests`, `student_topic_interests`, `project_topic_tags` | profile or project id plus `topic_id` | The owner |
| `projects` | `supervisor_id`, `title`, `description`, `external_url`, `status` (`available`, `unavailable`, `archived`), `posted_at` | The owning supervisor and admins write. Everyone reads |
| `inquiries` | `student_id` (creator), `supervisor_id`, `project_id` (inquiries are deleted with their project), `status`, `message` (2000 characters at most), `sent_at`, `sent_by_student_id`, `request_key` | Members, the supervisor (once it is not a draft) and admins |
| `inquiry_members` | `inquiry_id`, `student_id`, `response` (`pending`, `accepted`, `declined`, `ineligible`) | Members, the supervisor and admins |
| `student_commitments` | `student_id` (primary key), `inquiry_id`, `accepted_at` | Read-only: the student and admins. Written by triggers |
| `student_files` | `student_id`, `kind` (`resume`, `transcript`), `storage_path`, `size_bytes` (2 MB at most) | The student. A supervisor can read files of students on a sent, offered or accepted request |
| `inquiry_attachments` | `inquiry_id`, `student_id`, `kind`, `storage_path`, `size_bytes` | Legacy per-request files, no longer written |
| `student_saved_projects` | `student_id`, `project_id`, `saved_at` | The student |
| `app_settings` | a single row with `max_group_size` (1 to 10, default 3) | Everyone reads. Admins write |

## Topics

One shared `topics` table is tagged onto projects and listed as supervisor and student interests. The app uses a fixed set of nine topics plus **Other** for projects that fit none of them: AI/ML, Software Engineering, Web & Mobile, Security & Privacy, Data & Databases, Systems & Networks, HCI & Design, Games & Graphics and Theory & Algorithms. Migration `0012` creates them and folds older topics into the closest match, or into Other. `get_or_create_topic()` reuses an existing topic regardless of case, so "NLP" and "nlp" never become two rows.

## Projects

A supervisor owns their projects. The database policies and the API both allow only the owner or an admin to edit or delete one.

- A project is **taken** once any student has accepted it through an inquiry (`taken_project_ids()`). The API adds a read-only `taken` flag to each project. A taken project accepts no new inquiries, and the supervisor's own `status` is left unchanged.
- `delete_project()` deletes the project together with its inquiries and the students' acceptances on them, in one transaction under the shared workflow lock. The students become free to request again, as if the match never happened.

## Inquiries

An inquiry (shown as a request in the app) is a group request to a supervisor, usually about one project. `project_id` is null for a general inquiry.

```
draft ──▶ sent ──▶ offered ──▶ matched
                      │
any status ───────────┴──▶ closed (supervisor closes it, creator withdraws it, or nobody accepts)
```

- The creator adds friends by email, up to `max_group_size`. The members table and a trigger enforce the limit.
- A supervisor cannot see a request until it has been sent. Drafts are visible only to their members.
- The app does not send email. It opens Outlook with a prefilled message to the supervisor, and a member confirms they sent it (`confirm_inquiry_sent()` sets `sent_at` and `sent_by_student_id`). `request_key` makes creating a request safe to retry.
- Moves through `offered`, `matched` and `closed` go through `offer_inquiry()` and `respond_to_inquiry()`, which take one shared lock so group answers across several inquiries stay consistent.
- A member declining is removed from the inquiry, and cannot leave while an offer to them is open.
- **One acceptance per student.** Accepting writes a row to `student_commitments` (permanent, unless the project is deleted). The student's pending answers on other open requests become `ineligible`, and they cannot create or join new requests.
- The student who made a `sent` or `offered` request can withdraw it (`POST /inquiries/{id}/close`) until any member has accepted. The API and the database both enforce this, and the supervisor's file access ends when the request closes.
- `respond_to_inquiry_with_status()` records an accept or decline and returns the resulting status. `matched` appears as "Accepted" in the interface.
- `matched` happens only when every remaining member has answered and at least one accepted. `closed` happens when nobody accepted.

## Student files

Each student keeps one PDF résumé and one PDF transcript on their profile (`student_files`). A new upload replaces the old file. Requests carry no uploads of their own.

```
Browser asks the API for an upload URL
      ↓
Browser PUTs the PDF straight to Supabase Storage (never through the API)
      ↓
Browser registers the file with the API → register_student_file() checks the stored object, then writes the row in student_files
      ↓
Owner, or a supervisor with a sent, offered or accepted request from that student,
opens it: API returns a 5-minute signed view link
```

Files sit in the private bucket `inquiry-attachments` (kept under its original name) at `<student_id>/profile/<kind>-<id>.pdf`. The bucket accepts PDFs of 2 MB at most. Registration checks the path, that the object exists, its MIME type and its real size, and a failed registration leaves the previous file in place. Storage policies decide who can read each file. The API calls Storage with the caller's own token, so it needs a real Supabase sign-in.

# API

ASP.NET Core Web API under `/api/v1`. The full endpoint list with examples is in the [backend README](https://github.com/AlexSeiffert/CSI4900-Project-Portal/blob/main/backend/README.md).

## Layers

`Controller → Service → Repository → Postgres`

| Layer | Responsibility |
| --- | --- |
| Controllers (`Controllers/`) | Read the HTTP request, call one service, return the response. No business logic |
| Services (`Services/`) | One domain each: Project, Inquiry, Student, Supervisor, SavedProject, Settings, Topic, StudentFile. Business rules and permission checks. A service does not call another service |
| Repositories (`Repositories/`) | Database access through EF Core. The caller's identity is passed to Postgres here |
| Orchestrations (`Orchestrations/`) | Reserved for workflows spanning several services. Empty, because none has been needed |
| `PortalReadService` | Read-only reads built for the catalogue and the admin dashboard, using direct EF projections instead of repositories |
| DTOs (`DTOs/`) | Response and request shapes |

## Conventions

- Routes are plural lowercase nouns with no verbs, and the HTTP method is the action. For example `GET /projects`, `GET /projects/{id}`, `POST /projects`, `PUT /projects/{id}` and `DELETE /projects/{id}`. Filters are sub-resources, such as `/projects/supervisors/{id}`, `/projects/statuses/{status}` and `/projects/topics/{id}`.
- `GET /projects/catalogue` returns the paged, server-filtered project list (10 rows by default). Admin dashboard data comes from `/admin` routes that need the Admin policy: a summary, aggregated insights, and paged student, supervisor, inquiry, project and saved-project lists (25 rows by default, 100 at most), plus record detail.
- Bodies are JSON. Success is 200, 201 or 204.
- Errors use ASP.NET Core problem-details JSON (`status`, `title`, `detail`, `traceId`). `ApiExceptionHandler` maps exceptions to 400, 401, 403, 404, 409 and 500. It returns 503 when attachment storage is not configured.
- Lists return basic fields. A single record adds its related supervisor, topics and inquiries.
- Updates to `topicIds` replace the whole set.

# Frontend

Blazor WebAssembly (.NET 10) with MudBlazor components and Tailwind CSS. Typed services in `Services/` call the API through one shared HTTP layer that handles timeouts, JSON and error notifications.

| Folder | Contents |
| --- | --- |
| `Pages/` | Routable views by feature: account, projects, students, supervisors, admin, errors |
| `Inquiries/` | The request flow, including the Outlook link and attachment uploads |
| `Admin/` | The admin dashboard: projects, insights, exports and settings tabs |
| `Auth/` | Sign-in state and `RoleGate` |
| `Components/`, `Layout/`, `Theming/`, `Styles/` | Shared UI, the MudBlazor theme and Tailwind input |

Below 700px wide the sidebar becomes a fixed bottom icon bar and a top bar (`MobileBar`) holds the logo and Sign out. Colours and typography are defined in `frontend/BRAND.md`. The [frontend README](https://github.com/AlexSeiffert/CSI4900-Project-Portal/blob/main/frontend/README.md) lists every route.

# Testing

| Suite | Covers | Runs |
| --- | --- | --- |
| `backend/tests/API.Tests` | Controllers, services, repositories and DTO mapping, on an in-memory database, which is allowed only in Development and Testing (other environments need PostgreSQL) | `dotnet test uoProjects.slnx` |
| `frontend/tests/uoProjects.Tests` | Frontend services | `dotnet test uoProjects.slnx` |
| `db/tests` (18 SQL files) | Triggers, constraints and RLS policies for every table, on a throwaway Supabase stack | GitHub Actions on pull requests that touch `db/**`. Needs Docker locally |

# Repository layout

```
backend/API/            Controllers, Services, Repositories, DTOs, Models, Storage, Auth, Middleware
backend/tests/API.Tests/
frontend/uoProjects/    Pages, Admin, Inquiries, Auth, Services, Components, Theming
frontend/tests/uoProjects.Tests/
db/migrations/          0001–0013, 0015 and 0018 SQL schema
db/seed/                database.mjs (apply migrations), users.mjs (manage users)
db/tests/               RLS and constraint tests
infra/                  supabase-cloud (Terraform), azuread (inactive scaffold)
.github/workflows/      backend, database and terraform checks
```

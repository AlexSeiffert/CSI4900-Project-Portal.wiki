# Requirements

The original feature matrix and priorities are in [Architecture](Architecture#feature-list). This page lists what the system must do and how well.

## Functional Requirements

| Area | Requirement |
| --- | --- |
| Accounts | Users sign in as a student, supervisor or admin, and each sees only their own pages |
| Projects | Supervisors create, edit, set the status of (available, unavailable, archived) and delete their projects, and tag them with topics |
| Browsing | Students browse and search projects and supervisors, and filter by topic, status and date |
| Saving | Students save and unsave projects |
| Profiles | Supervisors and students edit their profile and topic interests |
| Requests | Students send a group request about a project (the creator plus friends added by email, up to the admin-set limit). It moves through draft, sent, offered and matched or closed |
| Attachments | Each student attaches a PDF résumé and transcript (2 MB each) to a request |
| Admin | Admins see and edit all data, set the group size limit (1 to 10), archive or unarchive all projects, view insights and export tables |

## Non-Functional Requirements

| Area | Requirement |
| --- | --- |
| Security | Postgres row-level security decides what each user can read or change, and the API passes the caller's identity to it. Logins are Supabase JWTs with the role stamped on by a login hook |
| Privacy | Attachments are private. Access is by short-lived signed links (5 minutes to view) |
| Cost | Fits the Supabase free tier: 500 MB database, 1 GB storage |
| Maintainability | The schema lives in versioned SQL, and the API is layered Controller, Service, Repository |
| Quality | C# tests run in memory, database and row-level-security tests run against a throwaway database, and both run in CI on every pull request |
| Portability | Runs on macOS, Linux and Windows with pinned tool versions (mise) |
| Usability | Responsive web UI following the brand guide in `frontend/BRAND.md` |

# Project Overview

## Problem

Finding a CSI4900 honours project and supervisor currently means scattered emails. uoProjects puts projects, supervisors and requests in one place.

## Users

| Role | Can do |
| --- | --- |
| **Student** | Browse and filter projects and supervisors, save projects, start a group request (add friends by email, attach a résumé and transcript), accept or decline offers |
| **Supervisor** | Edit their profile and topics, create, edit, archive and delete projects (My Projects), review requests, offer a match or close a request |
| **Admin** | See and edit everything, set the maximum group size, archive or unarchive all projects, export data |

## How a request works

```
draft → sent → offered → matched
                  └────→ closed
```

1. A student picks a project and writes a message (2000 characters at most), then adds friends by email, up to the admin-set group size (3 by default).
2. The app opens Outlook with the message to the supervisor. The student confirms they sent it, which moves the request to `sent`.
3. The supervisor offers a match, or closes the request.
4. Each member accepts or declines. The request becomes `matched` (shown as "Accepted" in the app) once every member has answered and at least one accepted. A student can accept only one project: their other pending offers become ineligible, and the project is marked taken. Deleting a project undoes this and frees the students.
5. Until any student has accepted, the student who made a sent or offered request can withdraw it, which closes it and ends the supervisor's access to the files.

Projects are tagged from a fixed set of nine topics plus **Other**, for projects that fit none of them.

## Stack

| Part | Technology |
| --- | --- |
| Frontend | Blazor WebAssembly (.NET 10), MudBlazor, Tailwind CSS |
| Backend | ASP.NET Core Web API (.NET 10), EF Core |
| Database, auth and file storage | Supabase (PostgreSQL with row-level security) |
| Infrastructure | Terraform |
| CI | GitHub Actions: backend tests, database tests, Terraform validation |

## Status

Working: sign-in, role-based pages, project browsing, group requests with résumé and transcript uploads on student profiles, and the admin dashboard with insights, exports and settings.

Not done: Microsoft (uOttawa) sign-in, hosting, and the security items in [Future Roadmap](7-%E2%80%93-Future-Roadmap).

## Repository map

| Folder | Contents |
| --- | --- |
| `backend/` | API and its tests |
| `frontend/` | Blazor app and its tests |
| `db/` | SQL migrations (the schema's source of truth), seed scripts, database tests |
| `infra/` | Terraform for the Supabase project and a placeholder for Azure AD |

Each of `backend/`, `frontend/` and `db/tests/` has its own README with detail.

# Future Roadmap

Ordered by what to do first.

## 1. Must do before a public launch

| Item | Why and how |
| --- | --- |
| **Close the signup role hole** | Anyone can sign up as admin today (see [Deployment](6-%E2%80%93-Deployment#before-going-public)). Read roles from `raw_app_meta_data`, update `db/seed/users.mjs`, and add a database test that a signup requesting `admin` fails |
| **Host the app** | API and static frontend, then update the Supabase site URL and CORS origins |
| **Shared Terraform state** | Move state off one laptop to a remote backend so any maintainer can run Terraform safely |
| **A staging environment** | There is only the live project now, so seed scripts and migrations hit real data |

## 2. Sign-in

- **Microsoft sign-in with uOttawa accounts (Azure AD / Entra ID).** The scaffolding is in `infra/azuread` and the Supabase module. It needs uOttawa IT to grant tenant access. Roles could then come from the directory instead of being chosen at signup.
- **Multi-factor authentication.** Supabase supports TOTP. Microsoft Authenticator works as a TOTP app today, or through Entra if SSO is in place.
- Email verification and password reset flows on the sign-in page.

## 3. Hardening

- Rate limiting on the API and on signup, plus CAPTCHA on public signup.
- Security headers and a Content Security Policy on the frontend host.
- Audit log of admin actions (archive all, settings changes, role changes).
- Virus scanning and content-type checks on uploaded PDFs.
- Dependency and secret scanning in CI (Dependabot, secret scanning), and secret rotation for the keys currently in the keys document.
- Structured logging and error monitoring (for example Application Insights or Sentry).
- A security review and penetration test before launch.

## 4. Matching and discovery

- Recommendations from student interests to project topics (the data model already stores both sets of topics).
- Ranking by topic overlap first, then text similarity on descriptions, such as embeddings with pgvector.
- Supervisor-side suggestions: students whose interests fit a project.
- Capacity limits per supervisor, so full supervisors stop receiving requests.
- Saved searches and "new project" alerts.

## 5. Notifications

- Email from the app. Today the student sends the email themselves through Outlook, and the API only records that they did.
- Notify students on offers and supervisors on new requests.

## 6. Mobile, accessibility and language

- Mobile layouts for the tables, request wizard and admin dashboard. Navigation already adapts below 700px, but these views have not had a mobile pass.
- An accessibility audit against WCAG 2.2 AA, covering keyboard use, contrast and screen readers.
- French language support.

## 7. Admin and reporting

- Academic term rollover that archives last term's projects and requests.
- Richer exports and insights across terms.
- Bulk import of supervisors and projects from a spreadsheet.

## 8. Engineering

- Automatic deploy pipeline (build, test, then deploy on merge to `main`).
- End-to-end browser tests (for example Playwright) for the main student and supervisor flows.
- Performance checks on large project lists.

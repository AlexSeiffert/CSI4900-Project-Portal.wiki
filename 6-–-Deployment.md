# Deployment

Reference only. The app is not hosted yet. The database, auth and file storage already live in the Supabase project, so only the API and frontend need hosting.

## Steps

1. **Fix the signup role hole first** (see below).
2. **Host the API.** Publish it with `dotnet publish backend/API -c Release` to any .NET host, such as Azure App Service, Fly.io or Render. Set the same variables as the `.env` in [Development](5-%E2%80%93-Development), plus `Cors__AllowedOrigins__0=https://<frontend-origin>`.
3. **Host the frontend.** Publish it with `dotnet publish frontend/uoProjects -c Release` and serve the `wwwroot` output from any static host. Set `Api:BaseUrl`, `Supabase:AuthUrl` (ending in `/auth/v1`) and `Supabase:PublishableKey` in its configuration. Every route must fall back to `index.html`.
4. **Set the Supabase site URL** to the frontend URL. It is `http://localhost:3000` in `infra/modules/supabase-cloud/auth.tf`. You can also change it in the dashboard under Authentication, URL Configuration.

## Before going public

Anyone with the publishable key can sign up as `admin`. `handle_new_user()` (migration `0002`) copies the role from the signup request. The fix is to read privileged roles from `raw_app_meta_data`, which only the secret key can set, and update `db/seed/users.mjs` to match.

## Terraform warning

The Terraform state is local and gitignored. Do not run `terraform apply` in `infra/modules/supabase-cloud` from a fresh checkout, because it would try to create a second Supabase project. Use the Supabase dashboard for settings, or move the state to a shared backend first. Nothing deploys automatically, and CI only validates.

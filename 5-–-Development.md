# Development

This is the only page you need to start. The app runs against a Supabase project that already exists, so there is no database or Terraform to set up.

## 1. Install

You need Git and [mise](https://mise.jdx.dev). mise installs the pinned .NET 10, Node and other tools.

```sh
git clone https://github.com/AlexSeiffert/CSI4900-Project-Portal.git && cd CSI4900-Project-Portal
brew install mise                  # Linux/WSL: curl https://mise.run | sh
echo 'eval "$(mise activate zsh)"' >> ~/.zshrc && source ~/.zshrc
mise install
```

## 2. Add credentials

Create `.env` in the repo root (gitignored) with the values from the **keys document**:

```
ConnectionStrings__DefaultConnection=...   # port 5432, not 6543
Auth__Authority=https://<project-ref>.supabase.co/auth/v1
SUPABASE_PUBLISHABLE_KEY=...
TF_VAR_supabase_access_token=...
TF_VAR_db_password=...
```

## 3. Run

Open the repo in VS Code, pick **uoProjects (Full Stack)** in Run and Debug, and press **F5**. The frontend is at <http://localhost:5270> and the API's Swagger is at <https://localhost:7049/swagger>.

Without VS Code:

```sh
dotnet run --project backend/API --launch-profile https-supabase
mise exec -- dotnet watch --project frontend/uoProjects --launch-profile http-watch
```

Log in with the test accounts in the keys document (student, supervisor, admin).

## 4. Test

```sh
dotnet test uoProjects.slnx
```

This needs no `.env` or network. CI runs it on every pull request, along with the database tests.

## If you are lost

| Problem | Fix |
| --- | --- |
| `dotnet: command not found` | mise is not activated. Redo the `~/.zshrc` line |
| `$Auth__Authority` is empty | `cd` out of the repo and back in so mise loads `.env` |
| Every API call returns 401 | Log in, or click **Authorize** in Swagger |
| Styles missing | Run `npm run css:watch --prefix frontend/uoProjects` |
| Anything else | [backend README](https://github.com/AlexSeiffert/CSI4900-Project-Portal/blob/main/backend/README.md) (endpoints, Swagger walkthrough), [frontend README](https://github.com/AlexSeiffert/CSI4900-Project-Portal/blob/main/frontend/README.md) (pages), [db/seed README](https://github.com/AlexSeiffert/CSI4900-Project-Portal/blob/main/db/seed/README.md) (create users, apply migrations) |

## Using AI coding agents

The repo is set up for them. `AGENTS.md` in the root holds the rules for any agent (Claude Code, Codex and others), and `CLAUDE.md` points to it. Agents read it automatically. The rules are:

- Update the matching README after a significant change, written as the current state with no changelog wording.
- Do not commit or push unless asked.
- Write code comments only when the code cannot explain itself.
- Take colours and typography from `frontend/BRAND.md` using the colour tokens, never raw hex values, and ask before changing the brand.

Add new team-wide rules to `AGENTS.md` only. Do not put them in `CLAUDE.md`.

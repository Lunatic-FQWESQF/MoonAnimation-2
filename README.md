# Forge — public repositories

GitHub-inspired public repository browser. Anyone can read a repository without an account. Repository/file data lives in a shared database, not in a visitor's browser.

## Important: Vercel deployment

The live domain that was supplied, `moonanimator.vercel.app`, currently serves the HTML frontend, but `/api/repos` returns Vercel `404 NOT_FOUND`. That means the Vercel project does not yet contain the API functions. The local `server.py` is for local development only; Vercel does not run it as a persistent server.

This project now includes Vercel serverless endpoints in `api/` and public, server-rendered repository pages in `r/`.

### Required persistent database

1. In the Vercel project, add/connect an Upstash Redis database from **Storage** / the Marketplace.
2. Make sure the Vercel project has these environment variables in Production (the API accepts either pair):
   - `KV_REST_API_URL` and `KV_REST_API_TOKEN`, or
   - `UPSTASH_REDIS_REST_URL` and `UPSTASH_REDIS_REST_TOKEN`.
3. Deploy this project's `index.html`, `api/`, `r/`, and `package.json` to that Vercel project, then redeploy.
4. Verify `https://YOUR-DOMAIN/api/repos` returns JSON, not a Vercel 404. Create a repository, upload the ZIP, and use **Copy link**. Other visitors can read `/r/<id>` and individual file URLs without signing in.

The current Vercel deployment cannot be changed just by knowing its domain. The source files must be added to the Vercel project's connected Git repository (or deployed as a new Vercel project), and the shared database must be connected. No Vercel credentials or project source were provided here.

## Local development

```bash
python3 server.py
```

Open `http://localhost:8000`. Local development uses `repositories.sqlite3`; Vercel uses Upstash Redis.

## Features

- Search and browse public repositories without sign-in.
- Create repositories and manage files with a one-time owner key.
- Drag a `.zip` archive into the repository file panel. The browser extracts text/source files and preserves nested paths in a clickable folder tree.
- Public share pages contain a readable file list and README. Each file has a readable HTML page and JSON API endpoint for humans and agents.
- ZIP import accepts up to 25 MB compressed, 3 MB extracted text total (Vercel function request limit), 2 MB per text file, and 1,000 files; binary assets are skipped.
- There are no private repositories or user accounts; every repository is public.

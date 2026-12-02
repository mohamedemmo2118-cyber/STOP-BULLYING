# STOP BULLYING

An Arabic, Egyptian-friendly anti-bullying quiz game for teenagers. The implementation uses the project-managed React/Vite frontend, Express/tRPC backend, Drizzle ORM, and MySQL-compatible database. It intentionally does not use Next.js, Supabase, or PostgreSQL because the selected Manus-managed services supply this stack instead.

## Features

The public site provides an RTL 10-question game, anonymous nickname/avatar identity, server-validated scoring, help resources, a leaderboard, and a privacy page. Admins sign in using Manus OAuth and are authorized by database-backed `admin`/`editor` profiles. No password is stored by this application.

## Requirements and local development

The initialized project uses Node.js and pnpm 10.18.0. In a Manus-managed project, the platform provisions `DATABASE_URL`, OAuth runtime configuration, the server runtime, and Preview. Run the project commands from the repository root:

```bash
pnpm install
pnpm db:migrate
pnpm dev
```

The database schema and seed data are tracked as versioned SQL under `drizzle/`. The seed inserts the supplied Arabic question bank, default game settings, and a clearly marked Egypt helpline placeholder. Apply the migration history once to an empty project database. Do not run the seed SQL repeatedly outside the migration runner: it is intended to be applied once and must not overwrite later admin edits.

Useful commands:

```bash
pnpm check       # TypeScript diagnostics
pnpm test        # Existing automated tests
pnpm build       # Production Vite assets and Express bundle
pnpm start       # Start the production server (PORT defaults to 3000)
pnpm db:migrate  # Apply checked-in migrations
```

The app also expects the standard Manus-managed environment for OAuth and the database. Do not expose `DATABASE_URL`, `MANUS_JWT_SECRET`, or other private values in `VITE_*` variables or frontend code. No third-party analytics, ad trackers, or chat services are configured.

## Admin access and roles

The project owner signs in to `/admin` using the platform-supported Manus OAuth flow. The owner is bootstrapped as the first administrator when the trusted owner identity is present in the server runtime. Other users first need to sign in to the project at least once; an administrator can then assign them the `editor` or `admin` role from the role-management section. Editors can manage questions only. Admins can manage all operational tools. The project does not send email invitations or create local email/password accounts; user access depends on an eligible Manus OAuth account. Keep at least one administrator active.

Admin routes and mutations enforce the user's role on the server. A hidden page or frontend role check alone is not an access control.

## Adding or editing questions

Use `/admin` → Questions to add and edit questions, set one correct choice, manage active status, and view the question bank. Imports accept CSV/JSON through the admin interface and should include the prompt/text, exactly three distinct options, a zero-based `correctIndex` (0–2), explanation, hint, category, difficulty and active status. The initial seed contains the ten scenarios from the project brief. Public game-question responses omit correctness data; it is revealed only to the server response for the submitted question.

For schema changes, update `drizzle/schema.ts` and add a migration. Apply checked-in migrations with `pnpm db:migrate`. Development and published runtime share the same managed database, so avoid exploratory DDL and test mutations against real player data.

## Deployment

Use the web project controls to checkpoint the code and publish the container using the configured Dockerfile, managed server and database. The health endpoint is `/api/health`; the dev process uses the declared platform-managed runtime command. The first publication may be private; switch visibility to public from the publication result card when public access is intended. Published state is separate from Preview and from a code checkpoint.

## Privacy and safety

Players are represented by a nickname/avatar and anonymous game session; the game does not ask for real name, email, phone, school, or precise location. Do not add chat, free-text content, advertisements, or third-party tracking without revisiting the privacy design. The helpline seed is a placeholder—not verified emergency advice. Before launch, an administrator should replace it with locally verified, current resources. The support copy encourages talking with a trusted adult and does not replace professional or emergency support.

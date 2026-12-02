# STOP BULLYING — Implementation Plan

## Product and implementation approach

Build a public, Arabic-language (Egyptian-friendly), right-to-left anti-bullying quiz for high-school students, backed by the project's managed server and MySQL-compatible database. Retain the initialized React/Vite frontend, Express/tRPC backend, and Drizzle ORM. Keep all score-critical decisions server-side: public game-question responses omit correctness indices; submissions validate against the database, reject duplicate/finished-session answers, and update score, lives, badges, and completion state transactionally where supported. Expose only safe DTOs through public procedures. Admin reads and mutations require a valid Manus OAuth session and database-backed `admin`/`editor` roles; the owner is bootstrapped as the first admin. Players do not create accounts and are represented by a filtered nickname/avatar and opaque game/session identifiers.

Create Drizzle models and deterministic migrations for questions, players, sessions, answers, blocked words, helplines, settings, admin profiles, and audit records. Seed the ten supplied Arabic questions with their exact wording, options, category, correctness and explanation; generate concise, non-revealing hints. Include defaults for three lives, 10 XP per correct answer, ten questions per game, enabled power-ups/combo, muted sounds, and an Egypt helpline placeholder. Never seed private contacts or collect personal player details.

The frontend uses wouter routes and shared Arabic RTL layout/components. Keep the game usable on mobile and desktop, with keyboard semantics, large tap targets, reduced-motion handling, muted-by-default audio, and responsive accessible contrast. Browser state may hold the active session identifier and transient selections, but the server remains authoritative. Generate a result-card PNG using browser rendering and use Web Share where available with a clipboard/download fallback. Leaderboard periods are computed in server time using persisted completed sessions.

Admin pages use the existing OAuth session contract, not a simulated login. Admins can manage users/roles, settings, blocked words, questions, helplines, moderation, and logs; editors can manage questions only. Require server-side authorization for every privileged procedure. Avoid destructive bulk changes without an explicit confirmation in the UI. CSV/JSON import validates rows and reports errors; exports omit sensitive fields. Add rate limiting/anti-abuse controls where feasible within the starter architecture and explain any platform-level CAPTCHA dependency that cannot be provisioned without separate credentials.

## Managed-stack constraints

The selected Manus web template supplies React/Express/tRPC/Drizzle and managed MySQL, not Next.js/Supabase/PostgreSQL. It supplies Manus OAuth, not Supabase email/password or email invitations. Admin sign-in therefore uses Manus OAuth; the owner is the initial admin and other roles are assigned from the role manager to eligible OAuth users. The public site must be switched to public visibility through the publish result card if the first publication is private. The managed database is shared by development and published runtime, so schema changes are migration-based and seed logic must preserve subsequent edits.

## Design

- **Design Movement:** Neon arcade HUD—dark, vivid, game-like, while ensuring the subject remains supportive rather than threatening.
- **Core Principles:** Clear choices, encouraging feedback, readable Arabic, and respectful safety guidance.
- **Color Philosophy:** Use the requested near-black indigo and purple atmosphere for focus, cyan/pink for energetic game accents, green for safe/correct actions, and soft red for mistakes without shaming players.
- **Layout Paradigm:** A compact arcade HUD above a focused stage; on larger screens, a persistent progress/map rail frames the active question, while mobile collapses to a single vertical play surface.
- **Signature Elements:** Glowing level nodes, a cyan-to-pink progress beam, and small mission/badge chips.
- **Interaction Philosophy:** Immediate feedback, explicit answer lock, visible next step, forgiving restart, and no punitive language.
- **Animation:** Brief answer glow and restrained shake on wrong answers; pulse only on the current node; honor `prefers-reduced-motion` and avoid flashing.
- **Typography System:** Cairo with sans-serif fallback for Arabic UI; distinct bold display heading and high-legibility body/option text, with RTL alignment throughout.
- **Brand Essence:** A confidence-building anti-bullying mission for teens; courageous, warm, energetic.
- **Brand Voice:** Friendly Egyptian Arabic, direct and nonjudgmental. Examples: “جاهز تغيّر الموقف؟” and “مش لازم تواجه لوحدك.”
- **Wordmark & Logo:** A compact controller/shield insignia paired with a custom-weight STOP BULLYING wordmark.
- **Signature Brand Color:** Electric cyan `#00f0ff`.

## Project structure

- `client/src/App.tsx`, `client/src/pages/`, and `client/src/components/`: route map, player game flow, help/privacy/leaderboard screens, and admin dashboard screens.
- `client/src/lib/`: typed tRPC helpers, shared game/view models, Arabic nickname/formatting helpers, and result-card rendering.
- `client/src/index.css` and `client/index.html`: responsive RTL neon theme, reduced-motion rules, Cairo font, metadata, Arabic document direction.
- `server/routers.ts`: public game, leaderboard, help, and privacy data procedures plus role-protected admin procedures.
- `server/db.ts`: Drizzle query helpers, session/answer transactions, atomic scoring, leaderboard aggregation, role checks, and audit persistence.
- `drizzle/schema.ts`, `drizzle/*.sql`, `drizzle/meta/`: MySQL models and versioned migrations; seed script/data for initial content.
- `shared/`: reusable validators, typed constants, option/category definitions, and safe public response schemas.
- `public/manus-routes.json`: source-derived manifest for `/`, `/leaderboard`, `/help`, `/privacy`, `/admin`, and any implemented nested admin routes.
- `README.md`: English setup, environment, migration/seed, admin onboarding, and deployment instructions.

## Delivery workflow

After this approved plan, create/maintain `TODO.md` with source acceptance clauses. Inspect and use the starter's configured diagnostics, build/runtime, database migration, and authentication interfaces. Implement the schema, seeds, server endpoints, then player and admin UI. Start the platform-managed dev process with the declared runtime command after meaningful UI content and route manifest exist. Run type diagnostics and project checks/build; inspect the key scoring/authorization paths and verify HTTP readiness/routes without altering production-shared player data beyond intentional seed/test-safe operations. Address confirmed issues, commit/push a checkpoint to `origin/main`, then publish and report only a confirmed public URL. Supply source via the connected project repository/checkpoint and an English README; do not claim any unsupported features are complete.

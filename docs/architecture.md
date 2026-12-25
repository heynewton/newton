# Architecture

How Newton is built today, and what each build phase adds. The product view (users, data
model, agent tools, risks) is in the [Newton — Product & Architecture Spec](https://docs.google.com/document/d/19byJe41PNjezQD93sBnIgbE90bdVzTzWd5ptSrVg5yU/edit) in the team Google
Drive; this page is the engineering view and stays in step with the code.

**Status (last updated 2026-10-22):** Phase 1: scaffold, plus boats, people, memberships,
magic-link sign-in, adding your first boat, a per-boat document store, owner-written procedures,
renewals, maintenance and expenses with a boat page that shows them, manuals and procedures
indexed for Q&A, forwarded documents filed into those records by Claude with code checking every
value, and Google Drive folder import that retains metadata and derived manual passages instead
of source files; a hosted dev database migrated and seeded from `main`. What exists today is in
[Today: the scaffold](#today-the-scaffold); every other section describes a target, not running
code. Update this line when a phase's components land.

Anything marked **(open)** has not been decided yet. Each open choice gets a short decision record
in `docs/decisions/` when an issue needs it.

- [The target shape in one picture](#the-target-shape-in-one-picture)
- [Rules every part follows](#rules-every-part-follows)
- [AI models: who does what](#ai-models-who-does-what)
- [Today: the scaffold](#today-the-scaffold)
- [Phase 1 target: home side for our own boat](#phase-1-target-home-side-for-our-own-boat)
- [Phase 2 target: on-water voice](#phase-2-target-on-water-voice)
- [Phase 3 target: friends' boats](#phase-3-target-friends-boats)
- [Phase 4 target: paid product](#phase-4-target-paid-product)
- [Open decisions](#open-decisions)

## The target shape in one picture

This is where the phases lead, not what runs today. One cloud service holds every boat's record. The web app (Phase 1) and the mobile app (Phase 2)
read and write it; on the boat, the mobile app works from a cached copy and syncs when it has
signal. Every number comes from `packages/calc`, which runs both in the cloud and on the phone.

```mermaid
flowchart LR
  subgraph In["Ways data gets in"]
    Email["Forwarded email<br/>(per-boat address)"]
    Upload["Upload / photo"]
    WhatsApp["Owners' WhatsApp chat<br/>(export, then group)"]
    Drive["Selected Google Drive folder<br/>(one-time import)"]
  end

  subgraph Cloud["Cloud"]
    Web["Web app + API<br/>Next.js (apps/web)"]
    Agent["Agent<br/>Claude API + tools"]
    Calc1["packages/calc"]
    subgraph Supa["Supabase"]
      DB[("Postgres + RLS<br/>+ pgvector")]
      Files[("Storage")]
    end
    Jobs["Scheduled jobs<br/>(reminders)"]
  end

  subgraph Boat["On the boat (Phase 2)"]
    Phone["Mobile app (Expo)<br/>voice, offline cache"]
    Calc2["packages/calc"]
    SK["Signal K on a Pi<br/>(optional)"]
    Instr["Instruments<br/>NMEA 2000"]
  end

  NOAA["NOAA tide predictions"]

  Email --> Web
  Upload --> Web
  WhatsApp --> Web
  Drive --> Web
  Web --> Supa
  Web --> Agent
  Agent --> Calc1
  Agent --> DB
  Jobs --> DB
  Jobs --> Calc1
  NOAA --> DB
  Phone <-->|sync when online| Web
  Phone --> Calc2
  Instr -.-> SK -.->|boat Wi-Fi| Phone
```

## Rules every part follows

These are the [principles](../README.md#principles) turned into technical rules.

| Principle | Technical rule (applies as each part is built) |
| --- | --- |
| 1. The boat is the tenant | Every table has a `boat_id`. Access is enforced by Postgres row-level security (RLS) from a person's membership on that boat, not by app code. User requests run with the user's own token, so RLS applies. The service role (which bypasses RLS) is only used by server jobs and webhooks, which always filter by an explicit `boat_id`. |
| 2. Numbers from code | Tides, bearings, target angles, dates and cost splits live in `packages/calc` as pure, unit-tested functions. The agent gets numbers only as tool results; values extracted from documents are parsed and validated by `calc` before saving. Money is integer cents. |
| 3. Zero data entry | Email-in, upload and a one-time import from a selected Google Drive folder are the main input paths. Forms are only for correcting what extraction proposed. |
| 4. Offline first on the boat | `packages/calc` has no Node, browser or network dependencies, so the phone will be able to run it offline in Phase 2. Anything the on-water assistant needs is cached on the phone. |
| 5. Owners own their data | Every record and stored file can be exported per boat. A Drive-sourced document keeps its source link and derived data, not another copy of the source file. |
| 6. Safety framing | Every fact carries its source (document, page, station) and its timestamp, so answers can say where a number came from and how old it is. Records keep an audit trail: who added or changed them, and from which email or file. |

## AI models: who does what

Newton uses two hosted models today, each for narrow jobs, and keeps everything else in
code. Neither model is the source of a number, a date or a citation: Voyage only decides which
pages are worth reading, Claude only phrases what those pages say or copies values off a
document as printed, and code checks the result.

| Model | Provider | Its job | What it is sent | What it never does | Code | Key | In tests and CI |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `voyage-4`, 1024 dimensions | Voyage AI | Turns manual and procedure chunks (`input_type: "document"`) and questions (`"query"`) into vectors, so pgvector can find the closest sources | Text of documents of type `manual`, owner-written procedures, and the question. Training on our content is opted out. | See invoices, insurance, contracts or email bodies; answer anything | `packages/indexing` (`VoyageEmbedder` behind the `Embedder` interface) | `VOYAGE_API_KEY` | `FakeEmbedder` (deterministic bag of words), no key |
| `claude-opus-5-5`, low effort | Anthropic | Reads the few excerpts search found and returns `{covered, answer, sources}` as structured output | The fixed system prompt (cached) and up to four numbered excerpts with their document/page or procedure title, plus the question | Search, compute, write the citation, or answer from general knowledge | `packages/agent` (`ClaudeAnswerModel` behind the `AnswerModel` interface) | `ANTHROPIC_API_KEY` | A scripted stand-in model, no key |
| `claude-opus-5-5`, medium effort | Anthropic | Files a stored document: says what it is (invoice, insurance, manual, ...), how sure it is, and which renewals, expenses and maintenance it supports, with every date, amount and reading copied as printed, as structured output | The fixed system prompt (cached), the file itself (PDF, image or text), its name, the email's subject and the boat's maintenance item titles | Parse or compute a value, pick who paid, or decide what is saved | `packages/agent` (`ClaudeFilingModel` behind the `FilingModel` interface) | `ANTHROPIC_API_KEY` in the web app's environment; without it nothing is sent and documents stay unsorted | A scripted stand-in model, no key |

Claude has no embeddings API, which is why retrieval and answering come from two providers
([decision 0004](decisions/0004-embeddings.md)). Similarity search itself is not a model: it is
`search_document_chunks()` in Postgres, running as the person asking, so row-level security keeps
each boat's manuals and procedures to its own members.

### One question, end to end

```mermaid
sequenceDiagram
  participant User
  participant Agent as packages/agent
  participant Voyage as Voyage AI (voyage-4)
  participant DB as Postgres + pgvector (RLS)
  participant Claude as Claude (claude-opus-5-5)

  User->>Agent: "How do we pick up our mooring?"
  Agent->>Voyage: embed the question (query)
  Voyage-->>Agent: 1024 numbers
  Agent->>DB: search_document_chunks(boat, vector, 4)
  DB-->>Agent: 4 manual or procedure excerpts + source and freshness
  Agent->>Claude: system prompt + numbered excerpts + question
  Claude-->>Agent: {covered, answer, sources: [2]}
  Agent->>Agent: guards: cites an excerpt? every number in it?
  Agent-->>User: answer + "From Picking up our mooring (last edited 20 Oct 2026)."
```

Indexing is the same first step done ahead of time: when a document becomes a manual, its PDF
text is split into chunks that keep their page, each chunk is embedded by Voyage as a
`document`, and the vectors are stored in `document_chunks`. An owner-written procedure is
embedded when it is saved; its `procedure_chunks` are replaced in the same transaction as the
procedure text, so search cannot cite stale text. Both chunk tables retain the model that made
each vector.

### What code checks after Claude answers

- **Sources come from the excerpts, not the model.** Claude returns excerpt numbers; code turns
  them into document, page and received date, or the procedure title and last-edited date. An
  answer that cites no excerpt it was given is withheld.
- **Every number must be in a cited excerpt.** If the answer has a figure that isn't written in
  the excerpts it cites (converted, added up or invented), it is withheld (principle 2).
- **Saying no is a normal answer.** Nothing found, Claude saying the excerpts don't cover it, a
  safety refusal (retried once on Anthropic's server-side fallback model), all give "The boat's
  manuals and procedures on Newton don't cover that, so I won't guess." A cut-off or malformed
  reply is an error, not an answer.

### Changing a model

Both models sit behind an interface, so a change is a new class, not a rewrite.

- **Embeddings:** every chunk stores `embedding_model`, and search only compares a question with
  chunks from the same model, so a switch re-embeds boat by boat. Another 1024-dimension model
  (`mistral-embed`, `bge-m3`) is a re-embed; any other size needs a migration. What would trigger a
  switch (EU processing, missed pages, Voyage's terms, offline on the phone) is in
  [decision 0004](decisions/0004-embeddings.md).
- **Claude:** `DEFAULT_MODEL` in `packages/agent/src/claude.ts`; the live eval takes
  `NEWTON_QA_MODEL` to try another one. A model change lands only with a passing
  `npm run eval:manual-qa` run.

### Coming next

| Use | Model | When |
| --- | --- | --- |
| Questions about records ("when is the insurance due?") | Claude with tools (record lookup, `calc`), the answer built only from tool results | After #14 |
| Voice on the boat: wake word, speech to text, text to speech | On-device engines, so they work offline **(open)** | Phase 2 |
| Search offline on the phone | A small open embedding model on the device, with the boat's chunks re-embedded for it ([decision 0004](decisions/0004-embeddings.md)) | Phase 2, if needed |
| Cost per boat | Log Claude and Voyage tokens per boat | Phase 3 |

On the water, common questions (tide, course to mark, target angle) never reach a model: an
on-device intent router calls `calc` directly. Only open questions go to Claude, and only when
there is signal.

## Today: the scaffold

What is in `main` now (after [#18](https://github.com/heynewton/newton/pull/18) and
[#20](https://github.com/heynewton/newton/pull/20)): a monorepo with a homepage and the first `calc`
functions. Since #5: a local Supabase stack with boats, people and memberships under row-level
security, and email magic-link sign-in in the web app. Since #8: a per-boat document store (a
`documents` table and a private Storage bucket, both under RLS). Since #32: a signed-in person adds
a boat and becomes its owner. Since #60: a hosted Supabase **dev** project (`newton-dev`), migrated
and seeded with the sample boat on every push to `main`. Since #15: a boat's page shows its
renewals and maintenance with due dates, the co-owner balance, its documents and owner-written
procedures. Since #13: manuals can be split into chunks with page numbers, embedded and searched
under RLS (`packages/indexing`, `document_chunks`); Google Drive imports index manuals in memory
(#111), while email-in documents are not indexed automatically yet. Since #21: owners and
co-owners manage procedures from boat settings, all members can read them, and procedures are
indexed with manual chunks for Q&A, with source and last-edited date. Since #10: each boat has its
own email address, and Resend's webhook
(`/api/email-in`) files mail from the boat's members as documents (the original message and its
attachments) and holds mail from anyone else. Since #12: a daily job (Vercel Cron → `/api/reminders`)
emails each owner and co-owner one digest of what is overdue or coming up on their boats. Since #63:
a release path to a **prod** project (`newton-prod`, never seeded) and its own Vercel project
(`heynewton-prod`). Since #163 production only moves when a maintainer publishes a GitHub
Release, with notes drafted from the history files; a merge only updates dev. Since #37: heynewton.app serves prod, and the
dev site is only at its `vercel.app` URL. Since #11: each document email-in stores is filed right
after the webhook answers (and by a daily sweep for anything left): Claude proposes what it is
and its records, `calc` reads every value, and what passes is saved; the rest waits for review.
Since #16: owners and co-owners download a boat's whole data as one zip from its page
([format](export.md)). Since #133, #142 and #155: every page shares one header, rendered by
the root layout (`app/site-header/`): the logo back to the homepage, a boat switcher on `/boats/*`, and
the account menu (or "Sign in" when signed out), which streams in behind `Suspense` so static pages
stay prerendered; and export and delete live on the boat's settings page
(`/boats/<id>/settings`), linked from that menu for owners and co-owners. Since #160: owners and
co-owners invite people by email from that settings page, as co-owner, crew or read-only.

```mermaid
flowchart LR
  subgraph Repo["npm workspaces (Node 24)"]
    Web["apps/web<br/>Next.js 16, App Router,<br/>Tailwind 4, TypeScript"]
    Calc["packages/calc<br/>TypeScript, Vitest<br/>money, cost split, due dates"]
    Indexing["packages/indexing<br/>PDF pages, chunks,<br/>embedder interface"]
    AgentPkg["packages/agent<br/>boat Q#amp;A, filing,<br/>guards, evals"]
  end
  subgraph Local["supabase/ (local, Docker)"]
    DB[("Postgres + RLS<br/>boats, people, memberships,<br/>documents, procedures,<br/>manual and procedure chunks")]
    Files[("Storage + RLS<br/>documents/#lt;boat_id#gt;/…")]
    Auth["Supabase Auth<br/>magic link, Google"]
  end
  Web -->|"src/lib/db only"| DB
  Web --> Auth
  CI["GitHub Actions<br/>lint, typecheck, test, build,<br/>RLS tests"]
  CI --> Web
  CI --> Calc
  CI --> Indexing
  CI --> DB
  Indexing -.->|"chunks, search"| DB
  Indexing -.->|"embeddings"| Voyage["Voyage AI<br/>voyage-4"]
  AgentPkg -->|"search"| Indexing
  AgentPkg -.->|"read excerpts, answer"| Claude["Anthropic<br/>claude-opus-5-5"]
  AgentPkg -->|"file documents (read, propose)"| Claude
  AgentPkg -->|"parse dates, amounts"| Calc
  Web -->|"after email-in, daily sweep"| AgentPkg
```

| Part | Where | State |
| --- | --- | --- |
| Web app | `apps/web` | Homepage, `/get-started` (sign-in with a note that Newton is in alpha; a first sign-in creates the account), draft `/privacy` and `/terms` (#33; marked as drafts, with the open choices shown as "To decide"), and a shared footer from the root layout (#31). Previews per PR (#19). |
| Sign-in and boats | `apps/web/src/app/sign-in`, `auth/callback`, `boats` | Email magic link (#5), and "Continue with Google" (#131) and "Continue with Apple" (#27), each where the project's auth server has that provider on (`/auth/v1/settings`, checked once a minute; off on the local stack without `supabase/.env`). All come back to `/auth/callback` with a code; a cancelled Google or Apple sign-in returns to `/sign-in` with a message. Supabase Auth gives one verified email one user, so all three land on the same person; an Apple "Hide My Email" relay address is a separate person until #27 links sign-in methods. Setup: `docs/tokens.md` (Google sign-in, Apple sign-in); Apple's client secret expires every 6 months and is remade with `scripts/apple-client-secret.mjs`. A proxy (`src/proxy.ts`) refreshes the session cookie and sends a signed-in person from `/` to `/boats`, which goes on to `/boats/new` (no boat), their one boat, or a picker (#32). `/boats/new` asks only for the name; `/boats/<id>` is the boat's home: renewals and maintenance with due dates, the co-owner balance and the documents, each record linking to its file through a short-lived signed URL (#15), then next steps. `src/lib/records` maps rows to `packages/calc` inputs. Without `SUPABASE_URL` and `SUPABASE_PUBLISHABLE_KEY`, `/sign-in` stays a placeholder; the dev site and previews get `newton-dev`'s from the Deploy workflow (#62). The email link returns to the origin it was requested from. On the dev site and previews (`FIXTURE_SIGN_IN=1`, set by the Deploy workflow), `/sign-in` also offers "Sign in as…" the sample boat's people: `/auth/fixture-sign-in` makes a magic link with the secret key and verifies it at once, so no email is sent; it refuses any address but theirs and is a 404 elsewhere (#97). |
| Data access | `apps/web/src/lib/db` | The web app's only way into the database and auth; a lint rule blocks `@supabase/*` imports elsewhere. Types generated from the schema (`npm run db:types`). Owners and co-owners save indexed procedures through the signed-in client's RLS policies; members read them on the boat page. |
| Calc | `packages/calc` | Money helpers (`toCents`, `formatCents`), reading amounts, numbers and dates as documents print them (`parseDocumentAmount`, `parseDocumentNumber`, `parseDocumentDate`, #11), the co-owner cost split (`splitCosts`, #6), due dates for renewals and maintenance (`nextDue`, `findDue`, #7), and for Phase 2 the tide height between cached high and low waters (`tideHeightAt`, #78), the bearing, distance and time to a mark (`bearingAndDistance`, `timeToMark`, #79) and the course to steer for tidal stream and leeway (`courseToSteer`, #80), with tests. Imported as source (`main: src/index.ts`), no build step. |
| Brand | `assets/brand` | Logo, favicon, monochrome marks. |
| CI | `.github/workflows/ci.yml` | `npm ci`, lint, typecheck, test, build on every PR and on `main`; a second job starts Postgres and runs the RLS tests. |
| History | `.github/workflows/history.yml`, `scripts/history.mjs` | After every merge that adds a `docs/history/` file, rebuilds `docs/history.md` and commits it to `main` as the `heynewton-history` GitHub App, the one bypass on the "Protect main" ruleset (#89). |
| Dev database | Supabase project `newton-dev`, `.github/workflows/dev-database.yml` | Holds only fixture data. On every push to `main`, the workflow runs `supabase db push` with the checked-in migrations, then loads `supabase/seed.sql` with `psql` (the seed is safe to re-run, and resets the sample boat's rows to `boat.json`), then uploads the sample boat's four PDFs into the private `documents` bucket with `supabase seed buckets --linked` (from `supabase/storage/documents`, overwriting, so also safe to re-run), so the records' document links open on dev. PRs that touch `supabase/` or the sample boat get a dry run against dev that changes nothing. The dev site and every PR preview sign in against it (#62); its Auth URL configuration allows the dev site (dev.heynewton.app and its `vercel.app` address) and preview URLs, not heynewton.app. Unlike the local stack, it doesn't expose new tables to the Data API roles, so every migration grants explicitly. |
| Production | Supabase project `newton-prod`, Vercel project `heynewton-prod`, `.github/workflows/production.yml` | Real boat data only, never seeded. A merge to `main` never releases (#163): the Production workflow runs when a maintainer publishes a GitHub Release with a calendar tag (`2026.10.21`, `.2` for a second that day), or from **Run workflow** with a published tag to retry or roll back. A first job without secrets (`scripts/release-check.mjs`) refuses a tag whose commit isn't on `main` or didn't pass on dev (Dev database and Deploy succeeded, checked through the REST API). The release job, in the environment `production` (prod keys; `main` and release tags only, which only maintainers can create), checks the prod settings and lists the migrations `newton-prod` hasn't applied in the run summary. Then it runs `supabase db push` on `newton-prod` (no seed) and deploys the web app to `heynewton-prod`, served at [heynewton.app](https://heynewton.app) (#37), with `newton-prod`'s URL and publishable key. It fails if `FIXTURE_SIGN_IN` is set and checks `/auth/fixture-sign-in` answers 404 on heynewton.app. Email-in has its own Resend team, webhook and keys (#109), and the reminders cron runs there with its own `CRON_SECRET`, from `heynewton-prod`'s env vars. Auth allows only `https://heynewton.app`, and reminder emails link there (`SITE_URL`). Release notes are drafted by `npm run release-notes` (`scripts/release-notes.mjs`) from the PRs' `docs/history/` files since the last release tag, grouped into What's new, Under the hood and Database changes, and saved as a draft release with the next tag; it never publishes (#164). Rollback is **Run workflow** with an older tag: code only, migrations stay applied. Setup: `docs/tokens.md` (Production). |
| Hosting | Vercel projects `heynewton-web` (dev) and `heynewton-prod` | `main` deploys to the dev site, https://dev.heynewton.app (#106; also https://heynewton-web.vercel.app), and every PR to a preview (except from forks and Dependabot), all in `heynewton-web`. The dev site and previews send `X-Robots-Tag: noindex` (`NOINDEX=1` from the deploy workflow, read by `next.config.ts`); the Production workflow fails if `NOINDEX` is set. Previews and the dev site get `newton-dev`'s URL and publishable key from repo variables, passed by `.github/workflows/deploy.yml` at build and run time (#62), so they hold fixture data only. [heynewton.app](https://heynewton.app) is attached to `heynewton-prod` (#37; DNS on Cloudflare with the proxy off, `www` redirects to the apex), which the Production workflow deploys when a maintainer publishes a release (#163). |
| Fixtures | `fixtures/sample-boat` | One invented boat (Test boat): boat, people, memberships with ownership shares, two owner-written procedures, renewals, maintenance items and expenses in `boat.json`, four fake documents as text and PDF (plus a French sail-loft invoice with European amounts and dates, used only by the filing eval), five inbound `.eml` files. PDFs and emails are generated by `build.mjs`. |
| Database and auth | `supabase/` | Local stack via the Supabase CLI (`npm run db:start`). Migration: `boats`, `people` (Newton's own `id`; the provider's user ID only in `auth_subject`, not readable through the API; `email` follows the sign-in email when it changes and is confirmed, #117), `memberships` with role (owner, co-owner, crew, read-only) and ownership share. Records migration (#9): `renewals` (kind, expiry date), `maintenance_items` (interval in months and/or engine hours, last done date and hours) and `expenses` (integer cents and currency, paid by a person on the boat), each with a `boat_id` and a `document_id` pointing at its source document (set to null if the document is deleted), shaped like `calc`'s inputs. Owner-written procedures are boat-scoped and editable only by owners and co-owners; members can read them. Policies go through `current_person_id()`; record tables use `can_read_boat()` and `can_write_boat()`. Boats are created only through `create_boat(name)`, which inserts the boat and the caller's `owner` membership in one transaction (#32). `seed.sql` is generated from the sample boat, including its four documents and procedures, with the records linked to them; the CLI uploads the matching files into the `documents` bucket from `supabase/storage/documents` (symlinks to the fixture PDFs) on start and reset (#76). pgTAP tests in `supabase/tests`, sharing the people and boats in `setup/tenancy.psql` (`npm run db:test`). The same migrations run on the hosted dev project (see Dev database). |
| Document store | `supabase/migrations/…_documents.sql`, `…_drive_document_metadata.sql` | Email/upload documents have a private Storage object. Google Drive imports keep only source metadata and a link, not the original file: the selected file is read in memory, filed, then discarded. Manuals retain derived text chunks and embeddings for search. Boat membership RLS applies to document rows and chunks. Import is one-time and repeatable, not a live sync ([decision 0007](decisions/0007-google-drive-import.md)). |
| Boat deletion | `apps/web/src/app/boats/[boatId]/delete` (linked from `…/settings`), `deleteBoat()` in `src/lib/db`, `supabase/migrations/…_boat_delete.sql` | The one way to delete a boat, for its owners only (#115): the page asks them to type the boat's name. Runs as the signed-in owner, so RLS applies throughout, and `deleteBoat()` checks the role first. Three steps: `begin_boat_deletion()` sets `boats.deleting_since` and lists every file in the boat's Storage folder; the server removes them with the Storage API (in batches of 1,000); `delete_boat()` refuses while any file is left, then deletes the boat row, which cascades to every boat-scoped table, and returns the row counts that the page shows. Files go before rows so a failure never leaves files no row points at; the mark makes a half-finished deletion harmless (`can_write_boat()` is false, so nothing new can be added, and the boat page shows "being deleted" instead of links to missing files), and running it again finishes it. `authenticated` has no `delete` on `boats`, so a plain delete that would leave the files behind isn't possible. People stay: they may be on other boats. |
| Invitations | `apps/web/src/app/boats/[boatId]/settings` (`people.tsx`, `invite-form.tsx`, `actions.ts`), `inviteToBoat()`, `listInvitations()` and `cancelInvitation()` in `src/lib/db`, `src/lib/invitations`, `supabase/migrations/…_invitations.sql` | Owners and co-owners invite someone by email as co-owner, crew or read-only from boat settings, which also lists who is on the boat and who is invited. Nobody is invited as owner. `invite_to_boat()` (security definer) checks the caller's role and that the boat isn't being deleted; the "memberships: owners add" policy is unchanged, so co-owners add people only through it. An address that already has a person goes straight onto the boat; any other waits in `invitations` (one per boat and lowercase address, at most 20 per boat) until a person with that email appears or a person's email changes to it, when a trigger on `people` turns it into a membership. Matching by email is safe because `people.email` is the sign-in email. Owners and co-owners see and cancel waiting invitations through RLS; nobody inserts directly. The server action then emails the person through Resend (the reminders sender), or, where Resend isn't set up, says so, so the inviter tells them instead. A new co-owner's ownership share is 0 until an owner sets it. |
| Document and procedure search | `packages/indexing`, `supabase/migrations/…_document_chunks.sql`, `…_boat_procedures.sql` | pgvector stores manual excerpts in `document_chunks` and procedure excerpts in `procedure_chunks`; both are boat-scoped and searchable together through `search_document_chunks()` under RLS. Documents keep page numbers and received dates; procedure results carry their title and last-edited date. `indexDocument()` extracts text per PDF page and chunks without crossing pages; Google Drive imports index supported manuals in memory (#111), while email-in documents are not indexed automatically yet. `indexProcedure()` indexes owner-written text; the web save action replaces procedure text and all chunks atomically. Embeddings use the `Embedder` interface (Voyage AI `voyage-4` in production, a deterministic fake in tests, so CI needs no key). Manuals only are supported by automatic document filing ([decision](decisions/0004-embeddings.md)); procedure indexing runs when the owner saves a procedure. |
| Email-in | `apps/web/src/app/api/email-in`, `src/lib/email-in`, `src/lib/db/email-in.ts`, `supabase/migrations/…_email_in.sql` | Every boat has an `email_alias` (`<name>-<6 random characters>`, set when the boat is created, not editable), so its address is `<alias>@<INBOUND_EMAIL_DOMAIN>` (`boats.heynewton.app` on prod, `boats.dev.heynewton.app` on the dev site and previews, `in.heynewton.test` for the sample boat locally), shown on the boat's page. Dev and prod each have their own Resend team, with its own domains, keys and webhook, so dev's key can't read prod's mail (#109); previews have no Resend key and answer 503. Resend posts `email.received`; the route checks the Svix signature, then `match_inbound_email()` finds the boat and whether the From address is a member's sign-in address or one of their verified `sender_addresses`. A member's mail is recorded in `inbound_emails` and its original message (`.eml`, from Resend's raw download) and attachments are stored as documents (`source` email, type `email` or `unsorted`) under `<boat_id>/email/<inbound email>/`. Anyone else's mail is held: only sender, subject and attachment count are kept, nothing is downloaded. Retries are safe (unique provider ID, fixed storage paths). Uses the server's secret key, like the reminders job. Owners and co-owners see held mail through RLS; there is no screen for it yet. |
| Reminders | `apps/web/src/app/api/reminders`, `src/lib/reminders`, `src/lib/db/reminders.ts`, `apps/web/vercel.json`, `supabase/migrations/…_reminders.sql` | Vercel Cron calls the route daily at 07:00 UTC with `CRON_SECRET` ([decision](decisions/0005-scheduled-jobs.md)). It reads every boat with the server's secret key, works out what is overdue or due within 30 days (or 25 engine hours) with the same `schedule()` the boat page uses, and sends each owner and co-owner one digest through Resend's API, with each item's due date, what it was worked out from and its source document. Each item is reminded once when it comes up and once more if it becomes overdue, recorded in `reminders_sent` (unique per person, item, due date and status). |
| Boat Q&A | `packages/agent` | `answerFromManuals()`: search, then Claude reads only those excerpts and returns `{covered, answer, sources}` as structured output. Code turns citations into either "From manual-excerpt.pdf, page 2 (received 11 Oct 2026)" or "From Picking up our mooring (last edited 20 Oct 2026)", withholds answers that cite nothing or contain a number missing from the cited excerpts, and says the boat's manuals and procedures don't cover it otherwise. `npm run eval:manual-qa -w @newton/agent` runs the eval live (needs `ANTHROPIC_API_KEY`); CI checks retrieval for the manual and the fixture procedure, and runs the guards offline. Nothing in the app calls it yet: it still needs an Ask screen. |
| Export | `apps/web/src/app/boats/[boatId]/export`, `src/lib/export`, `src/lib/db/export.ts` | `GET /boats/<id>/export` streams a zip: one JSON file per table (`boat`, `people` with ID and name only, `memberships`, `documents`, `boat_procedures`, `renewals`, `maintenance_items`, `expenses`, `inbound_emails`, `document_filings`), every stored file at its storage path, and `manifest.json` last with the date, boat, format version and each file's size and SHA-256 (#16, [format](export.md)). Owners and co-owners only (403 otherwise, and no button); not while the boat is being deleted (409). Reads as the signed-in person under RLS, never with the secret key. Built with `fflate`, one file in memory at a time, pulled as the browser downloads; at most 500 MB of files per export so it ends inside Vercel's 300-second limit. Leaves out embeddings, sender addresses, the reminders log and people's emails. |
| Filing | `packages/agent` (`fileDocument`, `checkProposal`, `ClaudeFilingModel`), `apps/web/src/lib/filing`, `src/lib/db/filing.ts`, `src/app/api/filing`, `supabase/migrations/…_document_filing.sql` | Runs as the server after email-in stores a message's files (Next.js `after()`, so Resend gets its 200 first) and daily at 06:00 UTC (Vercel Cron → `/api/filing`) for documents still unsorted or whose filing failed (up to 3 attempts, 20 per run) ([decision 0006](decisions/0006-filing-runs.md)). Claude reads the file once and proposes a type, a confidence and records with values as printed. Code then checks: each value must appear in the document's text (PDFs and text; for an image or a scan only a high-confidence answer is saved), dates and amounts are read by `calc` (`parseDocumentDate`, `parseDocumentAmount`, including `1.234,56 €` and `03.09.2026` with the document's separators and date order), a new maintenance item's interval is worked out from the next due date and hours (`wholeMonthsBetween`), an expense is paid by the member who forwarded it, matches against the boat's existing items move them forward, a renewal the boat already has is skipped and a likely duplicate expense is flagged. `save_document_filing()` then writes the filing and what passed in one transaction, once per document; a low-confidence answer saves nothing. `document_filings` keeps the type, confidence, Claude's proposal, the flags and the model; members read it, only the server writes. Unsorted documents take the type Claude gave. There is no review screen yet. `npm run eval:filing -w @newton/agent` runs the eval over the fixture documents live (needs `ANTHROPIC_API_KEY`); CI runs it with a stand-in. |

Commands: `npm run dev`, `npm run check`, `npm run build`, `npm run db:start`, `npm run db:test` (see the
[README](../README.md#development)).

## Phase 1 target: home side for our own boat

**Goal:** forward an email and Newton files it; renewals and maintenance come with reminders;
co-owners see who owes whom; questions about the manuals are answered with sources.

### Components

| Component | Choice | Issues |
| --- | --- | --- |
| Web app and API | Next.js in `apps/web`: pages for people, route handlers for webhooks and the API. One deployable. Two layouts, phone and wide, tested at three widths ([decision](decisions/0002-screen-sizes.md)). | #15, #31 |
| Hosting | Vercel, with a preview link on every PR and a dev site from `main` (#30), both on the dev database (#62). heynewton.app serves production, a separate Vercel project (#37). | #19, #35, #37, #62 |
| Dev and prod | Two hosted Supabase projects and two Vercel deployments. **Dev** (`newton-dev`, migrated and seeded from `main` since #60) backs the dev site and PR previews, holds only fixture data, and is loaded from `supabase/seed.sql`. **Prod** backs heynewton.app, holds our own boat's real data, and is never seeded. Both get the same checked-in migrations from `main`: dev on every merge, prod when a maintainer publishes a release of a commit that passed on dev (#63, #163), and dev and previews have no prod keys. Resend too: a dev team for dev, the original team for prod only, and no Resend key on previews (#109). Lands before the first real boat data arrives (email-in, #10) or anyone outside the team signs in. | #37, #60, #63, #109, #163 |
| Database and auth | Supabase Postgres with RLS. Migrations checked in under `supabase/`, local stack via the Supabase CLI. Supabase Auth: email magic link, Google (#131) and Apple (#27) ([decision](decisions/0001-auth.md)). Sign-in emails go through Resend's SMTP from `noreply@heynewton.app` on prod and `noreply@dev.heynewton.app` on dev, each from its own Resend team ([decision](decisions/0003-email-provider.md), #109). RLS policies go through a `current_person_id()` function, so the auth provider can change without rewriting them. | #5, #131, #27, #61 |
| Records | Tables: `boats`, `people` (Newton's own ID; the auth provider's ID only in `auth_subject`), `sender_addresses` (verified addresses a person forwards from, #10; confirming new ones in #27), `memberships` (role, ownership share), `invitations` (a boat, an email and a role, until that person signs in), `documents`, `renewals`, `maintenance_items`, `expenses`. Each record can link to its source document. | #5, #8, #9, #27 |
| File storage | Supabase Storage: a private `documents` bucket, one folder per boat (`<boat_id>/…`), protected by storage RLS policies with the same roles as the `documents` table. Files are never overwritten; a correction is a new file. | #8 |
| Email-in | Resend ([decision](decisions/0003-email-provider.md)) receives every address on `boats.heynewton.app` (dev: `boats.dev.heynewton.app`, in a separate Resend team, #109) and posts each message to a webhook in the web app (`/api/email-in`, since #10). Each boat's address is `<boat name>-<6 random characters>@boats.heynewton.app`. The webhook checks the signature, fetches the original message and attachments from Resend's API, stores them as documents of that boat and returns. Mail from senders who are not members is held, not filed: only who sent it and the subject are kept. Senders are matched against each person's verified sender addresses, not their login, since an Apple login can be a relay address. | #10, #27, #109 |
| Filing | Claude classifies each document and proposes records with values as printed. `calc` parses and validates dates and amounts before anything is saved. Low-confidence or invalid results are flagged for review. Done in #11; a screen to review flagged filings is next. | #11 |
| WhatsApp-in | What owners agree on in their WhatsApp chat becomes planned maintenance and budget lines, and Newton files the photos and PDFs they share ([decision 0007](decisions/0007-whatsapp.md)). It starts with a chat export emailed to the boat's address, then a group Newton creates through Meta's Groups API once it has an Official Business Account, with 1:1 chats as the fallback. One pipeline serves both routes: messages from linked members only, Claude proposes, `calc` parses every value, an owner or co-owner confirms a numbered recap by replying, and each saved record keeps the message IDs it came from. Raw text is deleted after 30 days. Needs planned maintenance and budget lines in the schema first. | #175 |
| Background work | Scheduled jobs: Vercel Cron calls a route in the web app ([decision](decisions/0005-scheduled-jobs.md)). Work that follows an email runs in `after()` once the webhook has answered, with a daily sweep for what's left; unsorted documents are the queue ([decision](decisions/0006-filing-runs.md)). A real queue (Supabase Queues) when volumes need it. | #11, #12, #13 |
| Calculations | `packages/calc`: cost split, due dates. | #6, #7 |
| Reminders | A daily scheduled job finds what is due (via `calc`) and sends one digest per person. Each sent item is recorded so it is not sent twice. Sent through Resend from `heynewton.app` (dev: `dev.heynewton.app`, `REMINDERS_FROM`), like sign-in mail ([decision](decisions/0003-email-provider.md)). | #12 |
| Document search | Manuals split into chunks with page numbers, embedded into pgvector in the same database, under the same RLS. Voyage AI `voyage-4` at 1024 dimensions ([decision](decisions/0004-embeddings.md)). Indexing runs when a document becomes a manual, as a background job. | #13 |
| Q&A | `packages/agent`: search finds the closest manual excerpts, then Claude (`claude-opus-5-5`, structured output, low effort) answers from those excerpts only, or says they don't cover it. Code builds the citation (document, page, received date) from the excerpts, withholds any answer that cites none of them or has a number not in the excerpts it cites, and the eval in `packages/agent/evals` checks both. Record lookup ("when is the insurance due?") is a later tool. | #14 |
| Export | One zip per boat, streamed from the web app: every record as JSON plus every file and a manifest, read as the person under RLS, up to 500 MB of files ([format](export.md)). Owners and co-owners only. Larger boats would need a background export stored for download. | #16 |
| Evals | Fixture-based evals for filing and Q&A, checked in and run like tests. | #11, #14 |

### Planned layout

```text
apps/web/            Next.js: screens, API routes, inbound-email webhook
packages/calc/       pure functions for every number (cloud and phone)
packages/indexing/   PDF text per page, chunks, embeddings, search (#13)
packages/agent/      Claude: manual Q&A (#14), filing (#11); prompts and evals
supabase/            migrations, RLS policies, seed from fixtures, RLS tests
fixtures/            fake sample boat, documents, .eml files
docs/decisions/      one short record per decision
```

### Email-in to a filed record

```mermaid
sequenceDiagram
  participant Owner
  participant Provider as Inbound email provider
  participant Hook as Webhook (apps/web)
  participant DB as Postgres + Storage
  participant Job as Filing (after the response, or the daily sweep)
  participant Claude
  participant Calc as packages/calc

  Owner->>Provider: forward invoice to the boat's address
  Provider->>Hook: POST message + attachments
  Hook->>DB: check sender is a member of the boat
  Hook->>DB: store email + files as documents (unsorted)
  Hook-->>Provider: 200 OK
  Job->>Claude: classify, propose fields
  Claude-->>Job: type, dates, amounts, vendor, confidence
  Job->>Calc: parse and validate dates and amounts
  Job->>DB: save_document_filing(): records linked to the document, once; flags for review
```

### A question about the boat

```mermaid
sequenceDiagram
  participant User
  participant Web as apps/web
  participant Claude
  participant Tools as Tools (search, lookup, calc)
  participant DB as Postgres (RLS)

  User->>Web: "When is the insurance due?"
  Web->>Claude: question + tool definitions
  Claude->>Tools: record lookup (renewals)
  Tools->>DB: query as the user (RLS applies)
  DB-->>Tools: renewal + source document
  Tools-->>Claude: date, source, last updated
  Claude-->>Web: answer with the date, its source and its age
```

The model never computes or recalls a number; if no tool returned it, the answer doesn't
contain it.

## Phase 2 target: on-water voice

**Goal:** hands-free answers on the boat. First tide and course-to-mark from the phone's GPS
and cached data; then target angles from the instruments via Signal K.

**What it needs from Phase 1:** only sign-in, boats and memberships (#5), so the phone knows
which boat it is on and can sync. The on-device path (`calc` functions, cached tides, voice)
needs nothing else from Phase 1, so its `calc` and tide work can start before Phase 1 is done.
The cloud path for open questions reuses the Phase 1 agent and document search (#13, #14) once
they exist.

```mermaid
flowchart LR
  subgraph Phone["Mobile app (apps/mobile, Expo)"]
    Wake["Wake word<br/>'Hey Newton'"]
    STT["Speech to text<br/>(on device)"]
    Intent["Intent router<br/>(on device)"]
    CalcP["packages/calc"]
    Cache[("Local store<br/>tides, course, polars,<br/>records")]
    TTS["Text to speech"]
    GPS["Phone GPS"]
  end
  SK["Signal K server<br/>(Raspberry Pi)"]
  N2K["NMEA 2000 gateway<br/>wind, speed, heading"]
  Cloud["Cloud: sync + agent"]

  Wake --> STT --> Intent
  Intent -->|common question| CalcP
  GPS --> CalcP
  Cache --> CalcP
  N2K -.-> SK -.->|WebSocket, boat Wi-Fi| CalcP
  CalcP --> TTS
  Intent -->|open question, if online| Cloud
  Cloud --> TTS
  Cache <-->|when online| Cloud
```

| Area | What is added |
| --- | --- |
| Mobile app | `apps/mobile` with Expo / React Native, reusing `packages/calc` as is. |
| Voice | Wake word, speech-to-text and text-to-speech on the phone, so they work without signal and in wind noise. Engines **(open)**. |
| Fast path | An on-device intent router maps common questions (tide, course to mark, target angle) to a `calc` function and speaks the result, number first, with its source and age. No cloud round-trip. |
| Cloud path | Open questions go to the cloud agent when online; offline, Newton says it can't answer. |
| Offline cache | A local store on the phone **(open: SQLite or similar)** holding what the fast path needs: tide predictions for nearby stations, the active course, the sailing profile, key records. Synced down before leaving; logs synced up after. |
| Tides | NOAA predictions fetched by the cloud and cached per station, then copied to the phone. NOAA covers US stations only; other regions need another source **(open)**. |
| New calc | Tide height and current at a time, bearing and distance to a mark, time to mark, then target angles from polars. Each with unit tests against published values. |
| New records | Sailing profile (polars, sails, instrument setup), courses with marks, navigation log. |
| Signal K | Optional Raspberry Pi on the boat running Signal K with an NMEA 2000 gateway. The phone reads live wind, speed and heading over the boat's Wi-Fi. Nothing on the boat needs the internet. |
| Alerts | Later in the phase: low depth ahead and strong wind, spoken and pushed, working offline from cached data. |

## Phase 3 target: friends' boats

**Goal:** three to five boats onboard themselves, and we measure how long until a new boat is
useful. The architecture stays the same; this phase makes it safe and measurable for people
who aren't us.

| Area | What is added |
| --- | --- |
| Onboarding | Create a boat, get its email address, invite co-owners and crew by email with a role. Bulk upload of existing documents (a folder of PDFs or photos). Set up the on-water side too: install the mobile app, enter the sailing profile (polars), and optionally connect Signal K. |
| Upload | Photo and file upload in the web app, using the same extraction path as email-in. |
| Measuring | A small events table (boat created, first document filed, first reminder sent, first question answered, first voice answer on the water) to measure time to useful. No third-party analytics with boat data. |
| Isolation | RLS tests for every table become a CI gate; a cross-boat leak test using two fixture boats. |
| Cost per boat | Log model tokens and storage per boat, to know what a boat costs to run (a Phase 4 input). |
| Operations | Error tracking **(open)** and database backups. The dev/prod split already exists from Phase 1 (#37). |
| Abuse | Rate limits on the inbound webhook and on Q&A per boat. |

## Phase 4 target: paid product

**Goal:** a per-boat subscription. Mostly operations and product work on the same architecture.

| Area | What is added |
| --- | --- |
| Billing | Stripe, per boat. Until then, only a `plan` field on `boats`. |
| Hosting | Move off plans limited to non-commercial use (the Vercel Hobby plan, if it was chosen in #19). Production Supabase on a paid tier with point-in-time recovery. |
| Ownership transfer | Move a boat record to a buyer: memberships change, history and audit trail stay. |
| Data rights | Account deletion and export as self-serve flows; data retention rules; privacy policy and terms (Newton supports, and does not replace, navigation and seamanship). |
| Fleets | Many boats under one manager (charter fleets, schools), if that market is chosen. Builds on memberships rather than a new tenant type. |
| Scale | Per-boat cost limits on model use, and caching of repeat questions. |

## Open decisions

Each becomes a record in `docs/decisions/` when the issue that needs it starts. Decided so far:
[0001 Auth](decisions/0001-auth.md), [0002 Screen sizes](decisions/0002-screen-sizes.md),
[0003 Email provider](decisions/0003-email-provider.md), [0004 Embeddings](decisions/0004-embeddings.md),
[0005 Scheduled jobs](decisions/0005-scheduled-jobs.md), [0006 Filing runs](decisions/0006-filing-runs.md),
[0007 WhatsApp](decisions/0007-whatsapp.md).

| Decision | Needed by | Notes |
| --- | --- | --- |
| Tide source outside the US | Phase 2 | NOAA is US only. |
| On-device voice engines | Phase 2 | Wake word, speech-to-text, text-to-speech, all offline. |
| Phone offline store and sync | Phase 2 | Conflict rules for logs written offline. |
| Racing or cruising first on the water | Phase 2 | Open product question in the spec; decides target angles versus ETA and shelter first. |

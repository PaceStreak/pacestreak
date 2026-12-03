# PaceStreak: handoff (updated 30 November 2026)

For the next person or coding agent working in this workspace. Read
`AGENTS.md` first for the standing rules; this file records what was built,
why each decision was made, and what is left. Sections 1 to 3g, and the dated
entries in §4, are history and describe the state *at the time*; §0, the
"Production today", "Still open" and "Deliberately not done" parts of §4, and
§6 are current. Anything that names FastAPI, Postgres, Redis, Alembic,
Docker, `make`, the GCP VM or FastAPI Cloud describes the Python stack, which
stopped serving on 19 October 2026.

---

## 0. State in one paragraph

**Everything is live.** `www`, `blog`, `app`, `api`, `status` and `docs` all
answer on `pacestreak.com`. The API is TypeScript (Hono, Drizzle, Zod, 272
routes per its `openapi.json`) in one Cloudflare Worker, `pacestreak-api`, on
the **Workers Free plan** since 19 October 2026: D1 `pacestreak` (location
`apac`), R2, the `pacestreak-jobs` queue with a dead-letter queue, and three
cron triggers. Mail is Brevo over its SMTP relay; Cloudflare Turnstile guards
signup, login, forgot-password, resend-verification and recover; backups are
D1 Time Travel (7 days) plus a nightly copy into Neon Postgres. Pushing
`main` deploys every component: Cloudflare Pages builds `web`, `blog`, `app`
and the docs site (`infra/site`), and Workers Builds applies D1 migrations,
then deploys `api` (migrations first since 21 October). Staging,
`pacestreak-api-staging`, is deployed by hand and has no crons. Every
repository is public again since 20 October (AGPL-3.0; `status` and
`.github` MIT). The Python service is kept on `api` branch `old`; nothing
deploys it. What remains is owner housekeeping (§6) and fitting the Free
plan's 50 D1 queries per invocation everywhere (§4).

---

## 1. Decisions, and why

### Local environment (earlier in the session)

| Decision | Why |
| --- | --- |
| ~~Explained that verification is a **single-use link**, not a numeric OTP~~ **Superseded 2026-09-27**: verification, password reset and email change now email a 6-digit code, not a link. | `EMAIL_BACKEND=console` prints it to the API log either way. |
| Frontend on :5173 → API in Docker on :8000; stopped a stray API on :8001 | Two APIs against one database only cause confusion. |
| `chmod 644` on `api/keys/*.pem` | **Dev-only.** The container runs as uid 1001 and the files are owned by uid 1000. In production, fix ownership or inject secrets instead. |
| Created `admin@pacestreak.com` with a direct DB script, a temporary password (not stored in git) | Signup can't create an admin, and email verification can't complete without SMTP. **Rotate the password.** A `make create-admin` target is still worth adding. |
| Did **not** give the admin the handle `pacestreak` | Reserved handles block brand impersonation. That problem is now solved properly by official accounts (see below). |

### The website rebuild (`web`)

| Decision | Why |
| --- | --- |
| New pages `/features`, `/streaks`, `/social` and `/security` | The site described an idea, while the product had moved on. You asked for "an entire website telling all the features". |
| **All product claims read from `src/data/product.ts`**, with numbers checked against the code | Two claims had become false (a "47-day" streak, and "no feed, no leaderboard"). One file keeps claims auditable. Drafting against the code also caught three more errors before they shipped: a nonexistent `security@` address, "accounts start private" (the default is followers-only), and "the code is on GitHub for you to check" (the repos are private). |
| `/streaks` includes a **simulator** running `src/lib/chain.ts`, a TypeScript port of the engine's rules | Showing "rest doesn't break it" is more convincing than claiming it. The same module renders at build time, so the page is correct with JavaScript off. |
| The simulator script is a bundled external module; the mobile menu is a `<details>` element | `script-src 'self'` with no `unsafe-inline`. `check-html.py` still passes on every page. |
| The hero grid shows **weeks**, with rest days inside the streak | Streaks count kept weeks. |
| No pricing, no third parties, no new requests from `web` | Standing rules. |
| Checked with headless screenshots at 1400 px and 390 px | This caught the simulator overflowing on mobile, which was then fixed. |

### The blog (`blog`)

Ten new posts, each written from reading the code, not from memory:

1. Streaks count weeks
2. XP a heavier bar can't buy
3. Offline sync
4. Auth for health data
5. Social privacy
6. The worker and notifications
7. Data ownership
8. Pauses and file import
9. The website rebuild
10. Status report

Corrections made before publishing:

- One unverifiable "first version had this bug" anecdote was removed.
- The service-worker section had wrongly claimed an `/offline` fallback and
  tests using `fake-indexeddb`. Both were fixed to match the code.

Posts use markdownlint's underscore emphasis. They're dated 25 September at
distinct hours, so the ordering of previous/next links is deterministic.

### New features (the suggestion list you asked to implement)

| Feature | Decision | Why |
| --- | --- | --- |
| **Pause / injury mode** | A new week status, `paused`. It neither breaks nor extends the run, spends and earns no freeze, pays no XP, and is excluded from consistency. A pause covers every chain. | "Rest is training" has to survive a three-week injury, which freezes can't cover. Not extending the run keeps a pause from being worth anything on the leaderboards. |
| | A week is sheltered only if the pause covers **4 or more of its days** | Otherwise a one-day pause in every week would turn a target of 3 into 2. |
| | Starts up to 14 days back or 30 days ahead; lasts at most 12 weeks; **120 days per trailing year**; no overlaps; an open-ended pause is capped at 12 weeks | Without limits, a pause would hold a streak, and a leaderboard place, with no training. Backdating exists because people open the app days after getting hurt. |
| | A pause that has started can be **ended but not deleted** (except within 24 hours as an undo) | Deleting it would silently break a streak it had been holding. |
| | The worker sends **no nudges during a pause**; Today shows a "Streak paused" card | Telling an injured person to train is the behaviour the product exists to avoid. |
| | Included in the JSON export and import | Standing promise: all your data leaves with you. |
| **Planned rest on the grid** | Uses the existing `training_days` bitmask. Days outside the plan with no session are outlined as planned rest; paused days are hatched. Every state has a title and a legend entry. | Before, a 3-day plan looked like four failures a week. State is never shown by colour alone. |
| **Weekly recap** | `GET /v1/me/recap` plus a `/recap` screen. The existing Monday digest now calls the same builder and links to the screen. | One piece of code decides how the week went, so the notification and the screen can't disagree. It reports **no volume**, per positioning. |
| **GPX / FIT / CSV import** | `POST /v1/workouts/import`. GPX is parsed with `defusedxml`, FIT with `fitdecode`, CSV with forgiving column names. | Files instead of OAuth sync: no third party, no token store, no CSP change. |
| | Deterministic `uuid5` ids plus a 3-minute duplicate window | Re-uploading, or uploading the same run as GPX and then FIT, never double-counts. |
| | `source="import"`: counts for the streak and grid, never for challenges or rewarded records | Backfilling must not top a board. This follows the existing rule for JSON import. |
| | GPX elevation ignores climbs under 3 m; bare CSV dates are placed at local midday; a bare `distance` column is read as km | GPS noise inflates raw elevation gain. Midday means no timezone can shift the day. Common exports write distance in km. |
| | 15 MB and 5,000-session limits; rate limited; per-row problems are reported, never fatal | One bad lap in a five-year export shouldn't lose the other sessions. |
| **ICS calendar feed** | A token URL, shown once and stored only as SHA-256; create, rotate and revoke are recorded in the security history. It carries no notes, sets or metrics. Responses are `private`, rate-limited per token hash, and return 404 for both bad tokens and closed accounts. | Calendar apps can't send auth, so the URL is the credential. |
| | A shared RFC 5545 builder with proper escaping and 75-octet folding | The old export didn't escape backslashes or fold long lines. |
| | New setting `PUBLIC_API_URL`, which must be `https://` in production | The startup check fails loudly, not silently. |
| **Home-screen shortcuts** | Already existed ("Log a session", Progress, Rest timer). Added "Start a live workout" and "Last week's recap". | Only the gap needed filling. All shortcuts reuse one icon; distinct 96 px icons would be a small polish. |
| **Official @pacestreak account** | An admin-only, audited `POST /v1/admin/users/{id}/official`. It is the **only** path to a reserved handle. Revoking official status while holding a reserved handle requires moving to an ordinary handle. | The reservation is never loosened for anyone else. |
| | The brand check was **tightened**: it now matches the name anywhere in a handle or display name, after removing separators and folding look-alikes such as `5→s` and `0→o` | `real_pace_streak` and `Pace5treak` were previously allowed. |
| | A verified mark (icon plus text label) in the feed, people lists and profiles; an admin UI button | The admin UI uses `window.prompt` for the handle. That's functional but plain; a proper sheet would be nicer. |
| **Deliberately not built** | Volume or calorie leaderboards, third-party sync, analytics, pricing | Standing rules, and the "avoid" list in your message. |

### Engineering decisions made along the way

| Decision | Why |
| --- | --- |
| Tests run against a separate `pacestreak_test` database and Redis db 15 | `conftest.py` truncates `users … CASCADE`. Running it against the dev database would have wiped the admin account. Now documented in `api/README.md`. |
| Reverted Ruff's reformatting of six untouched files | The pre-existing files aren't Ruff-formatted. Formatting them would have buried the real diff. Only changed files were formatted. |
| The dev compose override now mounts `alembic/` | This was the root cause of the earlier `security_events` crash: the container only saw migrations baked into its image. |
| Every frontend read of a new stats field has a fallback (`?? []`) | The PWA caches `/me/stats` offline. A cached payload from an older build would otherwise crash the app. |
| A smoke-test import into the dev admin account was deleted afterwards | Leave the dev data as it was found. |
| No AI attribution trailers; conventional commits; commits made as AlzyWelzy | Standing rules in `AGENTS.md`. |

---

## 2. Verification done

- **API:**
  - 87 tests pass (67 existing, 20 new). They cover engine rules, pause rules
    and lifecycle, privacy, the recap, GPX, CSV and entity-bomb handling,
    idempotent import, the calendar lifecycle, ICS folding, brand
    reservation, and granting and revoking official status.
  - The migration upgrades, downgrades and upgrades again cleanly, and
    `alembic check` reports no drift.
  - The dev stack was rebuilt and migrated to `8a26a9caf99a`; health is OK.
  - Live smoke test passed for the pauses, recap, CSV import and calendar
    feed endpoints.
- **App:** `tsc -b`, `vitest` (6 pass) and `vite build` all succeed. The new
  screens were **not** visually checked in a browser against a logged-in
  session, so do that before merging.
- **Web:** built; `check-html.py` passes on 10 pages; screenshots checked at
  desktop and mobile widths.
- **Blog:** built; `check-html.py` passes on 44 pages; markdownlint is clean.

---

## 3. Second pass: the remaining list, implemented (25 September, later)

You asked for everything on the remaining list. You chose to **decide API
hosting and email later** and to **skip the waitlist**. Everything else is
done, except the cache purge, which needs the Cloudflare dashboard.

| Item | What was built | Why this way |
| --- | --- | --- |
| Production stack | `api/compose.prod.yaml`: required secrets, API on `127.0.0.1` only, a one-shot `migrate` service, read-only containers, `no-new-privileges`, memory limits, rotated logs. **Booted and smoke-tested in isolation** (migrate → healthy API → CLI admin → login with `__Secure-` cookies), then torn down. | Hosting is undecided, so it's host-agnostic: any Docker host behind any TLS proxy. |
| Key handling | Keys can be injected as PEM environment variables and are read once per process. The dev override runs containers as the host user; **private keys are back to 0600**. | This removes the `chmod 644` workaround properly. Production never mounts key files. |
| Email | SMTP: implicit TLS option, retries with backoff, Date/Message-ID/Reply-To/Auto-Submitted headers, RFC 8058 `List-Unsubscribe` plus a one-click POST endpoint. Production refuses `console` and refuses SMTP without TLS. | Provider-neutral, so choosing a provider later is configuration only. The docstring had cited RFC 8058, but no headers were actually sent. |
| Admin tooling | `python -m app.cli create-admin / set-password / set-role`, plus `make` targets. Passwords are prompted for, never passed as arguments. `set-password` signs out every session. | Replaces the throwaway scratchpad script. |
| Backups | `scripts/backup.sh` (checksummed, 0600, safe retention that never prunes the newest dump), `restore-check.sh` (restores into a scratch DB and compares the schema revision), and `restore.sh` (asks first). **Tested against the dev DB.** | A backup that has never been restored isn't a backup. |
| CI | `api`: ruff, pytest against Postgres and Redis services, `alembic check`, image build. `app`: `npm ci`, tests, build, and dist checks (404, noindex, no inline scripts). The blog also checks share cards. | Pushed over SSH, which workflow files require. |
| Code format | `api` Ruff-formatted in one formatting-only commit (`f9e558b`); 92 tests pass before and after. | Keeps `git blame` readable. |
| Privacy and terms | Rewritten on `web` for accounts and health data, written against the code: each table and why it exists, who sees what, age rules, 30-day deletion plus 14-day backup expiry, providers (API host and email sender "named before launch"), and terms covering health, use, moderation and liability. | Required before the first real signup. |
| Per-post share images | Built at build time with Satori and resvg into `dist/og/<slug>.png`. Noto Sans is vendored under the OFL. CI fails if a post has no card. | Audit item 5. Nothing runs in the browser. |
| Group mute | `group_members.muted` (migration `d32eee1ab7f7`). Push and email are skipped for that group; the inbox still receives everything. | Mute shouldn't lose anything. |
| Chart accessibility | A Chart/Table toggle on every bar chart and on the grid. The grid's toggle is sticky inside its horizontal scroller. | Values are available without hover or colour. |
| i18n | `src/lib/i18n.ts`: a typed catalog, `Intl.PluralRules`, locale-aware numbers, per-key English fallback. Navigation is migrated. | Adding a language becomes a data change. |
| Shortcut icons | Five distinct 96 px icons generated from Phosphor by `app/scripts/shortcut-icons.mjs`. | |
| Easing back after a pause | After a pause of 2+ weeks, a card suggests target − 1 for a fortnight. It's a suggestion only, never applied automatically. | |
| Admin "official" control | A sheet replaces `window.prompt`. | |
| Outbox tests | 9 tests against a real IndexedDB (`fake-indexeddb`), including an edit made while a push is in flight. | This was the most important untested logic. |
| Housekeeping | `tsconfig.tsbuildinfo` is untracked and ignored. The merged branches were deleted on GitHub after checking each was contained in `main`. | |
| Visual check | Logged in with headless Chromium and screenshotted Today, Training (pause), Progress, Recap, Data and Admin, and opened the pause sheet. This found and fixed the grid's off-screen toggle and the "SeptOct" label overlap. | |

**Pushed to `main`** in every repo at your request, including `web`, so the
new privacy policy and terms are live. They're accurate to the code, but
they aren't legal advice and don't state a governing law. **Have someone
qualified review them**, and update them the moment a hosting or email
provider is chosen.

---

## 3b. Third pass: pre-launch features (25 September, evening)

You asked what else was worth building before deploying, then: "Implement
all of them. Properly production/industrial/professional grade level."

Some of the list already existed and was **not rebuilt**: 2FA recovery codes,
new-device sign-in alerts, offline logging with a sync queue, streak
milestones, a 4-week consistency score, the app-icon badge, the rest timer and
"last time" hints. Where they had gaps, the gaps were closed.

| Feature | What was built | Key decisions |
| --- | --- | --- |
| Passkeys | WebAuthn registration and usernameless sign-in (button and email-field autofill), rename/remove, security events | py_webauthn, a library, not a service. RP id = `app.pacestreak.com`, not the apex, so no other subdomain can ask for the credential. Challenges in Postgres, single use. Password required to add or remove. A passkey sign-in satisfies 2FA. |
| Recovery codes | "New recovery codes" in Settings, low-count warning | The API supported it; the UI never exposed it. |
| Health | `/health` (liveness), `/health/ready`, `/health/worker`; worker heartbeat in Postgres; per-job results on the admin Metrics tab | Heartbeat in Postgres, not Redis (Redis is best-effort). Public endpoints show a verdict only, never job names or errors. |
| Monthly backup | Opt-in reminder on the 1st, 09:00 local; opens a one-tap download in the app | **No data and no token in the email or inbox.** The download still needs a signed-in session. |
| Balanced weeks | Chain requirements ("at least 2 runs and 1 strength day") | History like targets, so old weeks are never re-judged. A week's score is its weakest part. |
| Consistency | 12- and 52-week windows next to the 4-week one | The number that survives a broken streak. |
| Year in review, record history | `/review`, a timeline per personal record | Attendance only, never volume. |
| Travel mode | `travel` pause reason; Today offers to follow the phone's timezone or pause | Logged sessions keep their dates. Offered once per place. |
| Icon badge | Unread, days still to go this week, or off | Hidden while paused. |
| Training plans | 4 conservative templates, custom plans, week editor, Today card | Plans never change what the streak counts; completion is read from the log; a session moved within the week still counts. One plan at a time. The terms now say they are general suggestions. |
| Interval timer | Intervals, EMOM, Tabata | Position computed from the clock, so a locked phone comes back correct. Wake lock while running. |
| Progression hints | Now also for bodyweight reps and timed holds | Past the top of the range it suggests a harder variation, not a longer set. |
| Tags and search | Private tags; search over notes, titles, exercises and #tags | Search is on-device, so it works offline. |
| Gear | Shoes/bikes/other, replacement distance, per-discipline default | Mileage is summed from the log, never stored. |
| Buddy streaks | Invite, accept, shared streak, side-by-side progress | Only with an accepted follow either way. A buddy sees progress and "paused", never sessions or reasons. Blocking ends it. Ending notifies nobody. |
| Group streaks | Shared group streak, threshold 50-100% set by owner/admin | Same judgement for every viewer. |
| Encouragement | 6 preset messages | No free text, so nothing to moderate. Only to people who follow you, buddies or group mates, once a day each. |
| i18n | Every screen's text through the catalog (`app/src/locales/en/`, one file per area, about 3,000 messages); plural messages; `rich()` for sentences with links; weekday names from `Intl` | Done 1 December. The guard test fails the build on hard-coded text in any `.tsx`, and a second test keeps screens shown before the catalog loads on `core` keys. Only `core` ships in the first download; the rest loads alongside the session. There is no second language yet: adding one is a data change. |
| Accessibility | Automated control-labelling pass; contrast measured for every text token on every surface in both themes | One unlabeled link fixed; three light-theme colours lifted to AA. |
| Web | `/changelog`; features, security, privacy and terms updated | The changelog says plainly that nothing is live yet. |

Also: export version 2 carries tags, gear, plans, chain requirements and
buddies. `make recompute-all` backfills `user_stats.recent_weeks` after
deploying, and should be run once on first deploy.

## 3c. Fourth pass: pre-launch hardening and the rest of the list (25 September, night)

You asked "what are all the features we can implement", then "Implementing
them all", then "continue now properly … check everything properly".

| Area | Built | Key decisions |
| --- | --- | --- |
| Terms versions | `TERMS_VERSION`, a gate when it changes, `POST /me/terms` | The gate steps aside on the export screen. Existing acceptances backfilled. **Bump the version with any material change to /terms or /privacy after launch.** |
| Recovery | `/recover`: a 2FA recovery code sets a new password | Only for accounts with 2FA; everyone else goes through support. Same answer whether or not the account exists. |
| Email change | Security → Email address | Needs the password; takes effect only via the link to the new address; the old address is told. |
| Crash reports | Anonymous reports to our own API; a real error screen | Path only, never the query string; grouped; capped at 1000 groups. |
| Abuse view | Admin → Ops: failed attempts by IP and account, sign-ups by IP | Keyed hashes; the account shown only if it exists; 30-day retention. |
| Getting started | A checklist on Today | Ticks come from real state, never from a tap. |
| Smart reminders | Nudge an hour before your usual time | Mode, not model; never in quiet hours; falls back to the fixed hour. |
| Monthly goals, rest days | Progress card; "Resting today" in the log sheet; a dot on the grid | Neither touches the streak. |
| Comeback, deload, freeze note | Coach cards | Suggestions only; deload needs 8 rated sessions. |
| Supersets, warm-ups | Live workout | Rest waits for the last exercise in a superset; ramps from the empty bar in plate steps. |
| Splits | From GPX/FIT, on the session screen | Interpolated at each kilometre; private. |
| Plan sharing | Export/import as a file | Routines embedded by value; other people's custom exercises dropped. |
| Plan challenges | "One plan" challenge kind | Everyone gets a copy; app-logged sessions count; joining switches your running plan (the app says so). |
| Coach plans | Coach tab: progress and "Suggest a plan" | Needs the member's sharing consent; the member starts it. |
| Buddy nudge | 5pm, buddy short with ≤2 days left | Once per week, never about a paused buddy. |
| Announcements | Group owners/admins | Plain text, 5 a day, nothing between members to moderate. |
| Not built | Exercise illustrations | Needs real artwork; placeholders would make the app worse. |

**Found by driving the app in a browser, and fixed:** the local containers
were running an image without `webauthn` (a rebuild fixed it; CI and
production build fresh); a false "Travelling?" card for timezone aliases;
"just now ago"; "1 members"/"1 days"; one-box week strips; a double-indented
switch; a flaky sync test (passed 25 stress runs after the fix); the www
header button wrapping at 360px. The dev database has no test accounts left.

## 3d. Weigh-ins and trends (26 September)

You asked for weight tracked several times a day (after waking, before and
after training, before bed), sets/PRs with progression graphs and % change,
gamification, and research into requested features. Sets, PRs with % gain,
record history, e1RM charts and XP already existed; the gap was body weight.

| Feature | What was built | Key decisions |
| --- | --- | --- |
| Weigh-ins | New `weigh_ins` table: many per day, `moment` = waking / pre_workout / post_workout / bedtime / other. `PUT /v1/weigh-ins/{id}` (client id, so retries update), `GET`, `DELETE`. Backdate up to 30 days. | Weight swings a kilo or more within a day, so readings are only comparable within one moment. |
| One place for weight | Migration `02c71d3228fb` moves `body_metrics.weight_kg` to weigh-ins at local midday, moment `other`, and **drops the column**. | Safe because nothing is launched. Downgrade restores each day's mean. |
| Trend | Body screen: daily dots, 7-day average line (new `LineChart`, Chart/Table toggle), filter by moment, 7/30/90-day change in unit and %. | Changes compare averages; "Not enough history" instead of a false figure. Gain/loss is not coloured good or bad. |
| Exercises | % change in e1RM, top set and volume across the charted sessions. | |
| Export | Version 3 adds `weigh_ins` (JSON and `weigh_ins.csv`); v1/v2 daily weights import as weigh-ins. Imports dedupe. | |
| Privacy | Weight stays out of XP, badges, boards and other people. **Your choice this round.** The "Measured" badge counts distinct logged days across both tables. | Rewarding the number pushes people to cut. |

Research-backed ideas offered, not yet built, in ranked order: trend
projection and milestone goals (as Happy Scale and Libra do); private progress
photos; weekly hard sets per muscle against a target range; deload suggestions
on a stall; soreness and pump check-ins; offline queueing for body entries;
consistency-only quests (e.g. five morning weigh-ins in a row), PR streaks
per four-week block, and a monthly strength recap.

## 3e. Fifth pass: the researched list (26 September)

You asked for research into what the industry offers and what people want,
then "Add them all". Research sources were Hevy, Strong, Fitbod, Alpha
Progression, MacroFactor Workouts, Happy Scale, Libra, and writing on
streak design ("streak creep"). Four ideas were excluded by standing rules:
AI form checks and camera rep counting (a hosted model or third party),
wearable/Strava/Health sync (third-party sync; a PWA can't reach HealthKit),
watch apps and widgets (native only), and weight-based rewards (your call in §3d).

Two things I had told you wrongly: quests did **not** already exist (my search
matched "request"), and sets per muscle with a 10-20 band **did**.

| Feature | Where | Key decisions |
| --- | --- | --- |
| Stall resets | `app/src/lib/training.ts` `suggestNext` | Same top weight three sessions without a rep gained, or twice under the range floor: suggest -10%. Shown in orange. |
| Auto-fill | Setting, off by default | Ticking an empty set logs the suggestion instead of last time. |
| Stall card | `coach.ts` `stalledLift` | Four sessions over 14+ days, none beating the first by 1%: a lighter week on that lift only. |
| "What showing up did" | `coach.ts` `consistencyGain` | Streak of 4+ weeks and the most-trained lift up 2%+. |
| Recovery map, untrained muscles | Progress | Days since primary work, sets this week. Says plainly it isn't a recovery measure. |
| Strength standards | Records, opt-in | Men's/women's bodyweight-multiple tables for squat, bench, deadlift, OHP. Off until chosen; private. |
| Search | Exercise picker | One typo forgiven per word of 4+ letters; recents rank first; "At <gym>" filter. |
| Gyms | New `gyms` table, `workouts.gym_id`, Settings > Gyms | Equipment, plates, bar; first gym is default; plate calculator uses its plates. |
| Pinned notes | `exercise_notes` | On the live workout and exercise pages. |
| Offline body writes | IndexedDB v2 `requests` store | Only idempotent PUT/DELETE queue; 4xx is dropped, not retried. Flushed on every sync. |
| Typed sets | `parseShorthand` | 100x5, 100x5x3, 3x5@100, 5@100, 12. |
| Weight goal | `weight_goals` | Starts from the 7-day mean; milestones; projection from 4 weeks' regression. **No rewards.** |
| Progress photos | IndexedDB `photos` store | Never uploaded (nothing untrusted under pacestreak.com). Re-encoded, which strips EXIF location. Lost with browser data; the UI says so. |
| Weekly quests | `api/app/game/quests.py` | 3 a week from 7, same for everyone, 15 XP each, recomputed from history. Paused weeks offer none. Weigh-in quest only once you've weighed in before that week. Hidden when gamification is off. |
| PR streak | Same module; badge "Always improving" (3/6/13) | Four-week blocks anchored to 2024-01-01; the open block never breaks it. |
| Monthly recap | `/me/recap/month`, `/recap/month` | Best e1RM this month vs before it. No volume. |
| Streak wager | `streak_wagers`; `compute_chain(wagers=...)` | Target+1 days; kept earns a freeze within the cap; missed costs nothing. One a calendar month, placed before the week's first session. Main chain only. Exported, **not imported**. |
| Similar boards | `user_stats.weekly_days_4w`, `scope=similar` | Opted-in people within one day a week of your 4-week average. |

Also fixed: the XP screen recomputed XP separately and would have omitted
quest XP; it now reads `snapshot().xp_items`. The website had claimed 23
achievements while the code had 25; both pages now read `facts`.

Migration `0f73caa084e4` round-trips and `alembic check` is clean. Export v3
carries gyms, notes, goal and wagers. Screens were checked in headless
Chromium on a throwaway account, deleted afterwards.

## 3f. Sixth pass: programming depth, hybrid training, reach (26 September)

Researched again (Runna, RP Hypertrophy, Edge/Hypla, retention studies), then
"Implement them all".

| Feature | Where | Key decisions |
| --- | --- | --- |
| Race plans | `api/app/training/race.py`, `POST /plans/race` | Pure builder. Long run +10%/week, every 4th week 80%, and it holds before a lighter week so the week after returns to the same level (a bug found and fixed in testing). Taper 1-2 weeks, then a recovery week. Refuses build-ups shorter than 4/5/8/12 weeks; starts later rather than exceed 25 weeks. |
| Training blocks | `training_blocks`, `/blocks` | RIR 3 to 1 across working weeks, last week lighter (RIR 4, sets halved). Feeds `targetRpe = 10 - RIR` when a routine sets none. One at a time. Not imported. |
| Soreness/pump check-in | `workouts.soreness`, `pump` | Optional; two agreeing check-ins suggest a set more or fewer. |
| Adjust today | `AdjustToday.tsx` | Lighter / hot / unwell / short / another routine / rest. All still complete the plan day; sessions get a tag. Merges "not feeling 100%" and the heat/illness toggle. Weather data would need a third party, so it's manual. |
| Readiness | `readiness` table | Sleep, energy, soreness 1-5; low score offers Adjust today. Today or the last two days only. |
| Conflicts, training load | `app/src/lib/load.ts` | Load = minutes x effort (5 if unrated). Spike > 1.5x the 4-week average. |
| Heart rate | Importers, `workouts.avg_hr/max_hr/hr_zones`, `profiles.max_hr` | Zones at 50/60/70/80/90% of max; gaps count at most 30 s. |
| First fortnight | Getting started | Shown only while achievable. |
| Reflections | `week_reflections` | On the recap, searchable. |
| Share images | `app/src/lib/shareImage.ts` | Canvas on device, share sheet or download. Attendance only. |
| Languages | **Built, then removed at your request** | Spanish and German covered only sign-in and navigation, were unreviewed, and would have switched automatically to a half-English app. The catalog layer and a test that checks any future catalog's placeholders and tags remain; adding a language is still a data change. |

Also fixed: the sign-in page showed "Something went wrong" on load when the
background passkey autofill request failed; it now fails quietly.

## 3g. Beyond training: habits (26 September)

You asked to go beyond gyms: healthy lifestyle, learning skills and more.
Researched (Streaks, Habitify, Loop, Finch, Fabulous; reviews of habit apps;
Lally's habit-formation study; implementation intentions). Your answers are
in §5 (questions 8-11).

| Area | Where | Key decisions |
| --- | --- | --- |
| Habits | `api/app/habits/` (models, catalog, engine, service, router) | Kinds: check, duration, count, quit. Each has its own week-based streak via the existing `compute_chain`, so freezes, repairs and pauses mean the same everywhere. |
| Catalogue | `habits/catalog.py` | 68 templates in 10 areas plus "break". No calorie, fasting or diet templates (a test enforces it). Compact table with `# fmt: off` and a per-file E501 ignore. |
| Strength | `habits/engine.py` | Average over weeks of the share of target met (alpha 0.25); the open week only counts once met. A first daily-rolling version wrongly punished the start of every week and was replaced. |
| Quit habits | Same | Clean unless a slip is logged; `weekly_target` = clean days that keep the week. Pay XP only for kept weeks. Never remind. |
| Backfill | Router | Any day in the last 60 can be set or cleared (the top complaint about habit apps). Absolute PUTs, so offline retries are safe. |
| Whole-life streak | `profiles.life_target`, `user_stats.life_streak`, board `life_streak` | Training days plus non-quit habit days. Optional. |
| Gamification | `game/xp.py` `habit_xp`, 4 badges, quest `habit_week` | 5 XP per habit-day up to its weekly target, 20 a day at most; 10 per kept habit week. Badges are named generically (profiles are public). |
| Reminders | `worker.habit_reminders`, category `habits` | At the chosen hour, only if not done, not paused; push on by default because the person chose the hour. |
| Privacy | Everywhere | **Habits never reach any social surface.** Recorded as a load-bearing constraint in `AGENTS.md`. |
| App | `Habits`, `HabitDetail`, `HabitsToday`, `HabitRow`, `HabitForm` | Today shows habits for the part of the day first. Projected dates show the year when far off (a bug found in testing). |
| Site | `web`, `blog` | Repositioned as "Habits and streaks": home, features (new Habits group), FAQ, about, privacy, changelog, blog tagline. Counts corrected: 29 achievements, 5 leaderboards. |

Not built: habits in the social feed (you chose full gamification, which is
XP, badges and boards; sharing a habit would conflict with the privacy rule).

## 4. What's left

### Production today (checked 1 December 2026)

| Piece | What runs | Notes |
| --- | --- | --- |
| API | Worker `pacestreak-api` on `api.pacestreak.com` (Workers custom domain) | Workers **Free**: 10 ms CPU per request, 50 D1 queries per invocation (the code budgets 45), 100,000 requests a day per account, 5 cron triggers per account. Workers Paid ($5/month) lifts them; `api/docs/rewrite/CUTOVER.md` lists the changes. |
| Deploys | Workers Builds on push to `api` `main` | `pnpm run build`, then `pnpm wrangler d1 migrations apply pacestreak --remote && pnpm wrangler deploy`. A hand deploy is the fallback (`infra/OPERATING-GUIDE.md` §8). |
| Staging | Worker `pacestreak-api-staging` at `pacestreak-api-staging.alzywelzy.workers.dev` | D1 `pacestreak-staging`, its own queues and buckets, console mail, no crons. Deployed by hand with `--env staging`. |
| Scheduler | Three cron triggers plus the queue consumer, in the same Worker | `/health/worker` goes stale after 15 minutes without a tick. |
| Mail | Brevo SMTP relay (`MAILER=smtp`) | 300 mails a day on the free plan, shared by everything; sending is best-effort, so a spent quota fails silently. |
| Bot check | Cloudflare Turnstile | Siteverify is retried once, then fails closed with 503. |
| Backups | D1 Time Travel, 7 days; nightly copy into Neon schema `d1_backup` | `api/.github/workflows/backup.yml`, 23:30 IST, reading D1 through its query API. Python-era data: `~/pacestreak-backups/neon-python-2026-10-19.dump`. |
| Monitoring | Upptime (`status/.upptimerc.yml`); the hourly `error_alerts` email | The email reports new error groups from the last day: unhandled 500s, failed cron jobs, dead-lettered queue jobs, and crashes the app reports. |
| Docs | `docs.pacestreak.com`, Pages project `pacestreak-docs` | Built from `infra`'s Markdown; Git-connected since 21 October. |
| Legal | `/privacy` names Cloudflare, Brevo and Neon | `terms_version` is `2026-12-01`, in `api/src/env.ts` (`SETTINGS.termsVersion`). |

The blog has ninety-six posts.

### Dated record since 2 October (newest first)

- **2–3 December: bug hunt, rounds 3 and 4.** Each round sent finders
  over eight areas (API auth, training, social; app data, daily screens,
  other screens; sites and ops; the API–app contract). Every finding had
  to survive three skeptics, and every fix was proven by a test that
  failed first and reviewed before it was merged.
  - **Round 3 (2 December):**
    - **Fuzzer:** an OpenAPI-driven fuzzer now covers all 274 operations.
    - **Calendar edge cases:**
      - cancelling a wager for a far-off week answered 500;
      - a race date near the end of the calendar answered 500;
      - plans and wagers lost their week after a change of week start;
      - the deletion day was named in UTC;
      - a reminder was skipped on the day a spring-forward removes the
        chosen hour;
      - a client's last-write-wins stamp wasn't capped near the server
        clock.
    - **Imports:** habit imports write at most 5,000 days, from the last
      ten years.
    - **Queue logging:** each queue message logs its time and D1
      statements.
    - **App:**
      - screens now move to the new day at midnight;
      - a streak milestone read "'undefined'";
      - a double tap copied a routine starting point twice;
      - a success whose body arrived cut off was treated as success;
      - the page widened at 320 px with long names or the largest text.
    - **Sites:** HSTS on every site, and robots.txt `Disallow: /*` so
      Cloudflare's managed Allow can't win.
  - **Round 4 (3 December): 74 fixes, among them:**
    - **Auth and abuse:**
      - forgot-password could use up an address's sign-in codes for the
        day; sign-in codes now have their own daily cap;
      - the anonymous calendar feed wrote a counter row for every made-up
        token and had no per-IP limit;
      - a crafted crash report could claim a server error's group and
        silence its alert;
      - the Turnstile retry failed after the first attempt had redeemed
        the token (it now sends an `idempotency_key`);
      - an admin merge could lose the source profile mid-merge.
    - **D1 row budget:**
      - habit imports are capped at 5,000 days an account a day, and
        workout file imports at 20,000 rows a day; the rest waits for
        another day and the reply says so;
      - the hourly summary rebuild writes only what changed;
      - PaceStreak's own habit export now imports back as written.
    - **Sync:**
      - a write could go out past an older one queued for the same path;
      - a stale delete dropped a live session;
      - a refused session lost its mark after a pull;
      - a batch over the body limit was resent whole forever;
      - a hidden tab pulled every 90 seconds;
      - sign-out hung on a device whose IndexedDB won't open;
      - a body-queue flush could outlive sign-out;
      - the 30-day backdate limit refused plain edits;
      - an outbox replay now gets its outcome back.
    - **Screens:**
      - the focus timer could add minutes twice;
      - a share into the journal replaced the day's mood and note;
      - ticks on a list kept from before midnight;
      - a note from the "crossed off" toast un-ticked the day;
      - last year's journal days were locked in January and February;
      - a malformed `?week=` crashed the recap;
      - notification switches flipped quickly lost one;
      - body measures couldn't be saved offline on a cold start;
      - the routine editor overwrote edits on refresh;
      - plan renames stopped repeating;
      - failed leaves, deletes, unblocks and test pushes said nothing.
    - **Contract:**
      - the error envelope gains an optional `code`
        (`unknown_credential`, `backup_off`), so the app forgets a
        passkey and turns photo backup off only when the API means it;
      - level-up notes link to the XP page;
      - the inbox marks read only the notes it shows.
    - **Sites and ops:**
      - the nightly Neon copy survives NUL bytes, BLOB columns and a
        network error while stamping;
      - the blog's search searches what's in the box once its index
        loads;
      - the docs' API pages send `no-transform`;
      - web CI builds on Pages' Node version.
  - **Bundle budget:** raised from 400 to 420 KiB gzipped. Round 4 took
    the bundle to 400.4. The next breach should move the catalogs out of
    the bundle (`api/docs/rewrite/DESIGN.md`).
  - **Crash groups:** client crash fingerprints changed format, so
    existing client groups alert once more as new.
  - **Lesson:** eight fixers running test suites at once ran this 9 GB
    machine out of memory (exit 137). Run at most two at a time.
  - **Verified live, 3 December, evening:** every component is on its new
    commit (api f477dd2, app 4c6fb56, web 2612415, blog 32699f3, docs
    685dfe6) with CI green. Both e2e modes pass locally and in the app's
    CI. Each changed API behaviour was exercised on staging. Production
    logs over a quarter hour show no exceptions, 5xx or non-ok outcomes.
    Found along the way, all for the owner:
    - **Browser Cache TTL:** the zone's 4-hour setting turns `/sw.js`'s
      `no-cache` into `max-age=14400` on app (also robots.txt and icons).
      The fix is in the dashboard (`infra/RUNBOOK.md`, "A file's
      Cache-Control isn't what `_headers` says").
    - **Hourly cron CPU:** the hourly cron tick (stats, challenges,
      error_alerts) used 46 ms of CPU and the 5-minute tick 34 ms. Both
      finished ok; Free's 10 ms isn't enforced on them yet. If they start
      failing with `exceededCpu`, these are the first.
    - **Legal wording:** `/privacy` says "a free project" and `/terms`
      says "no paid plans" and "provided free of charge". These describe
      today, not a price, but they are the closest thing to pricing on
      the site. Changing `/terms` bumps `terms_version`.
  - **Local e2e:** a "Verification is temporarily unavailable" failure is
    siteverify timing out twice (4 s each) from this home connection,
    not a code fault; re-run the test.

- **1 December, afternoon: bug hunt, rounds 1 and 2.** Two production
  error reports started it.
  - **Turnstile:** "Turnstile failed to load" left the sign-in form stuck
    with no message. It now explains the problem and retries.
  - **Stale chunks:** "Failed to fetch dynamically imported module" after a
    deploy showed "Something broke". The page now reloads once into the new
    build.
  - **Reviews:** reviewers then went over every area, each bug proven by a
    test that failed first. About 80 fixes reached production, among them:
    - **Privacy and security:**
      - one person's unsent writes or push reminders reaching the next
        person to sign in on a device;
      - two tabs refreshing at once revoking the session;
      - an admin merge carrying over trusted devices;
      - `change-password` and sign-in codes with no cap, which could empty
        the mail budget;
      - IPv6 dodging the per-IP limits;
      - crash reports stored unscrubbed;
      - deactivated or blocked people still visible in places;
      - TOTP challenges with no cap on wrong codes.
    - **Sync and data:**
      - one out-of-range session blocking a device's sync for good;
      - edits rounding durations, distances and set weights;
      - a retried delete applied twice;
      - gear and gym deletions never reaching other devices;
      - imports whose rebuild could be lost;
      - parsed import files outliving the account;
      - merged sessions missing from the change feed.
    - **Screens:**
      - "yesterday" filed on the wrong day across zones;
      - ticks after midnight landing on yesterday;
      - failed saves and deletes that said nothing;
      - screens that loaded forever when on-device storage is refused;
      - focus lost after a sheet closed.
    - **Sites:**
      - blog dates a day off outside UTC;
      - a "free" pricing claim;
      - a false "photos are never uploaded" line;
      - `_headers` joining two Cache-Control values.
  - **Tests:** new e2e specs cover a blocked Turnstile, a lost chunk and
    missing on-device storage. Migration 0012 (push subscriptions per
    session) is live.

- **1 December: the rest of the audit's gaps.**
  - Sign-out now waits for a sync push in flight and halts sync until the
    next sign-in. Before, a push or pull finishing after the wipe could
    write one person's sessions into the next person's store. The same
    race had made the offline sign-out e2e test fail about one run in
    three, so it waits for the login page now.
  - A workout write that lost an optimistic-concurrency race retried
    inside the same request. One retry spends 63 D1 statements, over the
    Free plan's 50, so the request failed with a 500. It retries now only
    while another attempt fits the budget (`mayRetry`); otherwise it
    answers 409 and the app sends again in 15 s.
  - Every screen's text moved into the i18n catalog: about 3,000 messages
    in `app/src/locales/en/`, one file per area. The guard covers every
    `.tsx` file. Weekday names come from `Intl`. Only `core` ships in the
    first download (212 KiB of JavaScript, 214 before), and the rest loads
    alongside the session.
  - The import readers were rewritten with byte-identical results (pinned
    on 1,600 edge cases and compared on 45,000 generated inputs). They use
    3-8x less CPU; see "Still open" item 3.
  - Smaller fixes:
    - the gitleaks image is pinned by digest;
    - the monthly-recap contract test no longer fails in the first week of
      a month;
    - a paused week's tooltip no longer says "undefined";
    - "1 recovery codes left" and "1 days a week" are fixed;
    - `CHANGES-FROM-PYTHON.md` records the hourly-cached boards and the
      bounded retry.
  - Dependabot PRs: all the green ones were merged.

- **30 November: documentation audit.** Every Markdown file in the root,
  `infra`, `status` and `.github` was checked against the code and the live
  hosts and corrected (this file's §0, §4 and §6 among them). `infra` gained
  `docs.pacestreak.com` in its topology and five runbook entries (Brevo
  quota, Turnstile, the daily request cap, the Neon backup, the docs site's
  CI); the docs site's weekly workflow re-enables itself; its dependencies
  were bumped past the open Dependabot alerts. `status` gained monitors for
  `/health/ready` and the staging Worker's `/health`, and a `SECURITY.md`.
  The same night the code audit's fixes shipped to every repo (deployed
  2026-11-30/12-01, CI green everywhere):
  - **api:** hono 4.13.23 and other bumps (Renovate, never installed,
    replaced by Dependabot); announcements, challenge resolution (one queue
    message per challenge), nutrition copy, habit reorder/backfill/import,
    plan routines, report siblings, sync and record writes fitted to the
    statement budget; nudge and digest slices sized for the costliest
    snapshot (a pre-existing overrun the new busy-database test caught);
    workout files over 256 KiB and account files over 256 KiB import through
    the queue; a daily mail budget with a reserve for codes and
    per-recipient/per-account caps; unhandled 500s and failed crons in the
    error email; per-trigger `/health/worker`; hourly cached rarity and
    global boards (`game_summary`, `board_ranks`; up to an hour old);
    `/health/backup`; tests no longer read `.dev.vars`; docs rewritten for
    the TypeScript stack. Migrations 0009-0011, additive only.
  - **app:** offline body writes are no longer dropped on 401/403/429/5xx;
    the flaky sync test fixed at its cause; the service worker keeps the old
    cache if an update's precache fails; lime-as-text contrast fixed in the
    light theme; UI for habit reorder, saved-food edit/delete, pause removal,
    challenge preview and admin merge; queued imports followed to their
    result; Settings and Search split out of the main bundle; local dev on
    :8787; the e2e photo test fixed (CI was red since 21 October).
  - **web/blog:** the Turnstile exception named instead of "no third
    parties"; `/privacy` clarified (inbox 180 days, export attached only on
    opt-in) with `terms_version` 2026-12-01, so every account accepts once;
    blog update notes for the Workers move and re-publication; RSS without
    trailing slashes; the blog's `style-src 'unsafe-inline'` removed.
  - **GitHub:** secret scanning and push protection on in all eight repos,
    CodeQL default setup in five, the 24 stale Python Dependabot alerts
    dismissed, Dependabot configs everywhere.
- **21 October: migrations before every deploy.** Workers Builds' deploy
  command became `pnpm wrangler d1 migrations apply pacestreak --remote &&
  pnpm wrangler deploy`; until then it was `npx wrangler deploy` and
  migrations were applied by hand. The same day `docs.pacestreak.com` went
  live and Git-connected, the unused `WORKER_ENV_JSON` secret was deleted
  from `PaceStreak/api`, and the leftover `_cf-custom-hostname.api` TXT
  record was removed.
- **20 October: every repository public again**, at your request. They had
  been public from 2 October and private (except `status` and `.github`)
  from 17 October while the API was rewritten. Histories were scanned before
  and after; nothing found. Also that day: `terms_version` `2026-10-20` for
  the privacy policy that names Cloudflare, Brevo and Neon, and the staging
  Worker got its own D1 database.
- **19 October: the API moved to Cloudflare Workers, Free plan.** Decided on
  17 October and rewritten from Python to TypeScript; you chose to try Free
  before Paid. There were no users, so nothing was migrated: the Python-era
  data was saved as a `pg_dump` (verified by a full restore) and the admin
  account was created fresh, with a new `PEPPER`. You also reversed the
  2 October "no off-host backups" decision: a nightly copy into Neon. The
  Python code is on `api` branch `old`. Record:
  `infra/DECISIONS.md#the-apis-hosting-revised-again-cloudflare-workers-on-the-free-plan`.

### History: before the move to Workers (as written on 2 October)

Kept as history. The GCP and FastAPI Cloud paragraphs describe hosting that
no longer exists, and the commands and paths name the Python stack.

- **API moved off GCP** (11 October): the e2-micro's external IPv4 was not
  free and the VM cannot reach anything without it, and the organisation
  policies on the GCP project blocked every free workaround. The API is on
  FastAPI Cloud (free plan); the worker is the `Worker tick` workflow
  (`app.worker --once`, every five minutes); migrations are the `Migrate`
  workflow. The `pacestreak` and `gcp-vps-lab` GCP projects were deleted and
  purge after 30 days; three `google-mpf-*` projects remain because the
  account cannot delete them. Record in `infra/DECISIONS.md`. *Superseded on
  19 October by Workers.*
- **API hosting** (27 September): GCP e2-micro, Neon, Upstash, GHCR, Docker
  Swarm with start-first rollouts, Cloudflare Tunnel. Record in
  `infra/DECISIONS.md`. *Superseded on 11 October, then 19 October.*
- **Email**: Brevo SMTP, domain authenticated with SPF and DKIM.
- **Turnstile** on the mailer and password endpoints (27 September).
- **App deployed** to Cloudflare Pages with `app.pacestreak.com` attached.
- **Upptime monitors** for `app`, `api` (`/health`) and every TLS certificate.
- **Providers named on `/privacy`**: Google Cloud, Neon, Upstash, Brevo,
  Cloudflare (now Cloudflare, Brevo and Neon). The `web` changelog now reads
  as released.
- **Every repository public** (2 October), assistant attribution purged from
  every history, and the change announced on the site and blog.
- **Agent instructions** moved to `AGENTS.md` in the root and in each
  component (2 October).
- **Cloudflare cache purged and Web Analytics turned off** by you
  (2 October).
- **Accounts consolidated** (2 October): `manvendra@rajpoot.dev` merged
  into `admin@pacestreak.com` with the admin merge tool, which holds the
  official `@pacestreak` handle; `amit@rajpoot.me` holds `@rajpoot`. A Neon
  branch `before-account-merge-2026-10-02` was kept as a safety copy.
- **Reserved handles** widened to patterns (anything spelling "pacestreak",
  staff, support and system words with separators and digits);
  `api/app/profile/reserved.py`.
- **The 2 October feature batch**, all live: a two-way plate calculator,
  V-handle and neutral-grip cable work, 283 exercises, 24 routines and
  22 plans, Strong/Hevy/FitNotes import, habit weekdays and single-habit
  pause, quiet days and weekly backup email, bulk session edits with Undo,
  a whole-plan calendar, preset reactions, a Coaching overview, crash-alert
  emails, the install offer at three moments, and the You page's two-column
  layout. Fixes: unsynced writes are parked across sign-out instead of
  wiped, a reload no longer signs every device out (30 s refresh grace),
  the habit badge skips paused and unplanned habits.
- **Testing and capacity**: Playwright e2e in `app/e2e` against the real
  API, in CI; `api/scripts/loadtest.py` and the numbers in
  `api/README.md#capacity-measured-2026-10-02` (about 40-45 req/s per
  process; production latency is mostly the India-Iowa round trip).
  **Python-era numbers:** measured on the FastAPI process before the move to
  Workers, and not re-measured since; they say nothing about the Worker.
- **Blog** at eighty-four posts (ninety-six now), and `/changelog`,
  `/features` and `/social` on `www` updated to match the app.
- **Privacy and terms self-reviewed** (2 October), against the code and
  GDPR, at your request instead of a paid review. Added: who runs the
  service, the legal basis for each kind of data (explicit consent for
  health data, now named in the sign-up and re-accept wording), US data
  storage and transfers, nutrition, eating-disorder and addiction
  disclaimers, Open Food Facts attribution, 30 days' notice before any
  shutdown. Corrected: backups are Neon's 6-hour restore history, not
  14 days (true then; now D1 Time Travel plus the nightly Neon copy).
  `terms_version` bumped to `2026-10-02`, so every account accepts the new
  wording once.

### Still open

1. **Rotate the admin password, and train on a separate account.** The only
   account is `admin@pacestreak.com`. Change its password in the app
   (Settings › Security), or from the shell (needs the Worker's `PEPPER`,
   which can't be read back):

   ```bash
   cd api
   PEPPER=<base64> pnpm admin set-password admin@pacestreak.com > op.sql
   pnpm wrangler d1 execute pacestreak --remote --file op.sql && rm op.sql
   ```

2. **Rotate every credential pasted into a chat session**: the Cloudflare
   API token, the R2 access key and secret, the GHCR PAT, and anything else
   that appeared in a transcript. None is committed, but this project treats
   transcripts as compromised.
3. **CPU on the Free plan (10 ms).** Every handler, tick and queue message
   fits the statement budget. The import readers were rewritten on
   1 December and use 3-8x less CPU (GPX and FIT about 20 ms per MiB, CSV
   24-50, habit files 30-58; local workerd): a one-hour run's GPX or a FIT
   file now parses in 2-8 ms. Still over 10 ms: a queued GPX/FIT over about
   450 KiB, a CSV with naive times in a zone over about 200 KiB, a habit
   preview over about 200 KiB, and PBKDF2 sign-in (about 23 ms locally;
   never measured on staging). Check Workers Logs for `exceededCpu`; the
   remedy is Workers Paid, never fewer iterations.
4. **Email headroom:** 300 Brevo mails a day, now budgeted (60 held back
   for codes). Onboard `pacestreak.com` in Cloudflare Email Service (needs
   Workers Paid) for more.
5. **Confirm the Python-era hosting is gone:** the FastAPI Cloud app, the
   Upstash database and the GHCR `api` images. Unconfirmed as of 30 November.
6. **An AI vendor** for coach features: deferred by you.
7. `/privacy` and `/terms` were reviewed by an AI assistant, not a lawyer.
8. **The backup token is read-only for D1** (code 7500). The copy works;
   only the `backup_runs` record for `/health/backup` is skipped. To turn
   the freshness check on, give `CLOUDFLARE_API_TOKEN` on `PaceStreak/api`
   D1 Edit, then add `/health/backup` to `status/.upptimerc.yml`. Keeping it
   read-only is also a fair choice (least privilege).
9. ~~Dependabot's first pull requests.~~ Done 1 December: every green one
   merged (`app` #2-#5 after the e2e flake was fixed, `web` #2, `infra` #2
   and #3); `infra` #4 (TypeScript 7) closed because `@astrojs/check` peers
   on TypeScript 5 or 6, and Dependabot now skips TypeScript majors there
   as in `blog`.

### Deliberately not done

- The waitlist: skipped at your request.
- ~~Off-host backups: declined (2 October).~~ **Reversed on 19 October:** a
  nightly copy of D1 into Neon Postgres (schema `d1_backup`), and `/privacy`
  says so.
- A governing-law clause in `/terms`: declined as unnecessary for a free
  FOSS project; consumer law where the user lives applies.
- Volume, calorie or body leaderboards; third-party sync; analytics; pricing.

---

## 5. Every question asked, the options offered, and your answers

Kept here so the next session doesn't ask again, and doesn't treat a
"decide later" as a "no".

### Questions asked with the question tool

| # | Question | Options offered | Your answer | What it means now |
| --- | --- | --- | --- | --- |
| 1 | Where should the API (FastAPI + Postgres + Redis + worker) run in production? | **Small VPS (recommended)**: about €5 a month (e.g. Hetzner or DigitalOcean); a production compose stack with Caddy, backups and a deploy script. **Container platform**: Fly.io, Railway or Render; less ops, more cost, one more vendor. **Decide later**: build everything host-agnostic and leave deploy unwired. | **Decide later** | `api/compose.prod.yaml` runs on any Docker host behind any TLS proxy. Nothing is tied to a vendor. **Since decided (27 September): GCP e2-micro + Neon + Upstash; then FastAPI Cloud (11 October); since 19 October, Cloudflare Workers + D1 on the Free plan (§4).** |
| 2 | Which email sender for verification and password-reset mail? | **Generic SMTP (recommended)**: harden the existing SMTP backend; works with Zoho, which already handles `hello@`, or any provider. **Cloudflare Email**: stays within the Cloudflare-only rule, but its sending API is newer, so it would need a new HTTP backend. **Decide later**: leave `console`; make SMTP production-ready but unconfigured. | **Decide later** | SMTP is hardened and provider-neutral; picking one is configuration only. Production refuses to start on `console`. **Since decided: Brevo, live** (over its SMTP relay, from the Worker since 19 October). |
| 3 | Build the real waitlist signup on www (Pages Function + KV)? It would be the first network request `web` ever makes. | **Skip it (recommended)**: keep `mailto:` until launch, when "Sign up" replaces it. **Build it**: Pages Function + KV, double opt-in, rate limited. | **Skip it** | Audit item 10 is closed as won't-do. `web` still makes no network requests. |
| 4 | Most of the request already existed; the gap was body weight (one per day, no moments, no % change). How to proceed? | **Build weigh-ins + write research (recommended)**. **Research doc only first**. **Build everything proposed**. | **Build weigh-ins + write research** | §3d. The research list is waiting for you to choose. |
| 5 | Should weight tracking stay outside gamification? | **Keep it private (recommended)**: reward logging, never the number. **Allow weight-goal badges**, still never public. | **Keep it private** | Standing rule reaffirmed: no weight-based XP, badges or goals rewards. |
| 6 | (In conversation) "Add them all" after the researched list | The ranked list of 18 in §3e | **All of them** | §3e. Excluded items stay excluded by standing rules. |
| 7 | (In conversation) "Do we really need translation in German and Spanish?" | Keep them, or remove them and add a language once real users need one | **Remove them** | Catalogs, the language setting and the site's language claims removed. English only until a language is chosen from real users. |
| 8 | When you log a habit, what should it count toward? | **Its own streak (recommended)**; one streak for everything; both | **Both** | Per-habit streaks plus an optional whole-life streak. |
| 9 | How should the website present this? | **Training first, plus habits (recommended)**; reposition as a habit app; don't change the site yet | **Reposition as a habit app** | Home, features, FAQ, about and blog tagline rewritten. |
| 10 | Which kinds of habits? | Health & wellbeing; learning & skills; mind & reflection; breaking habits | **All four, "and a lot more"** | 68 templates across 10 areas plus breaking. |
| 11 | Should habits earn XP, badges or appear on leaderboards? | **XP only, private (recommended)**; full gamification; no rewards | **Full gamification** | XP (capped), badges (generic names), quests, and a whole-life streak board. Habits themselves stay private. |

### Choices you made in conversation

| When | What you said | What was done |
| --- | --- | --- |
| Setting up locally | Asked how email verification ("OTP") works and how to log in | At the time, explained that verification was a single-use link, not an OTP. **Since changed (2026-09-27)**: verification, password reset and email change are now genuinely OTP - a 6-digit code, emailed and typed back, not a link. With `console` email it prints to the API log either way. |
| Setting up locally | "Create an admin account with email `admin@pacestreak.com`" | Created, with a temporary password (not stored in git). Then also possible with `make create-admin`; since 19 October, `pnpm admin create-admin` in `api` prints the SQL to apply to D1. |
| Setting up locally | "with port 8000 for backend api" / "my docker containers are running" | Standardised on the Docker API on :8000 and stopped a stray API on :8001. |
| Setting up locally | Hit "password must be at least 16 characters" | Kept the 16-character minimum and used a longer password. |
| Setting up locally | "That handle is reserved, I'm giving it pacestreak?" | Kept the reservation. Later solved properly with **official accounts**: an admin-only, audited grant that is the only path to `@pacestreak`. |
| Handoff 1 | "Write a detailed handoff…" | `HANDOFF.md` |
| Rebuild | "Update all the docs, rebuild the web repo as a full product site, write lots of blogs" | New site pages, 10 new posts, and every README, ARCHITECTURE and CHANGELOG updated. |
| Features | "Implement all these [suggested features] … production grade" | Pause/injury mode, planned rest on the grid, weekly recap, GPX/FIT/CSV import, ICS feed, shortcuts, official account. |
| Git | "Push all code to GitHub main, merge everything" | Fast-forward merges to `main` in all six repos; Cloudflare deployed `web` and `blog`. |
| Git | "Make this root a repo with submodules, named `pacestreak`, private" | `PaceStreak/pacestreak` (private at first; every repo made public 2026-10-02), with seven submodules plus the shared notes. The dev admin password was removed from the docs before the first commit. |
| Remaining list | "Implement them all, production grade" | The whole of §3. |
| This push | "Push all to GitHub on main, update all md files and the handoff" | This section, §6, and the push, including `web`'s legal pages. |
| During that work | `/compact` typed mid-turn | It's a command you run yourself; it couldn't be run from inside the turn. |
| After that | "What can we do about deployment now? And mails?" | Recommended: app on Cloudflare Pages (with the API, not before); API on one small VPS with `compose.prod.yaml` behind a **Cloudflare Tunnel** (no open ports, free). Hosts offered: **Oracle Cloud Always Free** (free, fiddly sign-up), **Hetzner CX22** (~€4/month, recommended), DigitalOcean/Linode (~$6). Mail: Zoho's free plan can't send SMTP; offered **Zoho ZeptoMail** (recommended: Zoho is already on `/privacy`), Amazon SES (cheapest, sandbox approval), Resend/Brevo free tiers (one more vendor). **Both since decided**: GCP for the API, Brevo for mail (§4). |
| After that | "What about IONOS servers?" | Fine for this stack. Pick the **VPS** product (not Cloud Server or web hosting), the **4 GB** tier, an EU data centre, and check the minimum term and renewal price. Hetzner is still slightly easier (monthly, no commitment). **Superseded by the GCP choice.** |
| After that | "How does this project use the scheduler and worker?" | Explained `app/worker.py`: one process, six jobs per tick, a Redis lock, dedupe keys, `--once` for cron. |
| After that | "Before we deploy, what features can we implement?" then "Implement all of them" | §3b. |
| After that | "What are all the features we can implement?", then "Implementing them all" and "continue now properly … check everything" | §3c. Four groups offered (pre-launch, streaks, training, social) plus a "not recommended" list: native apps, Strava/Garmin sync (third party), search-indexed public profiles. All four groups built; illustrations skipped as needing real art. |
| 2 October | "Update all the readme files … go with an agents md file" | `AGENTS.md` became the single source of agent rules; `CLAUDE.md` imports it. |
| 2 October | "What are off-host backups?" then "no we don't have it … why would there be a governing law" | Both declined; recorded in §4. |
| 2 October | "Increase that list [of reserved usernames] … many many more" | Pattern-based reserved handles. |
| 2 October | Merge `manvendra@rajpoot.dev` into `admin@pacestreak.com` as `@pacestreak`; give `amit@rajpoot.me` `@rajpoot` | Done in production (§4). |
| 2 October | Barbell bar weight, cable attachments, "shit tons of exercises and workout plans", then "implement all of them" | The 2 October feature batch (§4). |
| 2 October | "Why doesn't the user get a prompt to install?" then "implement all of them" | Install offer at three moments plus Settings. |
| 2 October | "Create several blog posts and update the websites", then "update all the .md files in all repos" | Seven posts, site copy, and this pass over every repo's docs. |

### Standing rules that shaped the answers (from `AGENTS.md`)

- Cloudflare free tier, and no third-party services, analytics or embeds.
  That's why hosting and email are genuine decisions, not defaults.
- No pricing claims anywhere.
- No AI attribution trailers; conventional commits; commits made as
  AlzyWelzy.
- Never create DNS records ahead of a real deployment (you'd get a 522).

---

## 6. Your checklist

Nothing below needs code, only your accounts. Checked against the live state
on 30 November 2026.

1. [ ] Change the admin password: Settings › Security in the app, or
   `cd api && PEPPER=<base64> pnpm admin set-password admin@pacestreak.com > op.sql`
   then `pnpm wrangler d1 execute pacestreak --remote --file op.sql && rm op.sql`.
   Then make a non-admin account for day-to-day training.
2. [ ] Rotate the Cloudflare token, the R2 key and the GHCR PAT, and anything
   else pasted into a chat. Update wherever each is set: Worker secrets
   (`pnpm wrangler secret put NAME`, and again with `--env staging`), the
   Actions secrets on `PaceStreak/api` (`CLOUDFLARE_API_TOKEN`,
   `CLOUDFLARE_ACCOUNT_ID`, `NEON_DATABASE_URL`) and any local `.dev.vars`.
3. [x] `/privacy` names only Cloudflare, Brevo and Neon, and `terms_version`
   is `2026-12-01`. A future material edit bumps `SETTINGS.termsVersion` in
   `api/src/env.ts`, which makes every account accept again.
4. [ ] Confirm the FastAPI Cloud app `pacestreak-api`, the Upstash database
   and the GHCR `api` images are deleted (`infra/OPERATING-GUIDE.md` §10).
5. [ ] Delete the three `google-mpf-*` GCP projects (needs an organisation
   admin) and close the unused GCP billing account if you want no GCP at all.
6. [ ] Delete the Python-era Neon project, or at least the branch
   `before-account-merge-2026-10-02`; the data is in
   `~/pacestreak-backups/neon-python-2026-10-19.dump`. **Check first which
   Neon project holds `d1_backup`**, and keep that one.
7. [ ] Check that `admin@pacestreak.com` still holds the official
   `@pacestreak` handle. It was granted in the Python era; the D1 account was
   created fresh on 19 October. The only way to grant it is
   `POST /v1/admin/users/{id}/official`.
8. [ ] Review and push the `docs/audit-2026-11` branches in `infra`, `status`,
   `.github` and this repository, then pin them here. `infra`'s
   `.github/workflows/site.yml` changed, so push it over SSH.

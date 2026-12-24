# Now

## First: the cross-spawn security fix, due since 2026-12-13

Add the override `'cross-spawn@>=7.0.0 <7.1.1': '7.1.2'` to `pnpm-workspace.yaml` and run
`pnpm install`, so the lockfile follows. It clears the CI audit failure from
GHSA-w3gc-668g-rf8f. 7.1.2 was published on 2026-11-29, so it is past the 14-day rule, and npm
still had it on 2026-12-24. Done when the CI audit passes. Then drop this block.

## Brand refresh and website redesign

Status: confirmed by the user on 2026-12-07. Stage 0 in progress.

### Goal

More free-session bookings. The website, the booking flow, the booking emails and new print
work share one brand that matches the logo.

Audience: adults who care about how they move. Postnatal recovery and senior strength are
named specialisms. This follows the commits of 2026-02-25 and 2026-05-11.

### Inputs

- The repo: `app/globals.css`, `app/layout.tsx`, the components under `components/`, the
  copy in them, `lib/email-templates.ts` and `public/images/`.
- The edited logo at `.scratch/logo-tagline/centred.png`.
- `.docs/spec.md` for the quality gates.
- The Design System type's own instructions, including `artifact-type/reference/from-code.md`.
- Vercel's custom events docs and pricing page, read 2026-12-06.

### Stages

Each stage ends with the user's sign-off.

0. Docs fix. Commit the removed Claude Design bullet in `CLAUDE.md`, the false claim in
   `README.md` that GitHub Actions runs Lighthouse, and this file, on a docs branch. PR it straight to `main`. Later updates to this file ride on `preview`.
1. Analytics baseline. First bring `preview` level with `main`. Add two Vercel custom events,
   both sent from the browser with `track` from `@vercel/analytics`. "Booking opened" carries
   one field, `source`, naming the button used. "Booking completed" fires where
   `components/booking-form/BookingWizard.tsx` sets submission success, so the booking API
   stays untouched. No names, emails or other
   personal data. A failing unit test with `track` mocked comes first. Proof on preview takes
   one test booking, as described under Test bookings. The outgoing event requests are read
   in the browser's network panel, and the dashboard's Preview view is checked. Then PR to
   `main`. It merges before stage 6 takes `preview`.
2. Audit. It covers the brand as people see it: colours against the logo, type, contrast,
   consistency, photos, tone of voice, page weight and the spec's gates. It runs the
   Lighthouse 12 command line tool with its default mobile preset, three runs, taking the
   median, against the live site. That records today's accessibility, LCP and CLS as the
   anchor. The preview gets the same runs. This sandbox blocked the trial run, so the user
   either allows it or runs the command with `!`.
   The repo's Lighthouse setup is stale: `.github/lighthouse-config.json` is used by nothing,
   and `scripts/validate-accessibility-compliance.sh` names a config that does not exist. It
   uses the AI-design
   tells listed in Anthropic's `frontend-design` skill as one lens. It includes research on
   current web and print design practice from named, opened sources. Output is a published
   artifact with recommendations.
3. Brand decisions. The user picks from the audit's recommendations.
4. Design system. A Design System artifact, built by hand, following the type's `from-code.md`
   first sync where it fits. Tokens come from the stage 3 decisions, not the repo, because the
   repo gets them only in stage 6. Fonts, the edited logo, real photos and tone of voice come
   from the repo. The provenance note says which is which. It holds a README brand book and
   bundles no components. After stage 8 merges, a re-sync confirms the system and the site
   match. Its first step
   reads the type's `format.md`. If that contradicts this plan, the user decides. The user
   sets it as the default design system.
5. Prototypes. Redesigns of the home page, the classes page, the booking form's look and the
   booking emails, made as Design artifacts, with rewritten copy. The user picks a direction
   and approves every changed line.
6. Build on `preview`. Commits in coherent steps: tokens and logo, sections, booking form,
   emails. Booking logic and the booking API stay untouched. Admin pages get the new tokens
   only. A one-line comment above the colour tokens in `app/globals.css` names the design
   system artifact and says to change both together. Unit tests that assert old copy or
   markup are updated in the same commit. About 17 test files do so today. Each new component file gets a test file, as the
   test-first hook requires. Before each push, `main` is merged into `preview` if it moved.
   Renovate PRs wait unless the user merges one.
7. Test. Playwright on this machine, with new tracked specs under `e2e/` that intercept both
   `POST /api/book-session` and `GET /api/availability`, and abort any other `/api/` call. No
   CI job runs them, so they run locally before each push. Screenshots at phone and desktop
   sizes. `e2e/accessibility-comprehensive.spec.ts`, the one CI runs, also runs locally before
   each stage 6 push. The rest of the e2e suite is not run locally. Three specs can reach
   real APIs: `network-failures.spec.ts` lets a booking through on purpose,
   `input-validation.spec.ts` can, and `admin-workflow.spec.ts` can change real bookings.
   Where the local API's database points is unchecked. Booking emails rendered to files and
   screenshotted. Lighthouse runs against the preview and is compared with the stage 2
   anchor. The user clicks through the preview
   without submitting, including the four admin pages. Then one test booking, as described
   under Test bookings.
8. Release. At least four weeks after stage 1 merges, so the baseline has data. The user may
   change that. The user approves the preview URL. A PR goes from `preview` to `main`. The user
   merges it.

### Test bookings

- Stages 1 and 7 each make one real booking on the preview. The user submits it during their
  click-through. It is named "TEST BOOKING, ignore", uses the user's own inbox, and takes a
  slot at least four months ahead. Stage 1 records its date and time here.
- Before stage 1's booking, the form is opened on the preview and the "Booking opened"
  request is looked for first. If the preview sends no event requests at all, the proof moves
  to production after merge.
- After each booking, the user cancels it on the admin bookings page and deletes its
  notification email from Emilia's inbox. Cancelling sends no email. The row stays as
  cancelled and counts in the dashboard stats.
- By the repo's last migration, cancelling frees the slot. Nobody has checked that the live
  database holds that rule. Stage 7's booking takes the exact slot stage 1's booking held, so
  success there proves it. A slot months ahead limits the harm if it does not.

### Decisions

- Design work lives in Claude artifacts. Local pages are for throwaway checks only.
- The design system is hand-built. `/design-sync` is not used.
- The logo stays. Its "Mums & Bubs approved workout" tagline is removed.
- The edited logo is the existing 960 pixel PNG with the tagline painted out and the wordmark
  re-centred. It prints sharp to about 8 cm across at 300 dpi. A vector file replaces it if
  one turns up.
- All text is open to rewriting, in the user's words. Facts stay as they are unless the user
  changes them: qualifications, prices, places, services and what sessions include. The user
  approves every changed line in the prototypes before the build.
- In the booking form, visible labels may change. Submitted values and the messages in
  `lib/schemas.ts` stay, because bookings store them and the API checks them. Five of the six
  goal options already show a label that differs from their value. The one service option
  submits the text it shows, so its label is fixed unless the user decides otherwise.
- The main goal is bookings. Each section is judged by whether it helps a first-time visitor
  decide to book.
- In scope: home page, classes page, booking form look, booking emails. Admin pages get
  tokens only.
- Analytics events ship to production before the redesign, to build a baseline.
- `source` values cover every booking button: desktop header, mobile menu, hero, about, how it
  works, final call to action, classes service cards, classes call to action. The redesign
  will change the sections, so `source` counts do not compare across it. The baseline is the
  totals: visits, opens, completions.
- Emilia is not told about the test bookings. The user cleans them up.
- No plugin is installed.
- The design system becomes the default. The user sets it.
- The token comment goes in `app/globals.css`. `CLAUDE.md` gets no new line.
- Standing permission: push to `preview` and docs branches, and open PRs to `main`. The user
  approves every preview URL and does every merge. Never merge. Never push to `main`.

### Constraints

- The spec's gates hold: WCAG 2.1 AA, Lighthouse accessibility at 95 or more, LCP under
  2.5 s, CLS under 0.1.
- `preview` shares the production database. A preview booking is a real booking.
- No stage adds a Prisma migration. A push to `preview` runs `migrate deploy` against
  production.
- The git hooks run lint, types, the critical Vitest tests, semgrep and a build. None runs
  Playwright. The pre-commit audit step always fails in this sandbox, per project memory. So
  each commit with code runs the other pre-commit steps and commitlint by hand, then commits
  with `--no-verify`, and says so. A docs-only commit skips the audit on its own, so stage 0
  needs no bypass. CI runs the audit. Pushes go through the pre-push hook. If it fails, the failure
  goes to the user and is not bypassed.
- CI runs the same seven jobs on a `preview` push and on a PR. Its only Playwright job runs
  `e2e/accessibility-comprehensive.spec.ts`, which finds the booking button by its name. A
  change to that name updates the spec in the same commit. `main` has no branch protection,
  so green CI is checked before each merge request to the user.
- The other e2e specs run in no CI job. The redesign keeps their test ids where it can but
  does not run or repair them.
- Claude has no image model. Designs use the real photos and the real logo.
- `preview` takes one feature at a time.
- Done means the gate is green and every test passes with none skipped.

### Done when

- The `CLAUDE.md` fix is merged.
- Both analytics events are proven on the preview. In production, each is confirmed when it
  first fires.
- The audit artifact is published and the user's brand decisions are recorded here.
- The Design System artifact exists and is the default.
- The redesign is merged by the user and live, with the gates passing.
- Both test bookings are cancelled and their emails deleted.
- `.scratch/logo-tagline/` is deleted once the edited logo is committed.

### Outside this task, for the user to weigh

- `POST /api/book-session/[id]/status` has no login check, and the middleware guards only
  `/api/admin`. The booking API returns the new booking's id to the browser, so any booker
  can change their own booking's status and trigger admin emails. Deleting the route is not
  enough: it holds the only check of the spec's terminal-status rule, which the admin PATCH
  route lacks, and integration tests cover it. Proposed as its own change, specified
  separately, ahead of this task.
- A separate database for `preview`, proposed as a backlog idea.
- `main` has no branch protection, so nothing enforces green CI before a merge.
- Eleven e2e specs run in no CI job.
- `e2e/security/rate-limiting.spec.ts:42` waits for a "Booking Confirmed!" toast the form
  never shows, so that check looks unable to pass.

# MoodOverMuscle

<!-- Baseline template. The project layer is this file, now/, BACKLOG.md and .claude/gate.sh.
     Everything else is global: ~/.claude/CLAUDE.md, the hooks in ~/.claude/hooks,
     /session-end, advisor. Every line here is paid in every session; keep it short. -->

## Commands
- Test: `pnpm run test`   Lint + types: `pnpm run lint && pnpm run type-check`   Build: `pnpm run build`
- While iterating, run only the tests that cover your change: `pnpm vitest run <file>`.
- `.claude/gate.sh` is the turn-end gate: file length, lint, types and the critical test
  subset. The global Stop hook runs it when the tree changed. A failure blocks turn-end once,
  and again after any change to the tree. The full pre-deploy gate (security, semgrep, build)
  is `pnpm run quality:gates`, run by husky and CI.

## How we work
- Verification-first for behavior changes: write the failing test, watch it fail, then
  implement. A Playwright or screenshot check is a fine oracle where a unit test is not.
- Report failures honestly. Never silently retry, work around, or change tests or gates to
  force a pass. Fix the root cause.
- Non-trivial change (several files, unfamiliar code, or the diff takes more than a sentence):
  run `/code-review` on the diff before committing. Act on findings that affect
  correctness or the stated requirement, not style.
- Done means the gate is green, all tests passing and none skipped, with evidence shown.

## The business
- `~/Projects/moodovermuscle-business/` is the other half of this project. Read, edit and message across the two
  folders without asking, `.env` files aside, and follow the `CLAUDE.md` of the folder you edit.
- Before you change what visitors are told, offered or asked, check it against `compliance/README.md` and
  "Client scope" in `CLAUDE.md` there. Where the two differ, that folder is right.
- This repo is public. It names nobody but Emilia, and her insurance, legal and money matters stay over there.

## State
- If another session was already open in the main folder when yours started, edit tracked files other than
  `BACKLOG.md` only in a worktree: call EnterWorktree with your task's name before the first edit, then run
  `pnpm install` there. When the task is done, close it by the worktree steps in
  `~/.claude/skills/session-end/SKILL.md`, without asking. You may push the task's branch
  to open its pull request.
- `now/` holds one note per task in flight, `now/<task>.md`: a title, one line each for Goal, Done when
  and Next, then the working notes. The start hook lists them. When no task was given, take the top
  `BACKLOG.md` entry with no note: write its note, start. The entry stays until the task closes, then goes
  with the note and every artefact of the task. What is still open returns as an entry, or is proposed as one.
- `BACKLOG.md` has three lists. Queue: ordered by the human, entries human-approved, each with
  a done-condition; a settled entry is deleted. Ideas: one line each, added on the human's word.
  Not doing: one line each with the reason, so it is not raised again.
- Open Renovate PRs are printed at session start. Merge one into `preview` when its CI is green
  and every version it changes was published 14 or more days ago. A major also needs its
  release notes read: merge only when no breaking change touches code we use. Otherwise leave it
  open with a comment saying why.
- Commit messages state why; the diff is the what. One commit per coherent change. Conventional
  commits (commitlint). Branching: `main` is prod (auto-deploys moodovermuscle.com.au; PR plus
  green CI only). `preview` is staging (direct commits; one feature at a time). Flow: commit on
  `preview`, approve the preview URL, PR `preview` to `main`. Tooling and docs may PR straight
  to `main`. Do not push unless asked.
- Processes this session started (dev server, tunnels, browser tabs) are stopped at session end.

## Where to look
| Question | Location |
|---|---|
| What is this, for a human? | `README.md` |
| Requirements | `.docs/spec.md` |
| Schema, APIs, security, module layout and deeper design | `.docs/architecture.md` |
| The real-time availability API | `app/api/availability/README.md` |
| GitHub issue templates | `.github/ISSUE_TEMPLATE/bug_report.md`, `.github/ISSUE_TEMPLATE/feature_request.md` |

## Conventions
- Strict TS, no `any` (ESLint-enforced). Server components by default (App Router); Prisma with
  explicit `include`; Zod schemas in `lib/schemas.ts`; JWT in `lib/auth/`; tests in `__tests__/`
  mirroring source.

## Deploy and verification access (this environment)
Agents here can drive the whole deploy and verify loop. Use it to check the real preview and
prod, not just localhost:
- GitHub: `gh` CLI, admin on `etrusk/moodovermuscle` (scopes include `repo`, `workflow`,
  `admin:repo_hook`): read and trigger Actions, read CI logs, manage PRs, issues and comments,
  read `deployment_status`.
- Vercel: `vercel` CLI (deploy, `inspect`, `logs`, `env ls`, rollback). The repo is not linked
  locally; link it or pass `--project` and `--scope`. Deploys to moodovermuscle.com.au. The
  invocation quirk and the token are in user memory.
- Claude-in-Chrome: interactive browser automation (navigate, click, screenshot, read console
  and network) against any preview or prod URL. Local and interactive only; a person kicks it
  off. It is not an unattended CI gate.
Verified 2026-07-12.

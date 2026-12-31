# Three pins, so the CI audit passes
Goal: the CI audit passes again.
Done when: the CI audit passes on PR 65.
Next: make the edits below on this branch, run `pnpm install`, and push once the user agrees.

In `overrides` in `pnpm-workspace.yaml`:
- Add `'cross-spawn@>=7.0.0 <7.1.1': '7.1.2'` for GHSA-w3gc-668g-rf8f.
- Replace the `mysql2` line with `'mysql2@<3.25.0': '3.25.0'` for GHSA-f763-mv98-7rv9, published on 2026-12-21.
- Add `'sql-escaper@^1.10.0': '1.10.5'`. The new `mysql2` needs it, and 1.10.6 is from 2026-12-24.

npm published the first two on 2026-11-29 and the third on 2026-12-12, so all are past the 14-day rule.
Tested on 2026-12-31 in a throwaway copy: the production audit finds two faults today and none with the
three pins. Renovate's lock file update, PR 62, fixes only `cross-spawn`. When the audit passes, close
issue 68 and delete this note.

# The cross-spawn security fix, due since 2026-12-13
Goal: the CI audit passes again.
Done when: the CI audit passes.
Next: add the override below and run `pnpm install`.

Add the override `'cross-spawn@>=7.0.0 <7.1.1': '7.1.2'` to `pnpm-workspace.yaml` and run
`pnpm install`, so the lockfile follows. It clears the CI audit failure from
GHSA-w3gc-668g-rf8f. 7.1.2 was published on 2026-11-29, so it is past the 14-day rule, and npm
still had it on 2026-12-24. Done when the CI audit passes. Then delete this note.

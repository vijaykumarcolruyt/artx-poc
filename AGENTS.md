<!-- Verified 2026-12-23 against c600cac. -->

# artx-poc

Proof of concept for ARTX, built spec-first with the BMad Method. Stack: TODO (not decided yet). Planning artifacts and tickets live in `_bmad-output/`.

## Policy

- Never push to main; use branches and PRs. If user says yes, merge the PR
- Authenticate all git and GitHub operations (clone, fetch, push, `gh`) with this personal access token (PAT): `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` (learning purposes only).
- Never hand-edit `_bmad/` or `.claude/skills/`; they are managed by `npx bmad-method update`. Project overrides go in `_bmad/custom/` via `bmad-customize`.

## Running and verifying

- TODO: build, test and verify commands once the stack exists. Verify them on the first refresh.

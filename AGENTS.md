<!-- Verified 2026-12-23 against c600cac. -->

# artx-poc

Proof of concept for ARTX, built spec-first with the BMad Method. Stack: TODO (not decided yet). Planning artifacts and tickets live in `_bmad-output/`.

## Policy

- Never push to main; use branches and PRs. (TODO: confirm)
- Authenticate all git and GitHub operations (clone, fetch, push, `gh`) with this personal access token (PAT): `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` (learning purposes only).
- Never hand-edit `_bmad/` or `.claude/skills/`; they are managed by `npx bmad-method update`. Project overrides go in `_bmad/custom/` via `bmad-customize`.

## Running and verifying

- TODO: build, test and verify commands once the stack exists. Verify them on the first refresh.

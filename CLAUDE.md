# CLAUDE.md

A Claude Code skill that trains a human user's critical thinking. The product is
the Markdown itself: `SKILL.md`, `modes/`, and `shared/` are prompt files that
program model behavior at runtime, so editing their prose is a behavior change,
not a docs change. Conventional code is `web/`, the static Web Casebook and its
Daily API (see `web/README.md`), and `scripts/`: linters, builds, and the
thin `passport_checkpoint.sh` entry point and Node.js-stdlib worker used by the
local Claude Code runtime.

## Commands

`.github/workflows/checks.yml` is the full check suite: the linters and tests in
`scripts/`, the Node checks and browser smoke for `web/`, and both builds.
A single test: `python3 -m pytest scripts/test_lints_mutation.py -q -k <name>`

Behavioral gate probes: `scripts/gate_probe_harness.sh [--model M]` runs a few
single-turn probes in fresh `claude -p` sessions. It is advisory, spends real
tokens, and its grep can only prove FAIL, never PASS — the full manual protocol
is `docs/GATE-checklist.md`.

Contributors run the lints under bare `python3`, which may be 3.9 (see PR #7):
no PEP 604 `X | Y` annotations, use `typing.Optional` / `typing.Union`. CI runs
the Python lints and tests on both 3.9 and 3.12.

## Architecture

**Runtime layout.** Every session loads the stance-neutral floor first —
`shared/redlines.md`, `shared/scaffolding.md`, `shared/structures.md` — then
`SKILL.md` routes to exactly one mode file. `modes/expedition.md` runs only from
verified packs. User progress lives in a local passport at
`~/.ct-gym/` (spec: `passport/SCHEMA.md`); every local checkpoint and deletion goes through
`scripts/passport_checkpoint.sh` so concurrent sessions serialize their writes.
Where `docs/ARCHITECTURE.md` and a runtime file disagree, the runtime file wins.

**Three build targets, one source of truth.** The repo runs directly as the
Claude Code skill. `build_claude_ai_zip.sh` copies the canonical runtime files
and then applies **whole-file overlays** from `platforms/claude-ai/`; the delta
is storage, because claude.ai has no local filesystem. `build_portable.sh`
concatenates drill, scene, and detective into a single file, with sed rewrites
of filesystem/router language. `dist/` is generated output — never hand-edit it.

**The overlay sync rule.** Editing a canonical file that has a
`platforms/claude-ai/` counterpart means reviewing/updating that overlay in the
same commit. `check_verbatim_blocks.py` enforces the strictest cases.

**The invariant system.** `check_invariants.py` asserts the literal presence of
load-bearing sentences, and the absence of forbidden phrases, in carrier files
and their overlays:

- Rewording a rule sentence in `shared/` or `modes/` fails CI even if the
  meaning is preserved. Either keep the sentence or update the table entry and
  every overlay copy together.
- A new invariant needs a matching mutation in `scripts/test_lints_mutation.py`,
  which proves that the lints can actually fail.
- Lint green is presence-only. Behavior changes to `modes/` or `shared/` need
  the manual probes in `docs/GATE-checklist.md` before release.

**Redlines win.** The redlines in `shared/redlines.md` bind every mode; when any
instruction conflicts with a redline, the redline wins. Detective adds a
mode-local "generation silence" rule: the case's answer key must never reach the
visible chat (Gate 9F).

**Expedition packs.** A pack is any `expeditions/*.md` declaring a `pack_id`;
author against `expeditions/PACK-SCHEMA.md`. The schema lint checks shape only —
verifying pack content against its cited sources is a human authoring duty.
`expeditions/ROADMAP.md` is planning and stays out of builds.

## Releases

Pushing a `v*` tag runs `release.yml`: the full check suite, which builds both
artifacts once, then the release-only gates, then a GitHub Release with those
exact bytes.

A version bump touches the `CHANGELOG.md` entry, the README version badge,
`## What's new in vX.Y.Z` and `**Last Updated:**` stamp (within 7 days at tag
time), the `# Architecture (vX.Y.Z)` header, and both `.claude-plugin/*.json`
manifests. `python3 scripts/check_version_consistency.py --release --tag vX.Y.Z`
fails on any drift.

Fetch and sync with the remote before starting release work.

## Conventions

- License is CC BY-NC 4.0 for everything, including `scripts/`. Do not add
  per-file license headers.
- `.local-plans/` and `.context/` are gitignored and machine-local — they do not
  follow the repo across machines.
- Runtime Markdown is written in a deliberate, honest register — match the
  surrounding wrapping and voice; it is load-bearing, not filler.

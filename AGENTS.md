# Diorama Journey

Agent skill turning an outline into a narrated miniature-3D journey (Remotion 4 + Three.js) plus slides.
Docs: [README](README.md) · [SKILL](SKILL.md) · [Production](references/production.md) · [Deliverables](references/deliverables.md) · [Story & Art](references/story-and-art.md) · [Validation](docs/validation.md) · [Retrospective](Retrospective.md)

## Commands & Pitfalls

- Root: `python3 scripts/doctor.py`, `python3 scripts/create_project.py <name> --output ./productions`, `python3 -m unittest discover -s tests`.
- Starter (`assets/starter/`): `npm run dev` (`:7410`, `--strictPort`), `npm run studio` (`:7411`), `python3 -m unittest discover -s tests -p 'test_*.py'`.
- `npm run render` (video + slides + clips) is heavy — never run as a routine gate; `npm run verify` checks rendered media, frames, and slides.

## Invariants

- Never render or mutate the installed skill tree; run `create_project.py` into a fresh `productions/<name>/<timestamp>/` copy (never overwrite).
- Keep `SKILL.md` `metadata.version`, `assets/starter/package.json`, and `scripts/create_project.py` (`skillVersion`) in sync.
- Never invent measured outcomes in scene `evidence`; fictional examples may leave `evidence` empty.
- Derive all motion from frame numbers; unseeded randomness, wall-clock animation, or shrinking `ThreeCanvas` breaks seeking and export.
- Pass identical `inputProps` into composition selection and rendering; clean covers and slides must set `captions: false`.
- Keep API/speech keys, private source material, and production archives out of git; the skill has no dependency on a personal workspace or service.
- Keep `assets/starter/package-lock.json` registry-portable with public registry URLs; verify overrides with `npm ls` and OSV, not manifest edits alone.
- Release `.zip` publishing is `manual` ([Validation](docs/validation.md)); Pages deploys via [pipeline.yml](.github/workflows/pipeline.yml) (`D1`–`D5`).

## Quality Exceptions

Follows `system1-quality` ([quality-slots.yml](.github/workflows/quality-slots.yml)); no local Git hooks installed (run root and `assets/starter` checks manually).

- `L2 Runtime`, `L3 Integration`, `P1 Package`: `N/A` (static skill/starter repo, no API or npm publish).

## Skills

- `diorama-journey` ([SKILL.md](SKILL.md)): shipped root agent skill; keep synced with `scripts/`, `references/`, and `assets/starter/` changes.

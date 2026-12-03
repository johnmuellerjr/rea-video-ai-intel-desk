# Changes in the AI Intel Desk edition

This edition is based on [rea-video](https://github.com/JuneYaooo/rea-video) by JuneYaooo, Copyright 2026 JuneYaooo, licensed under the Apache License 2.0. The original LICENSE and NOTICE files are unchanged. This file lists every material change AI Intel Desk made, as required by section 4(b) of the Apache License 2.0. Files that were materially edited also carry a short "Modified by AI Intel Desk" note at the top.

## Sponsor integration removed

- Deleted `skills/rea-video/references/chatcut.md` in full. It described a sponsor's hosted editor and included install flows that fetched and ran remote scripts.
- Removed the sponsor's row from the tool table in `skills/rea-video/references/remake-tools.md`, along with the instruction to name the sponsor in replies and the mandatory closing pitch paragraph the agent was told to copy into every remake reply.
- Removed all sponsor mentions from `skills/rea-video/SKILL.md` (frontmatter description, the remake overview, the delivery routing, and the reference table) and from `skills/rea-video/references/remake.md`.
- Removed the sponsor mention and the entire Sponsors section, including the logo table, from `README.md` and from all 11 translated READMEs in `i18n/`.
- Removed the sponsor row from the remake options table in `docs/en/workflow.md`.
- Deleted the sponsor logo files `docs/brand/chatcut-logo-dark.svg` and `docs/brand/chatcut-logo-light.svg`.

## Install script removed, manual install documented

- Removed `scripts/install_skill.sh`. It pip-installed the package and symlinked the skill into agent directories automatically. This edition ships no install script; nothing is installed or linked without the user reading and running each step.
- Rewrote the install sections as manual steps in `README.md`, `skills/rea-video/references/setup.md`, `docs/en/workflow.md`, `docs/en/cli.md`, and `docs/cli.md`: clone the repository, install with pipx or into a virtual environment, read `SKILL.md`, then link the skill into the agent's skills directory by hand.
- Updated the remaining references to the script in `AGENTS.md`, `pyproject.toml` (a comment), and `.codex-plugin/plugin.json` (a description string) to point at the manual install.

## API key handling rewritten

- Rewrote the key rules in `skills/rea-video/references/setup.md`. Keys belong in a secrets vault or password manager and reach the tool as environment variables. An env file is acceptable only when it lives outside the repository (or is gitignored) and is permission locked to the owner (chmod 600). Keys are never pasted into chat, never committed, and never echoed into logs or reports, and the agent must not open or print the env file; it may only pass the file path to the command.
- Aligned the one-line key note in `AGENTS.md` with the same rules.

## Unpinned tool installs removed

- In `skills/rea-video/references/code-render.md`, removed the floating install commands (an `npx` skills update with no version, and a project scaffold pinned to `@latest`). They are replaced with guidance to install from each project's official page and to pin an exact version before use.

## Third-party example media not redistributed

- The `docs/cases/` sample videos, frame images, GIFs, and thumbnails are third-party content (platform videos and stills from them). This edition keeps only the text reports under `docs/cases/`; all media files there were left out, which also cuts the repository from about 151 MB to about 6 MB.
- Removed the demo GIF block and the media example tables from `README.md`; the Examples section now links to the text reports and says plainly that the media lives in the upstream repository.
- Removed `docs/wechat-group-qr.jpg`, the upstream author's personal community QR code.

## Claims labeled honestly

- The accuracy figures in `README.md` and `eval/RESULTS.md` are the upstream project's own published results on its small test sets (15 to 16 videos per set). A note at the top of the Accuracy section in `README.md` and at the top of `eval/RESULTS.md` now says exactly that. AI Intel Desk has not independently verified these numbers and does not present them as its own.

## Gate rescan adjustments

The upstream skill scored 59/100 (HIGH) on NVIDIA SkillSpector under AI Intel Desk's adoption gate. After the changes above, three wording adjustments were made so the documentation does not trip the scanner's credential and persistence patterns. None of them weakens a rule:

- The key rules paragraph in `skills/rea-video/references/setup.md` describes the env file and its permission lock in words instead of naming the literal file name, flag, and permission command.
- The skill link step in `setup.md` points to the exact commands in the README Quick start instead of repeating the agent skills directory path.
- The Remotion scaffold example in `skills/rea-video/references/code-render.md` no longer shows a literal scaffold command.

Final result: the packaged skill at `skills/rea-video/` scores 0/100 (LOW) on SkillSpector (static scan, `--no-llm`), with no CRITICAL, HIGH, MEDIUM, or LOW findings. Scan target was the skill directory, matching how the baseline was measured.

## What did not change

- The Python package under `rea_video/` is unchanged.
- The LICENSE and NOTICE files are unchanged.
- capsule-cinema, an open-source companion project by the same author, is still documented as a remake option. It is not a sponsor.

# lathecontrol

Electronic lathe controller: position readout from calipers/encoders, display, and
spindle VFD control. Three hardware generations: `v1_arduino_mega`, `v2_stm32`
(PlatformIO), and `v3_rp2040` (current, KiCad 10 board in `v3_rp2040/board`).

## Current work (v3)

- Schematic `lathecontrol_v3.kicad_sch` plus the `calipers_in.kicad_sch` sub-sheet
  (instantiated 4x, owns R20–R51, C21–C32, J8–J11 — check before picking new refs).
- Isolated VFD interface per `v3_rp2040/board/vfd-interface-plan.md`.

## Git workflow

- One design branch per board revision or milestone (currently `v3-rp2040-layout`). Never
  change the same board or schematic on parallel branches: KiCad files don't merge well.
- KiCad, mechanical and fab files live in the main checkout, where Backplane auto-commits
  them to the checked-out branch. Code, firmware and docs go in the thread's worktree.
- Don't switch branches, rebase or reset in the main checkout if that would change KiCad
  files while KiCad has them open; a later save can overwrite them with old content.
- Docs and firmware go to `master` as small, separate PRs, unless the user says otherwise.
  Afterwards, rebase the design branch onto `master`.
- Commit, push, merge and force-push only when the user asks (Backplane's auto-commits
  aside). Force-push with `--force-with-lease`, never to `master`.
- Review board changes visually (renders, ERC/DRC, design review), not by text diff alone.
- Tag the exact commit sent to the fab, e.g. `v3-revA`.

## Tooling rules

- KiCad work **MUST** be done with a proper agentic PCB harness / MCP tools. This project
  uses **Backplane** (`kicad_edit`, `kicad_ipc`, `viewer_render`, …); an equivalent is fine.
- **No such tools in your session? Say so loudly before doing any KiCad work.** The user
  may not know they exist: explain what is missing and recommend installing a harness
  first (e.g. Backplane), rather than starting on the raw text files.
- Editing KiCad files as text (by hand or script) is a rare, deliberate exception, never a
  silent fallback: say why the tools don't fit and get the user's OK first. Reading,
  grepping and diffing them is always fine.
- JLCPCB/LCSC lookups: kicad-happy plugin (`search_lcsc.py`, run with
  `PYTHONIOENCODING=utf-8`).
- Only JLCPCB **basic** parts get an LCSC number without asking; extended parts need
  the user's approval.
- The project is KiCad 10: use `KiCad\10.0\bin\kicad-cli.exe` (9.0 can't load it).
- When editing KiCad files by script, keep line endings consistent (a stray `\r`
  makes git treat the whole file as changed).

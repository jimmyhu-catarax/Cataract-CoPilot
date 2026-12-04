# CLAUDE.md — rules for this repository

Cataract-CoPilot: local analysis of cataract surgery video, for residents, fellows and new attendings
learning and refining the operation: trim a raw recording to the case, time each phase, say what went
well and what could go better, and follow a surgeon's figures across cases over their training. Started
1 December 2026 from Jimmy's request (`docs/KICKOFF.md`), carrying over the methods of his squash
project (`D:\Squash Video Analysis with Claude`, a read-only reference here).

## Patient data: before anything else

Surgical recordings are patient records. They can carry identifiers: names, dates of birth, record
numbers or dates burned into the frame by the recorder or the phaco machine's overlay; voices in the
operating room; the file names themselves.

- Footage never enters git, never leaves this machine, and is never shown to an outside AI or service.
  It lives outside the repository, in folders Jimmy names; `.gitignore` refuses video, audio and images.
- **This repository is public** (Apache-2.0): everything pushed is published, for good. Nothing derived
  from a case enters it: no labels, per-case times, case IDs, dates, thumbnails or figures. They live
  outside the repository, where Jimmy decides (D4).
- **Claude reading a frame sends it to Anthropic.** No frame, contact sheet, file listing, file name or
  metadata of a patient recording is read by Claude until Jimmy has decided what may be, written down in
  `docs/DECISIONS.md` (decision D1 in `docs/KICKOFF.md`). Being told where the footage is does not permit
  listing it. Until then Claude works on code, synthetic test video and published datasets.
- Case IDs, not names. The map from a file to its case ID stays in a local file that Claude never opens,
  as the squash project's `*.source.json` (`*.private.*` is gitignored for it).
- Derived copies carry no sound unless Jimmy asks: speech in the operating room can name the patient.
- Hosting anything for other surgeons (the platform idea) waits on Jimmy's privacy and institutional
  decisions (D5); nothing here assumes them answered.

## What the project computes (definitions are Jimmy's; changes go in `docs/DECISIONS.md`)

- **The case** starts when the speculum goes in (or, where that is not recorded, at the first incision)
  and ends when the speculum comes out. Trimming cuts a recording to it, with a margin Jimmy picks.
- **Phases**: one scheme, settled with Jimmy before labelling (candidates in `docs/KICKOFF.md`). His
  labels by eye are the ground truth every detector is scored against, on cases it was not tuned on.
- Every figure carries its source: *measured* (labelled by eye, or counted exactly), *detected* (a model's
  output), *estimated* (derived from either). The tag names the source, not a confidence.
- A number shown to a surgeon is right or says what it is. A figure across cases counts only what each
  case measured, and says how many cases it holds.

## Carried over from the squash project (`docs/KICKOFF.md` has the table, with paths)

- One pipeline per job, never forked copies. A check that cannot fail is a label: make each fail once.
  The recurring bug is a plausible label attached to the wrong thing: check the artefact from outside.
- Record a withdrawn claim beside the claim. An outside AI's answer, and Claude's memory of a paper, is
  unverified until every PMID and DOI resolves.
- Trims copy the source's own packets at keyframes and check every frame against the original; a derived
  copy is never bigger than its source. Nothing is deleted without Jimmy's word: the Recycle Bin on D: is
  too small for footage, so a deletion there is permanent.
- Copy code from the squash repository rather than importing across repositories, and say where it came
  from in the commit message. Copied code is published under Apache-2.0, so Jimmy decides file by file
  before anything is copied.

## Working rules

1. Read before editing; verify symbols. No planning files unless asked.
2. Never bypass or weaken a check: no `--no-verify`, no suppression without a reason on the line.
3. Commits and pushes only at Jimmy's word; messages are prose about why, made with `git commit -F`.
4. Replies are short: where we are, decisions, next steps, and what was not run.
5. Once there is code: `docs/RESULTS.md` (measurements and withdrawals), `docs/ROADMAP.md`, and the logs in
   `docs/logs/` (WORKLOG, SESSIONS, PROMPTS, SESSION_SUMMARY), as in the squash project.

## Environment

Windows 11 on Jimmy's desktop (Ryzen 7 5800X, 64 GB, an NVIDIA GPU; the squash project's `docs/SETUP.md`
has the CUDA build of torch it uses). Paths contain spaces: quote them. The index is LF and the working
tree CRLF (`core.autocrlf`). `origin` is `github.com/jimmyhu-catarax/Cataract-CoPilot`, **public**,
Apache-2.0, one branch, `main`. It replaced the private `Cataract-Surgery-Video-Analysis` on
1 December 2026.

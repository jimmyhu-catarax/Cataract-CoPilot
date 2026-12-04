# Kickoff: what Jimmy asked for, and how to start

## What he asked for (1 December 2026)

Jimmy, a cataract surgeon, asked for a project applying his squash project's tools to cataract surgery:
trim a raw recording to the case (speculum in, or first incision, to speculum out), time each phase, and
give coaching notes, for residents learning the operation and fellows and new attendings refining it.
Figures kept across many cases measure progress through training; later, perhaps, a platform where
surgeons upload their own videos. His own recordings stay on his machine and are not described here.

(Shortened for this public repository at Jimmy's word, 3 December 2026. His request in his own words is
kept outside it.)

## The first session

1. Read `CLAUDE.md` (its *Patient data* section first) and this file. Then, read-only, the squash
   project's `CLAUDE.md`, the headings of its `docs/RESULTS.md`, and only the files in the table below
   that the next step needs.
2. Ask Jimmy D1 to D3 below in one short message; they block any work on his footage.
3. Meanwhile, the literature: search PubMed and the datasets' own pages, and write `docs/RESEARCH.md`
   with only what resolves (PMID or DOI opened), what each work measured, on what data, and how well.
   The leads at the end of this file are from memory and unverified.
4. Propose the skeleton before building it: a Python package whose core stays numpy/scipy-only (as the
   squash project's `court`, `events` and `evaluate` do), tests on synthetic video only, and the squash
   project's habits (gates, logs, the guard hook; copying the hook is Jimmy's call, it is protected
   config there).
5. The first slice, once D1 to D3 are answered: on three to five de-identified cases, Jimmy labels the
   case's start and end and every phase by eye; time per phase from his labels (*measured*); a one-page
   case summary; the trim. Detectors come after there are labels to score them against.

## Decisions for Jimmy

- **D1. What a Claude session may see** of a recording: nothing, de-identified frames only (overlay
  masked, sound stripped, renamed to a case ID), or more; and what his recorders and phaco machine burn
  into the frame. Recorded in `docs/DECISIONS.md` before any frame is read.
- **D2. The footage**: where it lives, roughly how many cases and hours, which microscopes, cameras and
  recorders, which file formats, and how the cases group (by period, technique, complexity). Answers
  that describe his recordings are kept outside this repository (D4).
- **D3. The phases and the case's limits**: one scheme (a published one or his own), the start and end
  rule (speculum in and out, or first incision), and how variations (trypan blue, iris hooks or a pupil
  ring, capsular tension ring, femtosecond laser, manual small-incision) and complications (posterior
  capsule rupture, vitreous loss and vitrectomy, a dropped nucleus, zonular dialysis, iris prolapse) are
  labelled.
- **D4. Outputs**: where derived copies and figures live, outside the repository.
- **D5. Later**: whether anything is ever hosted for other surgeons (privacy, consent, institutional
  review), and for whom.

## Carried over from the squash project

| What | There (`D:\Squash Video Analysis with Claude`) | Here |
|---|---|---|
| Trim to the play: a cut map, the source's packets copied at keyframes, every frame checked | `squash/trim.py`, `squash/ingest.py`; `docs/RESULTS.md`, *Trims that copy the original's frames* | trim to the case |
| Spans from a per-frame signal with hysteresis, one pipeline | `squash/events.py` (`find_rally_spans`); its `CLAUDE.md` traps 4, 5 and 14 | phase spans |
| Boundaries scored against hand labels, on held-out recordings | `tools/score_boundaries.py`, `squash/evaluate.py` | case and phase boundaries |
| By-eye labelling and review in a local web page; label definitions in one file | `squash/labelserver.py`, `webui/` (`src/labelGuide.ts`), `squash/worksheet.py` | the phase labeller |
| Contact sheets for reading video by eye | `tools/contact_sheet.py`, `tools/frames.py` | audits of labels (after D1) |
| A small detector trained on pseudo-labels, blind-tested on by-eye marks | `squash/ballnet.py`, `tools/ballnet_train.py`, `tools/by_eye_bench.py` | instruments and their tips |
| Pixels to metres by a fitted model, correct by round trip | `squash/calibrate.py`, `squash/geometry.py`; its trap 8 | pixels to millimetres by the limbus |
| Movement with its smoothing window stated | `squash/movement.py` | instrument path, idle time, eye stability |
| A video with overlays and summary cards, checked frame by frame | `tools/social_clip.py`, `squash/export.py`, `squash/report.py` | the case video and its summary |
| A gate against stale figures; hooks on Claude's tool calls | `tools/check_consistency.py`, `.claude/hooks/guard.js` | the same, once there are figures |

## Domain notes (from memory: check them with Jimmy and the literature)

- A routine phacoemulsification runs, roughly: speculum and draping; main and side-port incisions;
  viscoelastic in; capsulorhexis; hydrodissection; phacoemulsification of the nucleus; irrigation and
  aspiration of the cortex; capsule polishing; lens implantation; viscoelastic removal; wound hydration
  and intracameral or topical antibiotics; speculum out. Published schemes split or merge these
  differently.
- Measures a surgeon could use, each with its source tag: time per phase and the case's total (from
  labels: *measured*); time between phases; returns to an earlier phase; instrument entries; how still and
  centred the eye is kept; the microscope's zoom and centring; instrument path per phase (with its
  smoothing window); the phaco machine's own figures (ultrasound time, cumulative dissipated energy) when
  its overlay shows them, read only after D1.
- Rubrics used to assess residents (ICO-OSCAR for phacoemulsification, OSACSS): link a measure to a
  rubric item only with Jimmy.

## Prior work: leads, unverified

- Cataract-101 (Schoeffmann and others, 2018): about a hundred videos with phase labels.
- The CATARACTS challenge (Al Hajj and others, *Medical Image Analysis*, 2019): instrument presence.
- CaDIS (Grammatikopoulou and others, 2021): segmentation of CATARACTS frames.
- Cataract-1K (Ghamsarian and others, 2024): about a thousand videos, phases and segmentation.
- Yu and others, *JAMA Network Open*, 2019: automated phase identification in cataract surgery videos.
- Surgical phase recognition in general: Cholec80 and EndoNet (Twinanda and others, 2017), MS-TCN (Farha
  and Gall, 2019), TeCNO (Czempiel and others, 2020).

Check each dataset's licence before using it. A public dataset benchmarks a method; on Jimmy's footage,
his labels are the ground truth.

## The platform, later

Upload raw footage; trim it to the case; find the phases; give times, notes and annotations; keep each
surgeon's history across their training. The squash project ran on one machine first; so does this, until
D5 is answered.

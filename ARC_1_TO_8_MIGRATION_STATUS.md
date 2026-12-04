# Arc 1–8 Migration Status

Last audited: 2026-12-04
Repository: https://github.com/DaoistbNACWV/danmachi-retelling-wiki
Branch: main

## Purpose

Track the transfer of the actual *DanMachi: Retelling of the Legend* source material into this repository. This file distinguishes confirmed source material from content that has not yet been copied. A Project URL is not treated as a manuscript export.

## Confirmed manuscript sources in ChatGPT Library

Two substantial PDF manuscripts were found in the Library:

1. `Chapter One- That Changes Everything (1).pdf` — 681 pages; the cross-reference identifies it as containing Chapters 1–40.
2. `Forty one  (1).pdf` — 586 pages; the cross-reference identifies it as containing Chapters 41–61.

The corresponding cross-reference has been copied into `06_MANUSCRIPT_CROSS_REFERENCE.md`.

**Status update (2026-11-09):** Both original PDFs have now been committed to the repository root: `Chapter One- That Changes Everything (1).pdf` and `Forty one .pdf`. Their extracted text includes chat/revision artifacts, assistant status messages, and promotional footers. Preserve the original PDFs unchanged as source archives; clean narrative chapter files should be produced only after chapter-by-chapter validation. Do not silently delete or rewrite author-approved prose during cleanup.

## Author-confirmed chapter finalization — 2026-12-04

The author confirms that all posted chapter files listed in [Manuscript/FINALIZATION-REGISTER.md](Manuscript/FINALIZATION-REGISTER.md) are **[FINALIZED / LOCKED]**. This supersedes older draft-status labels for those exact files, including the Arc 8 and JJK crossover manuscripts. The two original PDFs remain finalized source archives. Finalization does not mean all chapters have been migrated into individual Markdown files; preserve the documented gaps and source-boundary questions. No manuscript prose was changed.

## Arc-by-arc status

| Arc | Project title | Current evidence | Migration status |
|---|---|---|---|
| 1 | New Beginning | Chapters 1–10 cover the opening foundation; exact Arc 1/2 split is not established by the cross-reference. The revised Chapter 3 passage is present under `Drafts/` and is finalized per the author's 2026-12-04 confirmation. | Source found; arc boundary and chapter files not yet migrated. |
| 2 | The Preparation | Arc 2 portable continuity handoff exists in the Library; opening manuscript material overlaps the Chapters 1–10 range. | Handoff found; exact chapter boundary and prose migration pending. |
| 3 | The Labyrinth City | Chapters 11–16 are explicitly identified as the Orario arrival / Labyrinth City sequence. | Chapter range identified; prose not yet migrated. |
| 4 | New Home | Later development begins in Chapters 17–40; exact Arc 4 boundary is not documented in the current cross-reference. | Source range exists; boundary needs verification. |
| 5 | Spectre | Arc 5 title is confirmed in a later handoff, but its detailed save was not found in the current source set. | Continuity gap; do not reconstruct from guesswork. |
| 6 | Point of Divergence | Chapter 39 is explicitly marked with the Arc 6 label in the first PDF; Chapter 40 follows as “The Camp.” | Partial boundary evidence; verify transition and full arc contents. |
| 7 | Rolling the Dice | Chapters 41–61 are in the second PDF; Chapter 46 “Arson” is the documented Arc 7 checkpoint. | Manuscript source found; chapter files not yet migrated. |
| 8 | Crescendo | Arc 8 chapter files currently posted in the repository are finalized per the 2026-12-04 author confirmation. See the finalization register for exact paths. Chapter 71's historical and active copies are both preserved. | Partially present as individual files; finalization is confirmed, but full chapter-by-chapter migration remains incomplete. |

## Known editorial issues to preserve during migration

- Chapter Thirty-Two was not found in the extracted heading structure.
- Two different chapters are numbered Thirty-Three: “Vacation” and “Limits — I.” Do not auto-renumber.
- Chapter Fifty-Nine uses a different heading format.
- Chapters 1–61 are represented by the two Library PDFs, but their existence does not prove every arc-specific finalized version or every later chapter is present.
- Arc 8 currently has a Chapter 71 duplicate in `Manuscript/` and `Arc 8 - Crescendo/`; their Git blob SHA was identical at the time of audit.
- Chapter 70 “New Girlfriend” currently resides in `Manuscript/`, consistent with the standing rule that new chapters from Chapter 71 onward are saved in `Manuscript/` (Chapter 70 is an existing exception).
- Chapter 76 “Relief” was added to `Manuscript/` on 2026-11-13 and is now confirmed **[FINALIZED / LOCKED]** by the author on 2026-12-04. Its continuity notes flag the two-Filvis identity/record issue and the proposed Guild registration ruling for author review.
- Chapter 77 “The Opposite of Despair” was added to `Manuscript/` on 2026-11-13 and is now confirmed **[FINALIZED / LOCKED]** by the author on 2026-12-04. It continues Chapter 76's proposed Guild/Familia events and records a first Hestia blessing plus draft-only Falna, skill, spell, and manifestation details. Its file lacks a top-of-file draft banner; the commit message identifies it as a draft. Do not promote these details to canon before author approval.
- Chapter 78 “The Fool” was added to `Manuscript/` on 2026-11-14 and is now confirmed **[FINALIZED / LOCKED]** by the author on 2026-12-04. It depicts Bell and Ein visiting Uranus, Bell restoring Fels, Fels remembering the identity Senku Ishigami and his Medusa-petrification cure objective, and the AU Seventieth-Floor Retreat. Keep the chapter's restoration mechanics and historical details open where unspecified.
- `Drafts/Arc 1 - New Beginning/Chapter 003 - The Origin.md` is a revised passage now confirmed **[FINALIZED / LOCKED]** by the author on 2026-12-04. Its revision note says Bell does not physically age, grow, or change inside the Land of Dreams; his development there is intellectual and experiential, and his awareness of the Being is gradual and subtle. Keep this clarification draft-only until the chapter is finalized.
- Historical snapshot dated 2026-11-27: at that time the highest-numbered file was Chapter 84 and Chapter 79 was absent. This is superseded: Chapter 79 and Chapters 85–92 are now present, and all posted chapter files are finalized per the 2026-12-04 register.


## Safe migration procedure

1. Preserve the two original PDFs unchanged as source archives.
2. Extract chapter text individually and separate story prose from chat/revision artifacts.
3. Compare each extracted chapter against its source PDF before marking it finalized.
4. Keep chapter titles and numbering as authored; flag conflicts instead of auto-correcting.
5. Place finalized chapters in their verified arc folder. Keep post-Arc-8/current chapters in `Manuscript/` as already established.
6. Update this file and the manuscript index after each verified batch.

## Not yet done

- The two PDF source archives are now uploaded to the repository root.
- Chapters 1–61 have not yet been split into individual Markdown files here.
- Arc 1/2, Arc 4/5, and some Arc 6/7 boundaries still need source verification.
- No missing chapter has been recreated from summaries or continuity notes.


## Audit note — 2026-12-04

The Arc 1–8 migration ledger remains focused on DanMachi manuscript recovery and should not be treated as a full inventory of the later Jujutsu Kaisen crossover. The current `Manuscript/` tree now contains Chapter 079 and Chapters 085–092, in addition to the previously recorded Arc 8 files. The crossover manuscripts and their new reference files are provisional or have approval status not explicitly recorded; they do not change the approved Arc 8 checkpoint. Chapter 075 remains the latest explicitly author-approved Arc 8 chapter in the reviewed references. See `05_MANUSCRIPT_INDEX_AND_GAPS.md` and `Wiki/Editorial-Status.md` for the detailed crossover sequence, status distinctions, and open memory-return conflict. No source PDF or historical chapter was moved or modified during this audit.

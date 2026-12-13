# WID3014 Group Project · G05 · KlinikSejahtera (S1, no-show prediction)

**Private repo. Course rule: do not share the data, notebook or dossier outside G05.**

## What is here

| Path | What it is |
|---|---|
| `WID3014_G05_EvidenceNotebook.ipynb` | **The group notebook.** Everyone works in this file. |
| `G05_Drop1/` | Drop 1 data: history, audit sample, data dictionary, README |
| `G05_AppendixA_DataIssuesRegister.docx` | Data Issues Register (dossier Appendix A), issues I-01 to I-11 |
| `WID3014_GroupProject_Dossier_Template.*` | Dossier template / draft |
| `WID3014_GroupProject_Brief_2026_2027.pdf` | Assignment brief |
| `01_Student_Release/` | Original course release files (brief, template, starter notebook, reflection form) |

## Status

| Part | Owner | Status |
|---|---|---|
| Ch 1 problem framing | Person 1 | Draft in progress |
| Notebook A (data audit) + B0 (cleaning) + Ch 2 + Register | Person 2 | A and B0 done; Ch 2 next |
| Notebook B1 to B3 (features, leakage, splits) + Ch 3 | Person 3 | **Next** |
| Notebook C1, C2 (baselines, models, threshold) + Ch 4 | Person 4 | Waiting |
| Notebook C3, C4 (slices, tests) + full notebook run | Person 5 | Waiting |

Read the **B0 hand-off notes** (the markdown cell right after B0 in the notebook) before starting Part B. In short:
- train with `sample_weight=df['_label_weight']` (noisy kiosk labels, I-05);
- also report metrics on rows where `df['_label_trusted']` is True;
- columns starting with `_` are helpers, never features;
- the no-show rate after fixing labels is about 16.2%, not 19.1% (Notebook A11).

## How to run

**Local (VS Code / Jupyter)**
```bash
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
```
Open the notebook, pick the `.venv` kernel, then Run All. `DATA_DIR` is already set to `G05_Drop1`.

**Google Colab**: upload the notebook and the `G05_Drop1` folder (keep the folder name), then Run All.

## Working together without conflicts

Notebooks merge badly in git, and we work in order (1 → 2 → 3 → 4 → 5), so:
1. `git pull` before you start.
2. Only the person whose turn it is edits the notebook.
3. Run All so outputs are saved, then commit and `git push` when you finish, and tell the group chat.

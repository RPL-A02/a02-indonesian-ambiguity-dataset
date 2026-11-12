# A02 dataset and replication package

Data, prompts, model outputs, and ratings for the paper *Multi-Class Ambiguity Detection and Clarification in Indonesian Software Requirements* (working title).

## Contents

| Folder | What it holds |
|---|---|
| `data/` | `A02_dataset.csv` (343 sentences, gold labels, triggers, two interpretations, clarification question, `split` column: 227 train, 116 test); `A02_dataset_llm_draft.csv` (the LLM draft before review); `A02_dataset_review_changes.md` (what the annotator changed); `A02_annotation_worksheet.xlsx` (the annotator's worksheet); `annotation_guide/` |
| `prompts/` | `prompt_initial.txt`, `prompt_revised.txt` (base prompts), `prompt_judge_ira.txt` (judge prompt for IRA) |
| `outputs/llm_runs/` | Raw answers of 4 LLMs with 4 prompting techniques and 3 runs each, for the initial and the revised prompt (96 files, named `<model>_<technique>_<prompt>_run<k>.json`) |
| `outputs/baselines/` | Predictions of the supervised and trivial baselines |
| `outputs/judge/` | Verdict of every IRA judge call (`judge_ira.jsonl`) |
| `human_ratings/` | Filled rating sheets for the initial and the revised prompt, the keys that map each question to a model and technique, and the rating guide |

## Notes

- The analysis code is not part of this release.
- All runs were executed between 5 and 12 November 2026. Provider-side model versions may have changed since.

## Dataset columns (`data/A02_dataset.csv`)

| Column | Meaning |
|---|---|
| `id` | Sentence id (prefix = class in the original draft; see note on reclassified rows) |
| `kalimat` | Requirement sentence in Indonesian, in EARS form |
| `kalimat_asli`, `teks_asli_en` | Sentence before EARS rewriting; English source text for PURE sentences |
| `pola_EARS`, `modifikasi_EARS` | EARS pattern, and whether the sentence was rewritten to fit it |
| `kelas` | Gold class: Leksikal, Sintaksis, Semantik, Pragmatik, Syntax, Clean. `Sintaksis` is the syntactic ambiguity class; `Syntax` is the class of writing errors (cut-off or doubled words) |
| `gt_biner` | Binary label: 1 = ambiguous, 0 = Clean |
| `split` | `train` (227) or `test` (116), grouped by `grup_split` so no source document is on both sides |
| `source`, `ref_id`, `seed_overlap` | Origin: ISD (51), PURE (83), or NEW (209), the source id, and seed overlap for NEW sentences |
| `jenis_kebutuhan` | FR or NFR |
| `pemicu`, `interp_a`, `interp_b`, `clarification_question` | Trigger phrase, the two readings, and the clarification question |

## Known limitations of the data

- The gold labels were reviewed by a single annotator, so no inter-annotator agreement exists. Agreement with the LLM draft is Cohen's kappa = 0.92, which is not independent agreement.
- 19 sentences were drafted as Clean and reclassified as ambiguous by the annotator (ids still start with `CLN-`). They have a trigger but no `interp_a`, `interp_b`, or `clarification_question` (11 in train, 8 in test). Metrics that rely on interpretations cannot use these rows.
- The 17 sentences that the annotator removed are not in `A02_dataset.csv`; they are listed in `A02_dataset_review_changes.md`.
- 83 sentences are Indonesian translations of requirements from the PURE corpus, and `teks_asli_en` keeps the English original. Check PURE's terms before reusing that text.

## License and citation

All files in this package: CC BY 4.0, see `LICENSE`.
Citation: [CONFIRM: paper citation and DOI after publication]. Zenodo assigns the DOI of this record when it is published.

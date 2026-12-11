# Evaluating the Accuracy of AI-Generated Nursing Handoff Summaries

**HHUM 498: Health Humanities Capstone | Radford University**  
**Researcher:** Kalkidan Bekele Argaw | **December 2026**

## Project overview

This educational project compares two AI-generated formats for summarizing fictional nursing shift notes: a general narrative summary and SBAR (Situation, Background, Assessment, Recommendation). The primary outcome is the proportion of predefined essential details preserved in each summary. The project considers the implications of AI-assisted communication for patient safety and human oversight; it is **not a clinical validation study**.

## Project files

| File | Purpose |
| --- | --- |
| `HHUM498_Nursing_Handoff.docx` | Research paper (use the final corrected version). |
| `synthetic_handoffs.csv` | Ten fictional notes and their essential-detail checklists. |
| `HHUM498_Evaluation.csv` | **Completed** CSV containing 20 generated summaries, checklist scores, and reviewer notes. |
| `HHUM498_AI_Nursing_Handoff_Evaluation.ipynb` | Google Colab notebook for descriptive analysis and visualization. |
| `handoff_comparison.png` | Figure comparing average completeness across the two formats. |
| `build.py` | Script that originally generated the fictional-case CSV and a **blank** evaluation template. |
| `README.md` | This project guide. |

**Important:** `HHUM498_Evaluation.csv` must be the **completed 20-row file with summary text**, not the earlier blank template. The Colab notebook reads this exact filename. If Windows hides extensions, verify that the actual file ends in `.csv`.

## Study workflow

1. Ten short, fictional nursing shift notes were created with predefined checklists of six to eight essential items per note. No actual patient records were used.
2. ChatGPT was prompted interactively to produce a general narrative and an SBAR summary for each case. Both formats were instructed to retain important facts and outstanding tasks without inventing information.
3. The 20 generated summaries were entered into the evaluation CSV and assessed against the checklists. The preliminary review recorded preserved items, omissions, inaccuracies, and unsupported additions. Paraphrases preserving the same meaning were accepted.
4. Case P01 was treated as a pilot and excluded from the main comparison because its checklist had been visible in the generation conversation.
5. The completed CSV was analyzed in Google Colab with pandas, and a comparison chart was produced using matplotlib.

The project **did not use an API** to generate summaries. The unused `run_experiment.py` and `score_results.py` scripts are not required for this final workflow.

## Evaluation measure

`Completeness (%) = (essential_items_preserved / essential_items_total) × 100`

The review also counted:

- **Omissions:** checklist details absent from a summary.
- **Inaccuracies:** statements conflicting with the source note.
- **Unsupported additions:** clinical statements not supported by the source note.

The `reviewed` field indicates a completed preliminary checklist review; it does **not** indicate independent review by a clinical professional.

## Results

Main analysis: **P02–P10**, or nine fictional cases and **18 summaries**.

| Measure | General | SBAR |
| --- | ---: | ---: |
| Summaries evaluated | 9 | 9 |
| Average checklist completeness | 100% | 100% |
| Recorded omissions | 0 | 0 |
| Recorded inaccuracies | 0 | 0 |
| Recorded unsupported additions | 0 | 0 |

The two formats received equal completeness scores in this limited evaluation. The scores reflect the recorded preliminary review, not proof of clinical safety or error-free performance in real care.

## How to reproduce the analysis

1. Open `HHUM498_AI_Nursing_Handoff_Evaluation.ipynb` in [Google Colab](https://colab.research.google.com/).
2. In the Colab Files sidebar, upload the **completed** `HHUM498_Evaluation.csv`.
3. Run the notebook cells from top to bottom. The first loads and displays the CSV; the second excludes P01, computes the grouped results, and creates `handoff_comparison.png`.
4. Download the chart from Colab's Files sidebar if needed. Colab session uploads may not persist between sessions.

Colab normally provides the required `pandas` and `matplotlib` packages. No API key is needed. **Do not rerun `build.py` in the final submission folder**, since it regenerates the synthetic CSV and a blank evaluation template.

## Limitations and responsible use

- All notes are simplified and fictional; results cannot be generalized to real nursing handoffs.
- Only nine cases were included in the main analysis, and no independent blinded clinical scoring was performed.
- General and SBAR summaries were produced in shared interactions rather than fully independent randomized runs.
- Completeness was measured against predefined checklists, not actual patient outcomes, readability, clinical prioritization, or workflow effectiveness.
- AI assistance was used in preparing fictional materials, generating summaries, and developing the project workflow. The research paper describes the methods; any additional disclosure should follow course requirements.
- The specific interactive model version and generation settings were not independently recorded, so this repository does not claim to reproduce the original model outputs from a fixed API configuration.

**Educational use only. Not for clinical decision-making or patient care.**

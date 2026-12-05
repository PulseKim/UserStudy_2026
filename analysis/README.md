# Analysis

Use Python 3.10+ and keep the service-role key local; it bypasses RLS.

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r analysis/requirements.txt
export SUPABASE_URL=https://YOUR_PROJECT.supabase.co
export SUPABASE_SERVICE_ROLE_KEY=YOUR_PRIVATE_SERVICE_ROLE_KEY
python analysis/export_data.py
python analysis/analyze.py analysis/data/raw/study_export_TIMESTAMP.json
```

You can also analyze CSV files downloaded from the two Supabase tables:

```bash
python analysis/analyze.py trial_responses_rows.csv --sessions-csv study_sessions_rows.csv
```

For test-mode exports, add `--include-test`:

```bash
python analysis/analyze.py test_trial_responses_rows.csv --sessions-csv test_study_sessions_rows.csv --include-test
```

Add `--show-title` to display `Type: Sequential` or `Type: Spatial` above each plot. Titles are hidden by default.

Analysis excludes test sessions and incomplete participants. A participant is eligible only after answering every attention check and every comprehension check correctly. Quality-check trials themselves are excluded from preference summaries. It generates `sequence_MMDDHHMM.csv`/`.png` and `kinematic_MMDDHHMM.csv`/`.png` (titled Sequential and Spatial, the names used in the paper), showing preference percentages for `Base KIMODO`, `DAIS-KIMODO`, and `Neither` (the data store them as `Pure KIMODO` and `Moa-KIMODO`; `DISPLAY_NAMES` maps them to the paper names). Preferences are decoded from the randomized A/B placement using `preferred_method`. Pass/fail counts are saved to `attention_summary_MMDDHHMM.csv` and `comprehension_summary_MMDDHHMM.csv`; no quality-check plots are generated. Optional legacy summaries remain available in `additional_summaries()` but are not run by default.

For paper-ready pgfplots figures, 95% Wilson confidence intervals, significance tests, and a LaTeX table, run `paper_figures.py` with the same arguments:

```bash
python analysis/paper_figures.py results/trial_responses_rows.csv --sessions-csv results/study_sessions_rows.csv
```

It writes `figures/user_study_main.tex`, `figures/user_study_per_prompt.tex`, `figures/user_study_table.tex`, `figures/user_study_prompts_table.tex`, `figures/user_study_refs.bib`, and `data/processed/user_study_stats.txt`. `\input` the `.tex` files from the paper (preamble: `pgfplots` with `compat=1.17`, `booktabs`) and add the `.bib` entry. The per-prompt figure (`figure*`) puts Sequence and Kinematic side by side and prints each full prompt, wrapped to fit. When `pdflatex` and `pdftoppm` are available, it also compiles a 300-dpi PNG preview next to each `.tex` (skip with `--no-png`). The hand-written supplementary section `paper/user_study_supplementary.tex` inputs these files; its quoted numbers must be updated by hand after new data arrive.

Raw exports, filtered tables, and figures are separated under `data/raw`, `data/processed`, and `figures`. Their generated contents are ignored by Git.

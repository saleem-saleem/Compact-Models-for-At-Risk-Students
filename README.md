# Compact-Models-for-At-Risk-Students
<h1 align="center">ClusterSU + SwarmWrap</h1>
<p align="center"><strong>Compact models for identifying students at risk of failing</strong></p>
<p align="center">
  <img alt="Python 3.12" src="https://img.shields.io/badge/Python-3.12-315A85">
  <img alt="Code version 1.1" src="https://img.shields.io/badge/Code-v1.1-087F75">
  <img alt="Eight evaluation settings" src="https://img.shields.io/badge/Evaluation-8_settings-694A97">
</p>
<p align="center">
  <a href="#study">Study</a> · <a href="#quick-start">Quick start</a> ·
  <a href="#datasets">Datasets</a> · <a href="#experiments">Experiments</a> ·
  <a href="#outputs">Outputs</a> · <a href="#methods">Code guide</a>
</p>

<a name="study"></a>
<h2>Study</h2>

**When Are Compact Models Enough? An Evaluation of Clustering-Based Filtering and Swarm Wrapper Search for Identifying At-Risk Students**

Can a small decision tree or rule set identify students at risk of failing as effectively as a larger model? This repository compares two compact classifiers with 16 baselines under default and tuned settings. It also tests whether a simple threshold on the latest available grade is enough.

<h3>What the study found</h3>

The manuscript reports the following balanced accuracies. Each grade rule predicts PASS when the latest period grade is at least 10 out of 20.

| Course | Available grades | Grade rule | Compact tree |
|---|---|---:|---:|
| Portuguese | G1 | **0.877** | 0.849 |
| Mathematics | G1 | 0.828 | **0.835** |
| Portuguese | G1 and G2 | **0.894** | 0.882 |
| Mathematics | G1 and G2 | **0.924** | 0.905 |

Bold values mark the higher mean in each row. The G1 results are most relevant to early intervention. G2 arrives later in the school year. Without period grades, the compact tree fell behind the strongest class-balanced baseline in both courses.

Across the four grade-based settings, the tree met the 0.05 equivalence margin against the best default class-balanced baseline in three settings before adjustment. No comparison met the stricter 0.03 margin or retained equivalence after Holm correction at 0.05. The more complex search showed no consistent advantage over simpler alternatives.

<a name="quick-start"></a>
<h2>Quick start</h2>

Run the commands from the directory containing `run.py`, `eei/` and `revision/`. The examples use Bash and Python 3.12. On Windows, use WSL or an equivalent Bash environment with Python 3.12 installed.

```bash
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

<h3>Test the installation without downloading student data</h3>

```bash
python tests/make_mock_epm.py data/mock_epm
python run.py --data-root data/mock_epm --quick --out results_quick
```

Check `results_quick/summary.csv` for model scores. This test uses synthetic records and a reduced search budget. Exclude its outputs from research comparisons.

<a name="datasets"></a>
<h2>Datasets</h2>

Download and extract the two UCI archives. Place the EPM session folders and grade workbooks under `data/epm/`. Put the two semicolon-delimited course files directly under `data/student/`.

| Source | Students in main analysis | PASS / FAIL | Input files |
|---|---:|---:|---|
| [Educational Process Mining](https://archive.ics.uci.edu/dataset/346/) | 93 | 49 / 44 | Session 1–6 logs, `final_grades.xlsx`, `intermediate_grades.xlsx` |
| [Student Performance – Portuguese](https://archive.ics.uci.edu/dataset/320/student+performance) | 649 | 549 / 100 | `student-por.csv` |
| [Student Performance – Mathematics](https://archive.ics.uci.edu/dataset/320/student+performance) | 395 | 265 / 130 | `student-mat.csv` |

For EPM, PASS means a best exam score of at least 60 out of 100. The main analysis excludes 22 students without an exam record. A separate sensitivity analysis labels them FAIL. For the two school courses, PASS means a final grade (G3) of at least 10 out of 20. G3 defines the outcome and is excluded from the predictors.

<details>
<summary><strong>How the eight settings map to the manuscript</strong></summary>

| Manuscript | Command-line key | Predictors |
|---|---|---|
| EPM-L | `epm_logs` | Activity logs |
| EPM-LG | `epm_grades` | Activity logs and intermediate lab grades |
| POR-C, MAT-C | `sp_por_C`, `sp_mat_C` | No period grades |
| POR-B, MAT-B | `sp_por_B`, `sp_mat_B` | Background attributes and G1 |
| POR-A, MAT-A | `sp_por_A`, `sp_mat_A` | Background attributes, G1 and G2 |

</details>

<a name="experiments"></a>
<h2>Run the experiments</h2>

Run the following blocks in order in the same Bash session. Full runs include repeated cross-validation, model tuning and exhaustive search on eligible folds. For a quick installation check, use the synthetic example above.

<h3>1. Prepare one row per student</h3>

```bash
mkdir -p data/prepared
python extract_features.py --data-root data/epm --out data/prepared/epm.csv
for course in por mat; do
  python prepare_student_performance.py --csv "data/student/student-$course.csv" \
    --out "data/prepared/$course.csv"
done
```

<h3>2. Generate the main and control results</h3>

The revision scripts read selected features and fold scores from the main run. They also need the merged baseline results from the corresponding `_ctrl` directory. Keep the folder names below.

```bash
run_setting() {
  local key="$1" csv="$2" features="$3" threshold="$4" repeats="$5"
  local args=(--features-csv "$csv" --feature-set "$features" --threshold "$threshold" --repeats "$repeats")
  python run.py "${args[@]}" --out "results_all/$key" || return 1
  python run_controls.py "${args[@]}" --main "results_all/$key" --out "results_all/${key}_ctrl"
}

run_setting epm_logs data/prepared/epm.csv logs 60 10
run_setting epm_grades data/prepared/epm.csv logs+grades 60 10
for course in por mat; do
  csv="data/prepared/$course.csv"
  run_setting "sp_${course}_C" "$csv" logs 10 5
  run_setting "sp_${course}_B" "$csv" logs+grade_G1 10 5
  run_setting "sp_${course}_A" "$csv" logs+grades 10 5
done
```

<h3>3. Evaluate the revised models and sensitivity checks</h3>

```bash
courses=(sp_por_C sp_por_B sp_por_A sp_mat_C sp_mat_B sp_mat_A)
for key in epm_logs epm_grades "${courses[@]}"; do
  python revision/exp_main.py "$key"
  python revision/exp_tuned.py "$key"
done
for key in "${courses[@]}"; do
  python revision/exp_exhaustive.py "$key"
  python revision/exp_noabs.py "$key"
done
for key in epm_logs sp_por_C sp_mat_B; do
  python revision/exp_sensitivity.py "$key"
done
python revision/exp_epm_noexam.py data/epm
```

<h3>4. Generate tables and figures</h3>

```bash
python revision/analyze.py
python revision/analyze2.py
python revision/analyze3.py
python revision/figs_rev.py
```

<a name="outputs"></a>
<h2>Read the outputs</h2>

| Directory | Contents |
|---|---|
| `results_all/<key>/` | Student features, selected attributes and fold-level results |
| `results_all/<key>_ctrl/` | Combined main and control scores in `fold_results_all.csv` |
| `rev_results/` | Revised model, tuning and sensitivity results |
| `rev_tables/` | Summary tables including `tost_strict.csv`, `tnr_ci.csv` and `noabs.csv` |
| `rev_figs/` | Figures generated by `figs_rev.py` |

**Version 1.1 scoring.** The revised analysis scores each of five models trained on separate balanced draws and averages the five scores. The original pipeline averaged the predicted probabilities first. Use the revision tables for comparisons with the revised manuscript.

<a name="methods"></a>
<h2>Code guide</h2>

| Manuscript method | Implementation | Purpose |
|---|---|---|
| ClusterSU | [matriclust.py](eei/matriclust.py) | Group related attributes and retain relevant representatives |
| SwarmWrap | [finsco.py](eei/finsco.py) | Search candidate subsets using artificial fish swarm and cuckoo search |
| Decision tree and Prism rules | [common.py](revision/common.py) and [classifiers.py](eei/classifiers.py) | Fit compact classifiers on balanced samples |
| KL-Sampling | [hycadex.py](eei/hycadex.py) | Test an alternative sampling strategy |
| FuzzyTree and FuzzyRules | [fuzzy.py](eei/fuzzy.py) | Evaluate fuzzy decision boundaries |
| Statistical analysis | [analyze3.py](revision/analyze3.py) | Test equivalence, adjust for multiple comparisons and examine absence counts |

<h3>Evaluation protocol</h3>

Each student belongs to one test fold per repeat. Stratified five-fold cross-validation runs ten times for EPM and five times for each school course, with a starting seed of 42. Feature selection, sampling and tuning use training data. Balanced accuracy gives equal weight to PASS recall and FAIL recall. The code reports FAIL recall as TNR.

For a record of the local software versions, run `python -m pip freeze > environment.txt`. The supplied [requirements](requirements.txt) do not pin package versions. Keep raw student data and student-level outputs out of public commits.

<p align="center"><a href="#study">Back to the study</a> · <a href="revision/README.md">Experiment notes</a></p>

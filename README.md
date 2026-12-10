# DDAM project – Italian rap (RIMA dataset)

Distributed Data Analysis and Mining, University of Pisa, A.Y. 2026/27.

**Group 7:** Martina Rossino, Sofia Gori
**Report:** [`report/DDAM_report_Gori_Rossino.pdf`](report/DDAM_report_Gori_Rossino.pdf)

We analyse the RIMA v2 dataset (Italian rap: lyrics features, audio features, artists, albums and the collaboration network) with **PySpark**, run in local mode (`local[*]` or `local[2]`, see below). Every notebook comments on its choices as if the data were on a cluster: partitioning, shuffles, caching, broadcast joins. Wherever a small aggregated result is moved to pandas/matplotlib (`toPandas()`, only for tables and plots), the notebook says so.

## Research questions

| # | Question | Notebook |
|---|---|---|
| Q1 | Do tracks with more explicit or controversial lyrics get more success? | `03_Q1.ipynb` |
| Q2 | Do rappers simplify their lyrics when they want to make a danceable hit? | `04_Q2.ipynb` |
| Q3 | Do louder/noisier tracks have more aggressive lyrics? | `05_Q3.ipynb` |
| Q4 | Clustering: can the sub-genres of Italian rap be grouped from text + audio features? | `06_Q4_Clustering.ipynb` |
| Q5 | Classification: can a track's era be predicted from its audio and text features? | `07_Q5_Classification.ipynb` |

## Repository content

| File | What it does | Reads | Writes |
|---|---|---|---|
| `01_DataUnderstanding.ipynb` | 1. Data understanding: reads the raw CSVs, converts them to Parquet, profiles every table | `raw/` | `data/*.parquet`, `outputs/` |
| `02_DataQuality.ipynb` | 2. Data quality and cleaning: `dq_*` flags, exclusions, `is_usable_q*` columns | `data/` | `pipeline/02_cleaning_rima_clean_v1/` |
| `03_Q1.ipynb` | Q1 preprocessing and analysis | `pipeline/02_cleaning_rima_clean_v1/` | `pipeline/03_q1_en/` |
| `04_Q2.ipynb` | Q2 preprocessing and analysis | `pipeline/02_cleaning_rima_clean_v1/` | `pipeline/03_q2_en/` |
| `05_Q3.ipynb` | Q3 preprocessing, feature selection and analysis | `pipeline/02_cleaning_rima_clean_v1/` | `pipeline/03_features_q3_v5/`, `outputs/` |
| `06_Q4_Clustering.ipynb` | Q4 clustering (K-Means vs Bisecting K-Means) | `pipeline/02_cleaning_rima_clean_v1/`, `generi_completati.csv` | (only if missing) `generi_da_completare.csv`, `tuning_k_q4_en.csv` |
| `07_Q5_Classification.ipynb` | Q5 classification (Random Forest, MLP) | `pipeline/02_cleaning_rima_clean_v1/`, `data/` | `pipeline/05_classification_q5_v2/`, `outputs/` |
| `generi_completati.csv` | Genre of the 57 artists without a usable genre; 43 completed by hand (Wikipedia / MusicBrainz); used by Q4| | |
| `generi_da_completare.csv` | List of those artists exported by Q4; if present, Q4 skips the MusicBrainz calls | | |
| `tuning_k_q4_en.csv` | Cached results of the k tuning in Q4 (about 7 minutes); delete it to recompute | | |

## Setup

Requirements: **Python 3.11** and **Java 17** (Spark 4 does not run on older Java versions).

The simplest way is a conda environment, which also installs Java 17:

```bash
conda create -n ddam -c conda-forge python=3.11 openjdk=17
conda activate ddam
pip install -r requirements.txt
```

Without conda: install Java 17 yourself, set `JAVA_HOME` to it, then `pip install -r requirements.txt`.

### Extra steps on Windows

Spark on Windows needs `winutils.exe` and `hadoop.dll` to write files:

1. Download them for Hadoop 3.x (e.g. from the `cdarlint/winutils` repository) into `C:\hadoop\bin`.
2. Set the environment variable `HADOOP_HOME=C:\hadoop` and add `%HADOOP_HOME%\bin` to `PATH`.

`03_Q1`, `04_Q2` and `06_Q4_Clustering` set these variables by themselves in their first cell: they look for Java 17 inside the active conda environment (or use `JAVA_HOME`) and for winutils in `HADOOP_HOME` (or `C:\hadoop`). The other notebooks rely on `JAVA_HOME` and `HADOOP_HOME` being set in the system, so on Windows set them once before starting Jupyter. On macOS/Linux nothing else is needed.

## Getting the data

The data are **not** in the repository (about 150 MB, and they are not ours).

https://drive.google.com/file/d/1tuyBAhDnjTy4QGEU8QMdT29X0DOj57tD/view?usp=sharing

Download the RIMA v2 dataset and put the original files in a `raw/` folder at the root of the repository:

```
ddam-rima-project/
├── raw/
│   ├── albums.csv
│   ├── artists_features.csv
│   ├── lyrics_features_rima_it.csv
│   ├── network_edges.csv
│   ├── network_nodes.csv
│   └── Audio_features/          # one CSV per artist (115 files), unzip Audio_features.zip here
├── 01_DataUnderstanding.ipynb
└── ...
```

If the CSVs are somewhere else, set the environment variable `RIMA_RAW_DIR` to that folder instead of copying them.

The folders `data/`, `pipeline/` and `outputs/` are created by the notebooks.

## How to run

Start Jupyter **from the root of the repository** (all paths in the notebooks are relative to it):

```bash
conda activate ddam
jupyter lab
```

Then run the notebooks in this order, each one with *Restart kernel and run all*:

1. `01_DataUnderstanding.ipynb` → creates `data/*.parquet`
2. `02_DataQuality.ipynb` → creates `pipeline/02_cleaning_rima_clean_v1/` (input of all the following notebooks)
3. `03_Q1.ipynb`, `04_Q2.ipynb`, `05_Q3.ipynb`, `06_Q4_Clustering.ipynb`, `07_Q5_Classification.ipynb`: they are independent of each other and can run in any order.

**Re-running.** `02_DataQuality` and `05_Q3` never overwrite their outputs (`mode("errorifexists")`), on purpose: a new cleaning goes to a new versioned folder. To run them a second time, delete their output folder first (`pipeline/02_cleaning_rima_clean_v1/`, `pipeline/03_features_q3_v5/`) or change `OUTPUT_VERSION`.

Optional environment variable: `DDAM_SPARK_MASTER` (default `local[2]` in the notebooks that use it) to give Spark more cores, e.g. `local[*]`.

## Use of generative AI

Generative AI (Claude, Anthropic) was used to support coding (debugging, explaining Spark functions, suggesting more efficient implementations) and to revise the English text of the report. The research questions, the analytical strategy and all methodological decisions are ours.


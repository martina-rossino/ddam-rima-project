# DDAM project – Italian rap (RIMA dataset)

Distributed Data Analysis and Mining, University of Pisa, A.Y. 2026/27.

**Group 7:** Martina Rossino, Sofia Gori

We analyse the RIMA v2 dataset (Italian rap: lyrics features, audio features, artists, albums and the collaboration network) with **PySpark**, run in local mode (`local[*]`) on a single machine. Every notebook comments on its choices as if the data were on a cluster: partitioning, shuffles, caching, broadcast joins. Wherever a small aggregated result is moved to pandas/matplotlib (`toPandas()`, only for tables and plots), the notebook says so.

## Research questions

| # | Question | Notebook |
|---|---|---|
| Q1 | Do tracks with more explicit or controversial lyrics get more success? | `Q1_EN.ipynb` |
| Q2 | Do rappers simplify their lyrics when they want to make a danceable hit? | `Q2_EN.ipynb` |
| Q3 | Do louder/noisier tracks have more aggressive lyrics? | `query3FINALE.ipynb` |
| Q4 | Clustering: can the sub-genres of Italian rap be grouped from text + audio features? | `Clustering_Q4_EN.ipynb` |
| Q5 | Classification: can a track's era be predicted from its audio and text features? | `classificationFINALE.ipynb` |

## Repository content

| File | What it does | Reads | Writes |
|---|---|---|---|
| `DataUnderstandingFINALE.ipynb` | 1. Data understanding: reads the raw CSVs, converts them to Parquet, profiles every table | `raw/` | `data/*.parquet`, `outputs/` |
| `DataqualityFINALE.ipynb` | 2. Data quality and cleaning: `dq_*` flags, exclusions, `is_usable_q*` columns | `data/` | `pipeline/02_cleaning_rima_clean_v1/` |
| `Q1_EN.ipynb` | Q1 preprocessing and analysis | `pipeline/02_cleaning_rima_clean_v1/` | `pipeline/03_q1_en/` |
| `Q2_EN.ipynb` | Q2 preprocessing and analysis | `pipeline/02_cleaning_rima_clean_v1/` | `pipeline/03_q2_en/` |
| `query3FINALE.ipynb` | Q3 preprocessing, feature selection and analysis | `pipeline/02_cleaning_rima_clean_v1/` | `pipeline/03_features_q3_v2/`, `outputs/` |
| `Clustering_Q4_EN.ipynb` | Q4 clustering (K-Means vs Bisecting K-Means) | `pipeline/02_cleaning_rima_clean_v1/`, `generi_completati.csv` | (only if missing) `generi_da_completare.csv`, `tuning_k_q4_en.csv` |
| `classificationFINALE.ipynb` | Q5 classification (Random Forest, MLP) | `pipeline/02_cleaning_rima_clean_v1/`, `data/` | `pipeline/05_classification_q5_v2/`, `outputs/` |
| `generi_completati.csv` | Genre of the 57 artists without a usable genre, completed by hand (Wikipedia / MusicBrainz); used by Q4 | | |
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

`Q1_EN`, `Q2_EN` and `Clustering_Q4_EN` set these variables by themselves in their first cell: they look for Java 17 inside the active conda environment (or use `JAVA_HOME`) and for winutils in `HADOOP_HOME` (or `C:\hadoop`). The other notebooks rely on `JAVA_HOME` and `HADOOP_HOME` being set in the system, so on Windows set them once before starting Jupyter. On macOS/Linux nothing else is needed.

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
├── DataUnderstandingFINALE.ipynb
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

1. `DataUnderstandingFINALE.ipynb` → creates `data/*.parquet`
2. `DataqualityFINALE.ipynb` → creates `pipeline/02_cleaning_rima_clean_v1/` (input of all the following notebooks)
3. `Q1_EN.ipynb`, `Q2_EN.ipynb`, `query3FINALE.ipynb`, `Clustering_Q4_EN.ipynb`, `classificationFINALE.ipynb`: they are independent of each other and can run in any order.

**Re-running.** `DataqualityFINALE` and `query3FINALE` never overwrite their outputs (`mode("errorifexists")`), on purpose: a new cleaning goes to a new versioned folder. To run them a second time, delete their output folder first (`pipeline/02_cleaning_rima_clean_v1/`, `pipeline/03_features_q3_v2/`) or change `OUTPUT_VERSION`.

Optional environment variable: `DDAM_SPARK_MASTER` (default `local[2]` in the notebooks that use it) to give Spark more cores, e.g. `local[*]`.

## Use of generative AI

AI was used as a support in coding, it was not used to find the ideas that make the project as what it is. Its use was supervised to avoid a superficial analysis of the dataset.

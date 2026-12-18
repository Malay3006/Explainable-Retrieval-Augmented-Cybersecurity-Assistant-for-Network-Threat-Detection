# NSL-KDD Dataset Overview

## Project

Explainable Retrieval-Augmented Cybersecurity Assistant for Network Threat Detection

## 1. Purpose

This document describes the NSL-KDD data used by `notebooks/01_Overview_Traindata.ipynb`, including the raw partitions, 43-column schema, five-family target mapping, class distributions, and processed exports.

The implementation currently uses one benchmark: NSL-KDD. The official training and test partitions are kept separate. Do not concatenate them or create a replacement random split for the main evaluation.

## 2. Dataset files

| Project file | Role | Records | Raw columns |
|---|---|---:|---:|
| `data/KDDTrain+.txt` | Official NSL-KDD training partition | 125,973 | 43 |
| `data/KDDTest+1.txt` | Supplied NSL-KDD test partition | 22,544 | 43 |

The test file in this project is named `KDDTest+1.txt`; this does not change the records or schema.

## 3. Loading format

The notebook uses this 43-column schema:

```python
columns = [
    "duration", "protocol_type", "service", "flag",
    "src_bytes", "dst_bytes", "land", "wrong_fragment",
    "urgent", "hot", "num_failed_logins", "logged_in",
    "num_compromised", "root_shell", "su_attempted", "num_root",
    "num_file_creations", "num_shells", "num_access_files",
    "num_outbound_cmds", "is_host_login", "is_guest_login",
    "count", "srv_count", "serror_rate", "srv_serror_rate",
    "rerror_rate", "srv_rerror_rate", "same_srv_rate",
    "diff_srv_rate", "srv_diff_host_rate", "dst_host_count",
    "dst_host_srv_count", "dst_host_same_srv_rate",
    "dst_host_diff_srv_rate", "dst_host_same_src_port_rate",
    "dst_host_srv_diff_host_rate", "dst_host_serror_rate",
    "dst_host_srv_serror_rate", "dst_host_rerror_rate",
    "dst_host_srv_rerror_rate", "label", "difficulty"
]
```

The actual loading code supplies the column names and preserves the headerless format:

```python
train = pd.read_csv(
    r"C:\Users\malay\OneDrive\Desktop\Office_project\ThreatDetection\data\KDDTrain+.txt",
    names=columns,
    sep="\t",
    header=None
)

test = pd.read_csv(
    r"C:\Users\malay\OneDrive\Desktop\Office_project\ThreatDetection\data\KDDTest+1.txt",
    names=columns,
    sep=",",
    header=None
)
```

## 4. Feature and target columns

Each raw record contains:

- 41 network-traffic input features.
- `label`: the original NSL-KDD attack or normal label.
- `difficulty`: the benchmark-provided difficulty value.

After preprocessing, the notebook adds `attack_family`, making the in-memory and processed DataFrames 44 columns wide.

| Category | Count | Columns |
|---|---:|---|
| Categorical input features | 3 | `protocol_type`, `service`, `flag` |
| Numerical input features | 38 | All other feature columns except the three categorical columns |
| Input feature total | 41 | Notebook selection: `train.columns[:41]` |
| Target and metadata | 3 | `label`, `difficulty`, `attack_family` |

The intended model input set is the 41 traffic features. Exclude `label`, `difficulty`, and `attack_family` from model inputs. Keep `label` for detailed-label analysis and traceability.

## 5. Attack-family mapping

The notebook maps original labels case-insensitively to five target classes:

| Family | Original labels |
|---|---|
| Normal | `normal` |
| DoS | `back`, `land`, `neptune`, `pod`, `smurf`, `teardrop`, `mailbomb`, `apache2`, `processtable`, `udpstorm` |
| Probe | `ipsweep`, `nmap`, `portsweep`, `satan`, `mscan`, `saint` |
| R2L | `ftp_write`, `guess_passwd`, `imap`, `multihop`, `phf`, `spy`, `warezclient`, `warezmaster`, `snmpgetattack`, `snmpguess`, `named`, `xlock`, `xsnoop`, `sendmail`, `worm` |
| U2R | `buffer_overflow`, `loadmodule`, `perl`, `rootkit`, `httptunnel`, `ps`, `sqlattack`, `xterm` |

The mapping is applied to both partitions:

```python
train["attack_family"] = train["label"].str.strip().str.lower().map(attack_mapping)
test["attack_family"] = test["label"].str.strip().str.lower().map(attack_mapping)
```

`snmpguess` is explicitly mapped to `R2L`. It must not be left as an unmapped test label.

## 6. Class distributions

### Training partition

| Family | Records | Percentage |
|---|---:|---:|
| Normal | 67,343 | 53.46% |
| DoS | 45,927 | 36.46% |
| Probe | 11,656 | 9.25% |
| R2L | 995 | 0.79% |
| U2R | 52 | 0.04% |
| Total | 125,973 | 100.00% |

### Test partition

| Family | Records | Percentage |
|---|---:|---:|
| Normal | 9,711 | 43.72% |
| DoS | 7,458 | 33.58% |
| Probe | 2,421 | 10.90% |
| R2L | 2,754 | 12.22% |
| U2R | 200 | 0.90% |
| Total | 22,544 | 100.00% |

The distributions are strongly imbalanced, particularly between Normal/DoS and rare R2L/U2R classes. Report accuracy together with macro and per-class precision, recall, and F1. Do not resample or rebalance the official test partition.

## 7. Data integrity

The values below reflect the supplied raw files and the five-family mapping in the notebook.

| Check | Training | Test |
|---|---:|---:|
| Records | 125,973 | 22,544 |
| Raw columns | 43 | 43 |
| Processed columns | 44 | 44 |
| Missing cells | 0 | 0 |
| Exact duplicate rows | 0 | 0 |
| Distinct original labels | 23 | 38 |
| Unmapped `attack_family` values | 0 | 0 |


## 8. Train/test protocol

- Training partition: `data/KDDTrain+.txt`.
- Test partition: `data/KDDTest+1.txt`.
- Load and process both partitions independently.
- Fit encoders, imputers, scaling, feature selection, and model-selection procedures only on training data.
- Apply fitted transformations to test data.
- Keep the test partition out of preprocessing decisions and model selection.
- Use the official test partition once for final evaluation.

If cross-validation is used, execute it within the training partition.

## 9. Processed outputs

The notebook exports:

- `notebooks/NSL_KDD_Train_Processed.csv` — 125,973 records, 44 columns.
- `notebooks/NSL_KDD_Test_Processed.csv` — 22,544 records, 44 columns.

The exports contain the original 41 features, `label`, `difficulty`, and project-derived `attack_family`. The test export has been regenerated with `snmpguess` mapped to `R2L`, so it has no unmapped `attack_family` values.

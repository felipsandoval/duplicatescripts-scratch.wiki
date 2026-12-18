> **English** · [[Español|Uso]]

# Usage Guide

## Prerequisites

- **Python 3.8+** (tested in CI on Python 3.11, 3.12, and 3.13)
- `pip`

## Installation

```bash
git clone https://github.com/felipsandoval/duplicatescripts-scratch.git
cd duplicatescripts-scratch

# Core analyzer (zero external runtime dependencies)
pip install .

# With optional Affinity Propagation clustering (numpy + scikit-learn)
pip install ".[clustering]"

# Editable development install (includes pytest & build)
pip install -e ".[clustering,dev]"
```

## CLI Syntax

Once installed, run `scratch-dups` from **any directory**:

```bash
scratch-dups <file(.sb3 | .json | .zip)> [options]
```

Or without installing:

```bash
PYTHONPATH=src python3 -m scratch_dups <file(.sb3 | .json | .zip)> [options]
```

## Options

| Flag | Description |
|---|---|
| `-i`, `--ignore` | Ignore opcodes listed in the bundled `IgnoreBlocks.txt` (including `END_LOOP`, `END_IF`, `END_ELSE`). |
| `--ignore-file PATH` | Use a custom ignore-list file instead of the default list. |
| `--min-blocks N` | Minimum matching block length to consider duplicated (default: `6`). |
| `--format {text,json,csv,html}` | Output format (default: `text`). |
| `-o`, `--output PATH` | Save the formatted report to a file instead of stdout. |
| `--no-cluster` | Skip Affinity Propagation clustering. |
| `--log-file PATH` | Write detailed debug logs to a file. |
| `--version` | Print installed version and exit. |

## Examples

```bash
# Analyze a single Scratch 3.0 project
scratch-dups data/test.sb3

# Ignore trivial opcodes and export structured JSON
scratch-dups data/test.sb3 -i --format json -o report.json

# Batch-analyze multiple JSONs inside a ZIP and export CSV
scratch-dups data/test_projects.zip -i --format csv -o summary.csv

# Generate a self-contained HTML report with a custom threshold
scratch-dups data/test.sb3 -i --min-blocks 8 --format html -o report.html
```

## Running Unit Tests

```bash
PYTHONPATH=src python3 -m unittest discover -s tests -p "test_*.py" -v
```

---

## License

Licensed under the [MIT License](https://github.com/felipsandoval/duplicatescripts-scratch/blob/master/LICENSE).
> **English** · [[Español|Funcionamiento]]

# Architecture & How It Works

This page describes the internal analysis pipeline of **`scratch-dups` v2.0.0**, organized under the modern `src/scratch_dups/` package layout.

```text
.sb3 / .json / .zip
        │
        ▼
    cli.py  ──(in-memory extraction & orchestration)──┐
        │                                             │
        ▼                                             ▼
   analyzer.py                                   encoder.py
(AST-like parsing, SequenceMatcher,           (frequency-ordered
 custom block metrics)                         opcode → char map)
        │                                             │
        └──────────────────────┬──────────────────────┘
                               ▼
                           stats.py
                (DNA encoding & top-N patterns)
                               │
                               ▼
                          cluster.py
             (pure-Python Levenshtein distance +
              optional AffinityPropagation)
```

---

## 1. `cli.py` (CLI & Orchestration)

Entry point exposed as both `scratch-dups` (via `pyproject.toml`) and `python -m scratch_dups`.

- Parses arguments using `argparse` (`--ignore`, `--ignore-file`, `--min-blocks`, `--format`, `--output`, `--no-cluster`, `--log-file`, `--version`).
- Reads `.sb3`, `.json`, and batch `.zip` archives **directly in memory** via `zipfile` without writing temporary files or changing the working directory.
- Coordinates `analyzer`, `encoder`, `stats`, and `cluster` and formats the structured report as **text**, **JSON**, **CSV**, or self-contained **HTML**.
- Writes optional debug logs to disk only when `--log-file` is provided.

---

## 2. `analyzer.py` (Block Parsing & Clone Detection)

Parses Scratch 3.0 project JSON dictionaries starting from `targets` (sprites and stage) and their `blocks` mappings.

### Key Scratch 3.0 Block Fields

Because blocks in Scratch JSON are stored as an unordered dictionary keyed by unique **Block IDs**, the analyzer relies on the following fields to reconstruct script execution order:

| Field | Role |
|---|---|
| `opcode` | String identifying the Scratch block type (e.g., `motion_movesteps`). |
| `topLevel` | `True` for the first block of a script (`parent` is `null`); `False` otherwise. |
| `parent` | Block ID of the enclosing/previous block. |
| `next` | Block ID of the following block, or `null` at the end of a stack. |
| `inputs.SUBSTACK` | Inner block sequence for loops and conditionals (`control_repeat`, `control_forever`, `control_if`, `control_repeat_until`, `control_if_else`). |
| `inputs.SUBSTACK2` | Secondary branch inside `control_if_else`. |
| `mutation` | Function signature (`proccode`) and arguments for custom blocks. |

### Control-Flow Markers

To preserve structural boundaries when flattening nested scripts:
- `END_IF` — inserted after the primary branch of `control_if`, `control_repeat_until`, and `control_if_else`.
- `END_ELSE` — inserted after the `else` branch of `control_if_else`.
- `END_LOOP` — inserted at the end of every loop/conditional block.

### Custom Blocks (*My Blocks*)

- **`procedures_prototype`**: `topLevel = False`, `next = null`, `parent` points to `procedures_definition`; stores `proccode` and argument names in `mutation`.
- **`procedures_definition`**: `topLevel = True`, `parent = null`; references the custom block body via `inputs`.
- **`procedures_call`**: counted per `mutation.proccode` to track abstraction reuse across the project.

### Duplicate Detection (`find_dups`)

Uses Python's `difflib.SequenceMatcher.find_longest_match()` to detect duplicated opcode subsequences with length ≥ `--min-blocks` (default: `6`) **without mutating the input list**:
- **Intra-sprite duplicates**: all matching subsequences within each individual sprite.
- **Project-wide duplicates**: matching subsequences across all sprites combined.

Returns a structured dictionary via `DuplicateScripts.to_dict()`, making the analyzer directly reusable by GUIs or web APIs.

---

## 3. `encoder.py` (Frequency-Ordered Opcode Map)

Counts opcode frequencies across all project targets and maps each opcode to a single character ordered from most frequent to least frequent, using a clean whitespace-free alphabet (with Unicode Private Use Area fallback if a project exceeds the alphabet size). The map is returned in memory without creating `blocks.json` side-effect files.

---

## 4. `stats.py` (DNA Encoding & Pattern Statistics)

Encodes duplicate opcode sequences into compact character strings (`json2dna`) and aggregates occurrence counts using `collections.Counter` to identify the **top-N most common duplicated patterns** (default: `10`), mapping characters back to readable Scratch opcodes.

*(Renamed from `statistics.py` to avoid shadowing Python's standard library module.)*

---

## 5. `cluster.py` (Unsupervised Clone Clustering)

Groups similar intra-sprite duplicate patterns using **Affinity Propagation** (`scikit-learn`) over a precomputed negative **Levenshtein edit distance** matrix.

- **Pure-Python Levenshtein**: removes the legacy unmaintained `Distance` package.
- **Optional dependencies**: `numpy` and `scikit-learn` are loaded lazily. If not installed, clustering is skipped gracefully with an informative message while core analysis completes normally.
- **Reproducible**: uses `random_state=42`.

---

## License

Licensed under the [MIT License](https://github.com/felipsandoval/duplicatescripts-scratch/blob/master/LICENSE).
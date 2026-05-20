# Sensor CSV Merger

A high-performance Python utility for merging multiple sensor CSV files into a single time-aligned dataset.

Designed for large industrial and semiconductor sensor logs, this script automatically:

- Detects CSV encoding and delimiters
- Parses multiple timestamp formats
- Handles duplicate sensor names
- Performs memory-efficient incremental merging
- Supports preview mode for large datasets
- Streams merged output to disk using chunked processing

Ideal for wafer fab equipment logs, process monitoring, and historian exports.

---

# Features

- Automatic encoding detection (`utf-8`, `utf-16`, `cp1252`, etc.)
- Automatic delimiter detection (`,`, `;`, `tab`, `|`)
- Multi-format timestamp parsing
- Incremental k-way merge for large datasets
- Chunked writing for low memory usage
- Preview mode without saving
- Optional preview saving
- Duplicate sensor name handling
- Merge progress + elapsed time reporting
- Supports already-merged CSVs

---

# Requirements

Install dependencies:

```bash
pip install pandas chardet
```

Python version:

```text
Python 3.9+
```

---

# Expected CSV Format

Each CSV should contain at least:

| Column 1 | Column 2 |
|---|---|
| Timestamp | Sensor Value |

Example:

```csv
Pump1 Time,Pump1 ValueY
05/12/2026 3:13:38 PM,12.34
05/12/2026 3:13:39 PM,12.56
```

The script automatically renames sensor columns based on the sensor name.

Merged output example:

```csv
Time,Pump1,Valve2,Temperature
2026-05-12 15:13:38,12.34,8.91,45.2
2026-05-12 15:13:39,12.56,,45.3
```

---

# Supported Timestamp Formats

The parser automatically detects and parses:

```text
05/12/2026 3:13:38 PM
10-May-26 3:13:38 PM
10-May-2026 3:13:38 PM
2026-05-10 15:13:38
05/12/2026 15:13:38
12/05/2026 3:13:38 PM
12/05/2026 15:13:38
```

Unparseable timestamps are converted to `NaT`.

---

# Usage

## Basic Merge

Merge all CSV files in the current folder:

```bash
python merge_sensors.py
```

---

## Specify Folder

```bash
python merge_sensors.py --folder "./sensor_logs"
```

---

## Specify Output File

```bash
python merge_sensors.py --output merged_output.csv
```

---

## Preview Mode (No File Saved)

Preview first 10,000 rows:

```bash
python merge_sensors.py --preview
```

Specify preview row count:

```bash
python merge_sensors.py --preview --preview-rows 500
```

---

## Preview + Save

Save only the preview-truncated dataset:

```bash
python merge_sensors.py --preview --save-preview
```

---

## Custom File Pattern

Merge only matching files:

```bash
python merge_sensors.py --pattern "*trend*.csv"
```

---

## Adjust Chunk Size

For very large datasets:

```bash
python merge_sensors.py --chunk-size 500000
```

---

# CLI Arguments

| Argument | Description |
|---|---|
| `--preview` | Preview merged output without saving |
| `--preview-rows N` | Number of preview rows |
| `--save-preview` | Save preview-truncated output |
| `--folder PATH` | Folder containing CSV files |
| `--pattern GLOB` | File matching pattern |
| `--output FILE` | Output filename |
| `--chunk-size N` | Rows per write chunk |

---

# How It Works

## 1. File Discovery

The script scans for CSV files using:

```python
glob.glob()
```

---

## 2. Encoding + Delimiter Detection

Automatically detects:

- File encoding using `chardet`
- CSV delimiter using `csv.Sniffer`

Fallback encodings include:

```text
utf-8-sig
utf-16
cp1252
latin1
iso-8859-1
```

---

## 3. Timestamp Parsing

Each timestamp column is parsed using multiple known formats.

Fallback behavior:

```python
pd.to_datetime(..., errors="coerce")
```

---

## 4. Incremental K-Way Merge

Instead of loading one massive merged dataframe into RAM, the script:

1. Sorts each file individually
2. Writes temporary sorted CSVs
3. Streams rows incrementally
4. Uses a heap-based k-way merge
5. Writes merged chunks to disk

This dramatically reduces memory usage for large datasets.

---

# Performance Notes

Recommended for:

- Multi-GB CSV archives
- Long-duration sensor logging
- Semiconductor tool trend exports
- Historian data consolidation

Performance depends on:

- Disk speed
- CSV size
- Chunk size
- Number of files

Typical throughput:

```text
100k–1M+ rows/sec
```

(depending on hardware)

---

# Example Output

```text
───────────────────────────────────────────────────────
  MERGE & SAVE MODE (incremental)
  Folder     : ./logs
  Pattern    : *.csv
  Chunk size : 100,000 rows
  Output     : merged.csv
───────────────────────────────────────────────────────

Found 42 file(s)

[+1.2s] Reading files...
Reading: Pump1.csv
  ✓ [utf-8] sep=',' | 2 cols → Pump1.csv
  ↳ Date format matched: '%m/%d/%Y %I:%M:%S %p'
  ↳ 1,240,000 rows loaded

[+14.5s] Starting incremental k-way merge...
    ✓ 10,000,000 rows written  (+45.1s)
```

---

# Temporary Files

During incremental merge, temporary sorted CSVs are created:

```text
_merge_tmp_0.csv
_merge_tmp_1.csv
...
```

These are automatically deleted after completion.

---

# Memory Efficiency

The incremental merge mode avoids:

- Massive in-memory joins
- Large pandas merge explosions
- Excessive RAM usage

Suitable for systems with limited memory.

---

# Limitations

- Assumes first column is timestamp
- Assumes second column is sensor value
- Requires at least 2 columns per file
- Timestamp precision limited to seconds in output formatting

---

# Suggested Improvements

Potential future enhancements:

- Parallel CSV loading
- Parquet output support
- Compression support (`.gz`, `.zip`)
- GUI mode
- Real-time progress bar
- Multi-column sensor extraction
- Async disk writing

---

# License

MIT License

---

# Author

Built for high-volume industrial sensor data processing and semiconductor equipment trend analysis.

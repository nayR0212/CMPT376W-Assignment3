# How to clone or download LogLens and use it

These instructions cover how to clone or download and use LogLens. If you already have `git` installed, cloning the repository is recommended so you can easily `git pull` for any future updates. If you do not have `git` or prefer not to use it, then follow the instructions below to download and extract the ZIP file instead.

Note: All commands in this guide are intended to be run in `bash`.

## Things you need

* Python 3.10 or later

* A CSV log file with column headers named exactly `timestamp`, `level`, and `message`.

## Cloning the repository

Clone the LogLens repository to get the required project files with: 

```bash
git clone https://github.com/nayR0212/CMPT376W-Assignment3.git
```

Ensure you are in the repository root with:

```bash
cd CMPT376W-Assignment3
```

## Downloading the ZIP

1. Click the green `<> Code` button on the top right corner of the repository page and select `Download ZIP`.
2. Open your downloads folder, right click the ZIP file, and extract it.
3. Open your terminal (`bash`) and navigate to the extracted folder containing the LogLens files:

```bash
cd <your-path-to-extracted-folder>
```

## Important information before using LogLens

* The `--file` argument is required.
* The `--level` argument is optional, and it counts all records when omitted.
* Accepted log levels are `INFO`, `WARN`, and `ERROR` (uppercase).
* The commands in examples use `python`; on some computers, the Python launcher is `python3` or `py` instead.
* The example data is in `data/sample_logs.csv`.

## Running LogLens

To run the sample, ensure you are in the main LogLens folder where `loglens.py` is located and enter:

```bash
python loglens.py --file data/sample_logs.csv --level ERROR
```

Expected result:

```text
Records matching ERROR: 2
```

Omitted optional level:

```bash
python loglens.py --file data/sample_logs.csv
```

Expected result:

```text
Records matching ALL: 6
```

For more options:

```bash
python loglens.py --help
```

For your own files, an example can be:

```bash
python loglens.py --file /Users/alex/Desktop/system-log.csv --level ERROR
```

## Problems and fixes

Some common problems and their fixes:
* "File not found" or "Cannot read file" error: ensure you are in the same folder as where `loglens.py` is located and the path to your CSV file is correct.
* An error about the CSV file itself: please ensure the column headers match required input format.

If you still run into errors, please contact the developers or open a GitHub issue and provide a description of the problem and a sanitized, minimal example. Do not upload private or sensitive log data publicly.

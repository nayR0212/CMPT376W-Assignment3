# LogLens

LogLens is a simple, local command-line Python script for counting records by log level, in a CSV log file. LogLens only reads the input CSV, it does not repair, rewrite or modify the input CSV. It is aimed for people familiar with CSV files and the terminal.

## Requirements
 - Python 3.10 or later
 - CSV files with the exact column headers `timestamp`, `level` and `message`

## Cloning or downloading
There are two methods to get LogLens: cloning or downloading. Choose whichever method you prefer.

Option 1: Cloning

First, get the project files from GitHub with 

```bash
git clone https://github.com/nayR0212/CMPT376W-Assignment3.git
```

Navigate into the repository root with

```bash
cd CMPT376W-Assignment3
```

Option 2: Downloading

Click the green `<> Code` button on the top right corner of the repository page and select `Download ZIP`, then extract the ZIP file. Open your terminal (`bash`) and navigate to the extracted folder containing the LogLens files with

```bash
cd <your-path-to-extracted-folder>
```

Refer to [INSTALL.md](docs/INSTALL.md) for more detailed installation instructions

## Input format

The input must be a CSV file with the exact column headers `timestamp`, `level` and `message`. 

An example log file can be found at [data/sample_logs.csv](data/sample_logs.csv)

## Running the program

Run the program with 

```bash
python loglens.py --file <your_file_path>
```

### Arguments

- `--file` (required): Specify the CSV file to process
- `--level` (optional): Count records matching a specific log level (`INFO`, `WARN`, `ERROR`) or omit the flag to count all records.

### Sample run
Run the following command from the repository root to execute a sample run:

```bash
python loglens.py --file data/sample_logs.csv --level ERROR
```

Expected output:

```text
Records matching ERROR: 2
```

## Support

If something doesn't work, please open a GitHub issue or contact the developers directly. Include a description of the problem alongside a sanitized, minimal example. Do not include any sensitive or private information in your issue.

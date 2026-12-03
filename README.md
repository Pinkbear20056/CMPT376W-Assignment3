# LogLens - CSV Log Record Counter

LogLens is a local, command-line Python tool that counts records in CSV log files. It allows users to count all records or filter records by log level (`INFO`, `WARN` or `ERROR`).

This tool is designed for undergraduate computing students and new technical interns who are familiar with basic CSV files and terminal usage.

LogLens reads CSV log files without repairing, rewriting or modifying the original data. It does not transmit or upload data outside the user's computer. It does not diagnose system failures.

## Requirements

Before using LogLens, ensure that you have:

- **Python 3.10** or newer installed on your computer.
- A terminal or command-line tool to run Python commands.
- A CSV log file containing the required columns: `timestamp`, `level` and `message`.

LogLens uses only the Python standard library. No pip install or third-party dependencies are required.

## Get Started

Follow these steps to download and run LogLens:

1. **Download the project:** On the GitHub repository page, click **Code -> Download ZIP**.
2. **Extract the files:** Unzip the downloaded file to a folder on your computer.
3. **Open a terminal:** Navigate to the extracted project folder containing `loglens.py`.
4. **Run LogLens:** Run the following command to count `Error` records in the included sample CSV file:

   ```bash
   python loglens.py --file data/sample_logs.csv --level ERROR
   ```

   Expected output:

   ```text
   Records matching ERROR: 2
   ```

**Note:** Depending on your Python installation, you may need to use `python3` or `py` instead of `python`.

For detailed setup instructions, see the [Installation Guide](docs/INSTALL.md).

## How to Use

Make sure to run the following commands from the directory containing `loglens.py`.

### Count All Records

To count all records in a CSV log file, run:

```bash
python loglens.py --file data/sample_logs.csv
```

Expected output:

```text
Records matching ALL: 6
```

### Count Records by Log Level

To count records with a specific log level, use the `--level` option. For example, to count `ERROR` records:

```bash
python loglens.py --file data/sample_logs.csv --level ERROR
```

Expected output:

```text
Records matching ERROR: 2
```

LogLens supports 3 log levels: `INFO`, `WARN` and `ERROR`. Log levels **must be uppercase**.

### Command-Line Options

- `--file` (Required): Specifies the path to the input CSV log file.
- `--level` (Optional): Filters records by log level. If omitted, all records are counted.

To view the available commands and options, run:

```bash
python loglens.py --help
```

## Questions and Support

If you encounter problems while setting up or using LogLens, check the [Installation Guide](docs/INSTALL.md) for detailed setup instructions.

If the problem persists, open an issue in the GitHub repository's **Issues** tab. When reporting an issue, include:
- A brief description of the problem you encountered.
- The command you ran.
- Any error messages you received.
- A minimal example, if needed, with sensitive information removed.

**Privacy Note:** Do not upload or share log files containing sensitive information in public GitHub Issues. Remove personal or confidential data from any examples before posting.

# LogLens - CSV Log Record Counter

LogLens is a local, command-line Python tool that counts records in CSV log files. It allows users to count all records or filter records by log level (INFO, WARN or ERROR).

This tool is designed for undergraduate computing students and new technical interns who are familiar with basic CSV files and terminal usage.

LogLens reads CSV log file without repairing, rewriting or modifying original data. It does not transmit or upload data outside the user's computer.

## Requirements

Before using LogLens, ensure that you have:

- **Python 3.10** or newer installed on your computer.
- A terminal or command-line tool to run Python commands.
- A CSV log file containing the required columns: `timestamp`, `level` and `message`.

LogLens uses only Python standard library. No pip install or third-party dependencies are needed.

## Get Started

First, get the project files from GitHub. Then install the program using `pip install log-lens` and run it by typing `loglens`. If you can't make it work, see docs/INSTALL.md. You probably won't need those instructions.

Follow these steps to download and run LogLens:

1. **Download the project:** On the GitHub repository page, click **Code -> Download ZIP**.
2. **Extract the files:** Unzip the downloaded file to a folder on your computer.
3. **Open a terminal:** Navigate to the extracted project folder containing `loglens.py`.
4. **Run LogLens:** Enter the following command to count Error records in the included sample CSV file:

   ```bash
   python loglens.py --file data/sample_logs.csv --level ERROR
   ```

   Expected output:

   ```text
   Records matching ERROR: 2
   ```

**Note:** Depending on your Python installation, you may need to use `python3` or `py` instead of `python`.

For detailed setup instructions, see the [Installation Guide](docs/INSTALL.md).

## Using the program

Run the following command after you have found the correct folder:

`loglens --input mylog.csv --severity error`

The software scans your log, fixes mistakes, and shows you what went wrong. You will see a number once it is finished. You can also run it on real production files without worrying about any side effects.

## Input format

The input should be a CSV file. Log files tend to have fields describing the time and what happened, but LogLens is flexible and will work with whatever columns your monitoring system uses. A small example is included somewhere in this repository.

## Questions

If something doesn't work, just contact the developers or create an issue. Make sure you describe the problem so somebody can help. This is a basic tool, so the instructions should be pretty obvious.

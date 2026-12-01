# LogLens 

LogLens is a command-line Python script that counts records in a CSV log file by log level. It is designed for undergraduate computing students and new technical interns who understand basic CSV files and have used a terminal. 

LogLens runs locally on your computer. It reads your CSV but does not modify it. It does not transmit, upload, or store data outside your computer.

## Contents

- Requirements
- Get started
- Using the program
- Input format
- Getting Help

## Requirements
- Python **3.10 or newer**
- No `pip install` and no third-party packages: LogLens uses only the Python standard library.
  
On some computers the Python launcher is `python3` or `py` instead of `python`. Use whichever works on your system.
  
## Get started

1. Download the project from GitHub. Clone the repository onto your local computer. 
2. Open a terminal and move into the cloned repository. 
3. Run LogLens on the included sample data:

   ```bash
   python loglens.py --file data/sample_logs.csv --level ERROR
   ```

   Expected output:

   ```text
   Records matching ERROR: 2
   ```

## Using the program

Run all commands from the repository root.

  ```bash
  python loglens.py --file <path-to-csv> [--level <LEVEL>]
  ```
  
  - `--file` is **required**. It is the path to your CSV file.
  - `--level` is optional. Use `INFO`, `WARN`, or `ERROR` (uppercase). If you leave it out, LogLens counts all records.
  
  To count all records:
  
  ```bash
  python loglens.py --file data/sample_logs.csv
  ```
  
  Expected output:
  
  ```text
  Records matching ALL: 6
  ```
  
  To see the valid command-line options:
  
  ```bash
  python loglens.py --help
  ```

## Input format
LogLens reads a CSV file whose header row contains these column names, spelled exactly as shown:

-  `timestamp`
-  `level`
-  `message`

Accepted values for `level` are `INFO`, `WARN`, and `ERROR`. A sample file is included at `data/sample_logs.csv`

## Getting Help

If something does not work, check the [troubleshooting section](docs/INSTALL.md#troubleshooting) of the installation guide first. If the problem continues, open an issue in this repository and describe:

- the command you ran,
- the error message you saw,
- your Python version and operating system.

Do not post private or sensitive log data publicly. Instead, describe the problem and include a sanitized, minimal CSV example.

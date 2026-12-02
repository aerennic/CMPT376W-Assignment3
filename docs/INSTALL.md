# Installing and Running LogLens

This guide explains how to get LogLens and run your first count. LogLens is a local command-line Python script that counts the records in a CSV log file by log level. For an overview, see the [README](../README.md).

## Contents

1. [Before you begin](#before-you-begin)
2. [Step 1: Get the files](#step-1-get-the-files)
3. [Step 2: Go to the repository root](#step-2-go-to-the-repository-root)
4. [Step 3: Run LogLens](#step-3-run-loglens)
5. [Troubleshooting](#troubleshooting)

## Before you begin

You'll need:

- **Python 3.10 or newer.** Check your version with:

  ```bash
  python --version
  ```

  > **Note:** On some computers the Python command is `python3` or `py` instead of `python`. Use whichever one works on your computer in every command below.

- **A CSV log file** with column headers named exactly:

  | Column      | Contents                                |
  |-------------|-----------------------------------------|
  | `timestamp` | When the event happened                 |
  | `level`     | `INFO`, `WARN`, or `ERROR` (uppercase)  |
  | `message`   | A description of the event              |

You do **not** need to install any packages. LogLens uses only the Python standard library, so there is no `pip install` step.

> **Your data stays on your computer.** LogLens reads your CSV file but does not change it, upload it, or store it anywhere else.

## Step 1: Get the files

1. Open the LogLens repository page on GitHub.
2. Click the green **<> Code** button.
3. Click **Download ZIP**.
4. Extract the ZIP file to a folder you can find again.

## Step 2: Go to the repository root

The **repository root** is the extracted folder that contains `loglens.py`. Run every LogLens command from this folder.

In your terminal, go to that folder. Replace the path with the location where you extracted the files:

```bash 
cd /path/to/loglens
```


## Step 3: Run LogLens

### Test with the sample data

Count only the `ERROR` records in the included sample file:

```bash 
python loglens.py --file data/sample_logs.csv --level ERROR
```

Expected output:

```text
Records matching ERROR: 2
```


To count all records, leave out `--level`:

```bash
python loglens.py --file data/sample_logs.csv
```

Expected output:

```text
Records matching ALL: 6
```

If your output matches, LogLens is working.

### Analyze your own file

Replace `/path/to/your-log.csv` with the location of your file:

```bash 
python loglens.py --file /path/to/your-log.csv --level ERROR
```

### Command Options

To see all command options, run:

```bash 
python loglens.py --help
```

## Troubleshooting

**"File not found" error**

- Check that you are in the repository root (the folder that contains `loglens.py`).
- Check that the path after `--file` is correct.

**LogLens reports a problem with the CSV**

- Check that the column headers are exactly `timestamp`, `level`, and `message`.
- Check that the `--level` value is `INFO`, `WARN`, or `ERROR`, in uppercase.

**The `python` command is not recognized**

- Try `python3` or `py` instead, for example:

  ```bash
  python3 loglens.py --file data/sample_logs.csv
  ```

**Still having problems?**

Report the problem with a description of:

1. The command you ran
2. The output you saw
3. Your Python version and operating system

> **Warning:** Do not post private or sensitive log data publicly. Include only a small sample with sensitive values removed.

# LogLens Guide - Installation & Use

## Introduction

These instructions are for undergraduate computing students and new technical interns who understand basic CSV files and have used a terminal, but have not used LogLens. They might not work the same way on every machine, so read through them and do what they say.

## Requirements

* **Python 3.10 or newer.**
* A CSV file containing logs from your computer or a work system.
* Does **not** require `pip install`

## How to download LogLens

Get LogLens from the GitHub website. Look for the green button and download a ZIP. Then extract it. Make sure you locate the file in the right place, because you will need the path later. Once everything is done, you run the LogLens.

## Running LogLens

First, take a CSV file from your logging system and put it in the project directory. It needs the columns `timestamp`, `level`, and `message` or the tool might fail. 

Running it is easy:

`python loglens.py --file data/sample_logs.csv --level ERROR`

Expected result:

`Records matching ERROR: 2`

For your own files:

`python loglens.py --file /Users/alex/Desktop/system-log.csv --level ERROR`

This will print results when the analysis is over. You can find the example data in the project somewhere.

## Problems and fixes

If you see a "file not found" error, make sure your files are in the right path and right name. If the software complains about the CSV, there might be unmatch with the CSV file column headers. 

If none of this works, please read the instruction again and try step by steps. Issues that still remain could be solved by opening a public GitHub issue without attaching your entire original CSV and the team will investigate for you. 

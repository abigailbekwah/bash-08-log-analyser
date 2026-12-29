# bash-08-log-analyser

Bash-08-log-analyser is a modular script built to turn thousands of raw server log entries into a clean, comprehensive traffic report in seconds.It helps to show how much traffic the server recieved, which IP addresses made the most requests and which pages returned errors.

## Problem_Statement​

The Rebase site was slow yesterday, and some students say the application page "disappeared". Nobody knows what happened. The answer is in the server log. Build loganalyse.sh to turn thousands of raw lines into a report a manager can read in one minute.

## 📌 Project Goals​

- Compute overall structural parameters quickly from any size dataset.
- Isolate targets specifically within precise log record positions without relying on loose approximations.
- Ensure absolute script stability when parsing missing, empty, or unreadable target inputs.
- Track and expose structural vulnerabilities like frequent application layer response errors.
- Construct discrete operational logic segments encapsulated completely inside independent script routines.

## Tech stack

- Bash (Linux Command-Line)
- ShellCheck (Static Analysis)
- Git & GitHub

## screenshot

![alt text](<asset/images/Screenshot From 2026-12-29 06-59-30.png>)
![alt text](<asset/images/Screenshot From 2026-12-29 06-59-44.png>)

## Features

- Instantly verify if a log file was provided.
- Safely detects the file exist and can be read.
- Employs precise regular expressions and conditional logic to categorize response groups (2xx, 3xx, 4xx, 5xx) strictly from log columns.
- Isolates top volume resource consumer pathways and client request patterns.
- Count the number of unique IP addresses.
- Accumulates payload sizes and prints total outbound network volume in Megabytes (MB) formatted to one decimal place.
- Displays the top 5 most requeted pages.
- DIsplays the top 5 pages that returned a 404 error.

## installation and setup

clone the repository

```bash
git clone https://github.com/abigailbekwah/bash-08-log-analyser.git
```

chmod +x loganalyse.sh
 ./loganalyse.sh LOGFILE
./loganalyse.sh access.log
Check script using;
A small samlpe file to check the report output
An empty log file to check the empty-file message.
A missing file to check input validation and the error exit status.
ShellCheck to check for common Bash scripting issues.

## Challenges Faced

Fixing the order of variable assignment and file validation.
Making sure the HTTP status counts were displayed from inside the correct function.
Correcting a function name so the top IP addresses section would run.
Fixing the sample log generator so it could create the requested number of lines.
Learning how to combine commands such as awk, sort, uniq and wc to analyse log data.

## 📚 What I Learnt

How to check command-line arguments and validate files.
How to use functions to organise a Bash script.
How to use awk to select information from log columns.
How to combine Linux commands to count and sort data.
How to test a script with different types of input.
Managing code tracking repositories directly from the local system terminal to streamline branch pipelines.

## Author​

Bekwah Abigail Becky

Junior bash developer

👨🏽‍💻 Email: <abigailbekwah@gmail.com>​

🌍 Based in Cameroon | Open to remote opportunities

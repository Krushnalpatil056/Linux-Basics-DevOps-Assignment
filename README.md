# Linux Basics – DevOps Assignment

This repository contains the source code, generated files, and documentation for the **Linux Basics DevOps Assignment**.

## Objective
Practise essential Linux command-line operations including file and directory management, viewing file contents, pattern searching, archiving, downloading files, managing permissions, and working with environment variables.

## Tasks Covered
1. **Creating & Renaming Files/Directories:** Created `test_dir`, added `example.txt`, and renamed it to `renamed_example.txt` using `mkdir`, `touch`, and `mv`.
2. **Viewing File Contents:** Inspected `/etc/passwd` using `cat`, `head -n 5`, and `tail -n 5`.
3. **Searching for Patterns:** Filtered lines matching `"root"` in `/etc/passwd` using `grep`.
4. **Zipping & Unzipping:** Archived `test_dir` into `test_dir.zip` and extracted it into `unzipped_dir` using `zip` and `unzip`.
5. **Downloading Files:** Downloaded web content using `wget`.
6. **Changing Permissions:** Created `secure.txt` and applied read-only permissions (`444`) for all users using `chmod`.
7. **Environment Variables:** Created and verified `MY_VAR="Hello, Linux!"` using `export`.

## Repository Contents
* `solution.sh` – Executable Bash script containing all assignment commands.
* `Linux_Basics_Krushnal_Patil_Documentation.docx` – Complete documentation with commands, explanations, and terminal screenshots.
* `test_dir/`, `test_dir.zip`, `unzipped_dir/`, `sample.txt`, `secure.txt` – Output files generated from the tasks.

## How to Run
```bash
chmod +x solution.sh
./solution.sh
```

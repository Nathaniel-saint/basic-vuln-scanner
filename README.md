# Basic Web Vulnerability Scanner

A simple educational web vulnerability scanner built for the Educ8Africa Python Capstone Project.

This tool scans a target web page for HTML forms and tests them for basic SQL injection and cross-site scripting (XSS) vulnerabilities.

## Features

- Detects HTML forms on a given page
- Tests form inputs with common SQL injection payloads
- Tests form inputs with basic reflected XSS payloads
- Reports findings in the terminal
- Optionally saves the report to a timestamped `.txt` file

## Requirements

- Python 3.8+
- `requests`
- `beautifulsoup4`

## Installation

1. Create and activate a Python virtual environment (recommended):

   ```powershell
   python -m venv venv
   .\venv\Scripts\Activate.ps1
   ```

2. Install dependencies:

   ```powershell
   pip install requests beautifulsoup4
   ```

## Usage

Run the scanner from the project directory:

```powershell
python vulnerability__scanner.py <target-url>
```

If no URL is provided as an argument, the script will prompt for one.

Example:

```powershell
python vulnerability__scanner.py https://example.com/login
```

During the scan, the tool may ask whether to save the report to a `.txt` file.

## Notes

- This project is for educational purposes only.
- Only scan websites you own or have explicit permission to test.
- Unauthorized scanning may be illegal and unethical.

## Project Structure

- `vulnerability__scanner.py` — main scanner script
- `README.md` — project documentation

## Disclaimer

This scanner is intentionally basic and does not replace professional security tools or assessments.
Use it only as a learning aid.

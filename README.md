# Chat Translator Test Automation

This repository contains the Playwright automation script to test the chat translator application.

## Prerequisites

- Python 3.10+
- Google Chrome (or Chromium via Playwright)

## Installation

1. Clone this repository.
2. Install the required Python dependencies:
   ```bash
   pip install playwright openpyxl
   ```
3. Install the Playwright browsers:
   ```bash
   playwright install
   ```

## Running the Tests

To run the automation script and process the test cases:
```bash
python test_automation.py --excel "Assignment 1 - Test cases.xlsx" --url "https://www.pixelssuite.com/chat-translator" --wait-ms 5000 --type-delay-ms 80 --slow-mo-ms 200 --save-every 1
```

The script will launch the browser, iterate through the test cases in the Excel file, input the Singlish text, and record the `Actual output` and `Status` columns automatically.

## Files
- `test_automation.py`: The main test script.
- `Assignment 1 - Test cases.xlsx`: The data sheet containing the 50 negative test cases.

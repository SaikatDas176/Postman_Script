# Newman + Allure Reporting with History Trend

This project demonstrates API test execution using Newman and report generation with Allure, including historical trend tracking across executions.

## Prerequisites

* Node.js installed
* Newman installed

```bash
npm install -g newman
```

* Allure Newman Reporter installed

```bash
npm install -g newman-reporter-allure
```

* Allure Commandline installed

```bash
npm install -g allure-commandline
```

Verify installation:

```bash
newman -v
allure --version
```

---

## Project Structure

```text
.
├── RestFul API.postman_collection.json
├── allure-results/
├── allure-report/
└── README.md
```

---

## First Execution

Run the Postman collection and generate Allure results:

```bash
newman run "RestFul API.postman_collection.json" -r cli,allure
```

Generate the report:

```bash
allure generate allure-results -o allure-report --clean
```

Open the report:

```bash
allure open allure-report
```

---

## Subsequent Executions with History Trend

To preserve execution history and trend charts, copy the previous report history before running the next execution.

### Step 1: Remove Existing Results

```bash
rmdir /S /Q allure-results
```
For linux/ MacOs
```bash
rm -rf allure-results
```

### Step 2: Create Fresh Results Directory

```bash
mkdir allure-results
```

### Step 3: Copy Previous History

```bash
xcopy /E /I /Y "allure-report\history" "allure-results\history"
```
For linux/ Mac
```bash
mkdir -p allure-results/history
cp -r allure-report/history/* allure-results/history/
```

Expected files:

```text
history.json
history-trend.json
duration-trend.json
retry-trend.json
categories-trend.json
```

### Step 4: Execute Newman Again

```bash
newman run "RestFul API.postman_collection.json" -r cli,allure
```

### Step 5: Generate Updated Report

```bash
allure generate allure-results -o allure-report --clean
```

### Step 6: Open Report

```bash
allure open allure-report
```

---

## Features

* API execution using Newman
* Allure reporting
* Historical trend tracking
* Duration trend tracking
* Categories trend tracking
* Retry trend tracking
* Pass/Fail statistics

---

## Important Notes

* The `history` folder must be copied from the previous `allure-report` into the new `allure-results` before generating the next report.
* If the history folder is not copied, trend graphs will start from scratch.
* Retry information appears in Allure only when the same test case is executed multiple times and Allure detects previous executions.

---

## Complete Workflow

### First Run

```bash
newman run "RestFul API.postman_collection.json" -r cli,allure

allure generate allure-results -o allure-report --clean

allure open allure-report
```

### Second and Later Runs

```bash
rmdir /S /Q allure-results

mkdir allure-results

xcopy /E /I /Y "allure-report\history" "allure-results\history"

newman run "RestFul API.postman_collection.json" -r cli,allure

allure generate allure-results -o allure-report --clean

allure open allure-report
```

---

## Sample Result

After multiple executions, the Allure report will display:

* History
* Trend
* Duration Trend
* Categories Trend
* Retry Trend

allowing comparison of test execution results over time.

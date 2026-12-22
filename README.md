# Code0 QA Assessment

## Project Overview

This repository contains my Quality Assurance (QA) assessment of the **Code0 VS Code Extension** using the public Express.js repository.

The purpose of this assessment was to evaluate Code0's ability to understand source code, explain application functionality, identify dependencies, and maintain accuracy across follow-up questions.

## Testing Environment

- **Product under test:** Code0 VS Code Extension
- **Extension ID:** `frigga.code0`
- **Extension Version:** 2.3.4
- **IDE:** Visual Studio Code 1.151.0
- **Operating System:** Windows
- **Repository used:** [Express.js](https://github.com/expressjs/express)

## Testing Scope

The assessment covered:

- Repository understanding and navigation
- Source code and function identification
- Request and response handling
- Middleware and routing
- Error handling
- Dependency understanding
- Follow-up question consistency
- Error detection and response accuracy

## Test Execution Summary

| Result | Count |
|---|---:|
| Passed | 16 |
| Failed | 9 |
| Blocked | 0 |
| Total | 25 |

**Overall pass rate: 64%**

The failed cases mainly identified technical inaccuracies and inconsistencies in Code0's explanations.

## Repository Structure

- `TEST_CASES.md` – 25 executed test cases and results.
- `COVERAGE_MATRIX.md` – Testing coverage details.
- `BUG_REPORTS.md` – Documented response accuracy issues.
- `ENVIRONMENT_SETUP.md` – Testing environment and setup details.
- `CODE0_USAGE_EXAMPLES.md` – Examples of actual Code0 usage.
- `FINAL_TEST_REPORT.md` – Overall testing summary and conclusions.
- `Evidence/` – Supporting screenshots.
- `Express.txt` – Express source reference.
- `Express_application_source.txt` – Application source reference.

## Bugs and Observations

Five issues were documented based on incorrect or inconsistent technical explanations produced during testing.

These findings concern response accuracy and do not claim that the Code0 extension crashed or failed at runtime.

## Conclusion

This assessment provided practical experience in testing an AI-powered VS Code extension, preparing test cases, evaluating expected and actual results, documenting defects, and maintaining testing evidence.

**Tested by:** Anjali Anapuram

**Project under test:** Code0 VS Code Extension
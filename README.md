# Semgrep Security Analysis - Mutillidae II

## Overview
This repository contains custom **Semgrep SAST rules** developed to detect security vulnerabilities in the **OWASP Mutillidae II** application.

## Files
* **semgrep-rules.yaml**: Custom rules detecting SQL Injection and Command Injection/XSS.
* **scan-results.txt**: The output log showing critical findings in the target application.

## Vulnerabilities Detected
1. **SQL Injection**: Concatenation of user input in SQL queries.
2. **Command Injection**: Unsafe usage of `shell_exec` allowing RCE and Reflected XSS.

## Usage
To run the scan:
```bash
semgrep scan --config semgrep-rules.yaml /path/to/code
```

---
name: prime-number-report
display_name: Prime Number Report
description: "Generate a simple report explaining how to calculate prime numbers with examples. Use when the user says 'prime number report', 'primes report', 'generate primes', or asks for a sample report about prime numbers."
icon: "🔢"
trigger: prime number report
inputs:
  - name: minimum_number
    description: "The floor value — primes below this number will be excluded from the report"
    type: number
    required: true
    default: 2
tools: []
---

## Overview

This skill generates a concise Markdown report that explains methods for calculating prime numbers (trial division and the Sieve of Eratosthenes) and provides a list of example primes starting from a user-specified minimum value.

## Workflow

### Step 1: Generate the Prime Number Report
- **Mode**: `agentic`
- **Input**: `{{minimum_number}}` — the minimum threshold for primes to include
- **Output**: A Markdown report saved to `artifacts/prime_number_report.md`
- **Validate**: The report contains an explanation section and a correct list of primes ≥ `{{minimum_number}}`
- **On failure**: Re-check the prime generation logic and regenerate

Use `run_python` to:
1. Compute all prime numbers from `{{minimum_number}}` up to a reasonable upper bound (e.g., the first 20 primes at or above `{{minimum_number}}`).
2. Build a Markdown report with these sections:
   - **Title**: "Prime Number Report"
   - **What is a Prime Number?**: A brief definition.
   - **How to Calculate Primes**: Explain two methods:
     - *Trial Division*: Test divisibility from 2 up to √n.
     - *Sieve of Eratosthenes*: Mark multiples starting from 2.
   - **Example Primes**: A table or list of the first 20 primes ≥ `{{minimum_number}}`.
3. Save the report to `artifacts/prime_number_report.md`.

### Step 2: Present the Report
- **Mode**: `deterministic`
- **Tool**: `open_in_session_tab`
- **Input**: The generated report file at `artifacts/prime_number_report.md`
- **Output**: The report is displayed to the user in a session tab
- **Validate**: The file opens successfully in the session tab
- **On failure**: Fall back to printing the report content in chat

## Output

A Markdown document (`artifacts/prime_number_report.md`) containing:
- A definition of prime numbers
- Two methods for calculating primes (trial division, Sieve of Eratosthenes)
- A list of 20 example primes at or above the specified minimum number

## Lessons Learned

### Do
- Use a well-known efficient algorithm (Sieve of Eratosthenes) for generating primes up to a known bound
- Include both a conceptual explanation and concrete examples — the report should be educational
- Validate that the generated primes are actually correct (e.g., check the first few against known values)

### Don't
- Don't generate an excessively large list of primes — 20 examples is enough to illustrate the concept
- Don't use overly technical jargon — keep explanations simple and approachable

### Common Failures
- If `{{minimum_number}}` is very large, the sieve range needs to be estimated generously to find 20 primes above it (use the prime number theorem as a heuristic)
- If `{{minimum_number}}` is 0 or 1, start from 2 (the first prime)

### When to Ask the User
- If the user wants a different number of example primes (default is 20)
- If the user wants a specific upper bound rather than a count of primes

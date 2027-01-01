# Chatbot Error Analysis

> A research report on response-quality failures in a customer support AI chatbot, prepared as part of a **NEXLEVR** internship task.

## Overview

This repository documents a review of three real customer support chat sessions with an AI chatbot. Each session represents a distinct post-purchase issue (product damage, a missing delivery, and a duplicate payment), and in every case the chatbot failed to resolve the customer's actual problem.

The analysis identifies specific errors — incomplete answers, lost context, unsupported claims, and repeated/looping replies — marks them directly on the chat transcripts, and rates their severity.

## Contents

| File | Description |
| --- | --- |
| [`docs/REPORT.md`](docs/REPORT.md) | Full research report: objective, method, case-by-case observations, analysis, and recommendations |
| `images/` | Annotated chat screenshots, with each error boxed and numbered in red |

## Cases Reviewed

1. **Damaged item with the tag removed** — the chatbot never addressed the customer's actual question and looped back to offering an advisor after it was declined.
2. **Marked delivered but not received** — the chatbot claimed it could not locate the order before the customer had even provided identifying information.
3. **Payment deducted twice** — the chatbot gave an identical, unrelated reply to the same question twice in a row.

## Key Findings

- The chatbot appears to follow fixed response scripts rather than tracking conversation context.
- Follow-up questions are frequently misread as new, unrelated requests.
- Failed searches and handovers are reported without a clear explanation or next step for the customer.

See [`docs/REPORT.md`](docs/REPORT.md) for the full write-up, including a severity-rated error table for each case and improvement recommendations.

## Author

Syeda Javeria Ahmad — BS Cyber Security, UMT Lahore
Prepared under the **NEXLEVR** internship program.

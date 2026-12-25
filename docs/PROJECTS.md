# Project tracker

Every public project, in one place. **Last reviewed: 25 December 2026.** The "last change" and "checks" badges update by themselves; the rest is edited by hand.

## Active

| Project | Last change | Checks | Try it | Documentation |
|:--|:--|:--|:--|:--|
| [Evidence-Grounded RAG](https://github.com/Nithish-kumar-git/evidence-grounded-rag) | ![Last change](https://img.shields.io/github/last-commit/Nithish-kumar-git/evidence-grounded-rag?label=&color=17233d) | ![Checks](https://github.com/Nithish-kumar-git/evidence-grounded-rag/actions/workflows/ci.yml/badge.svg?branch=main) | [Live demo](https://evidence-grounded-rag-liard.vercel.app/) | [Handoff](https://github.com/Nithish-kumar-git/evidence-grounded-rag/blob/main/docs/PROJECT_HANDOFF.md) · [Changelog](https://github.com/Nithish-kumar-git/evidence-grounded-rag/blob/main/CHANGELOG.md) |
| [Finora](https://github.com/Nithish-kumar-git/family-finance-tracker) | ![Last change](https://img.shields.io/github/last-commit/Nithish-kumar-git/family-finance-tracker?label=&color=17233d) | ![Checks](https://github.com/Nithish-kumar-git/family-finance-tracker/actions/workflows/ci.yml/badge.svg?branch=main) | [Live demo](https://scintillating-donut-a597ff.netlify.app/) | [Handoff](https://github.com/Nithish-kumar-git/family-finance-tracker/blob/main/docs/PROJECT_HANDOFF.md) · [Changelog](https://github.com/Nithish-kumar-git/family-finance-tracker/blob/main/CHANGELOG.md) |
| [Faculty Workload Management System](https://github.com/Nithish-kumar-git/fwms-workload-system) | ![Last change](https://img.shields.io/github/last-commit/Nithish-kumar-git/fwms-workload-system?label=&color=17233d) | ![Checks](https://github.com/Nithish-kumar-git/fwms-workload-system/actions/workflows/ci.yml/badge.svg?branch=main) | [Synthetic demo](https://fwms-recruiter-demo.vercel.app/) | [Handoff](https://github.com/Nithish-kumar-git/fwms-workload-system/blob/main/docs/PROJECT_HANDOFF.md) · [Changelog](https://github.com/Nithish-kumar-git/fwms-workload-system/blob/main/CHANGELOG.md) |
| [Chit Fund Analytics](https://github.com/Nithish-kumar-git/chitfund-analytics) | ![Last change](https://img.shields.io/github/last-commit/Nithish-kumar-git/chitfund-analytics?label=&color=17233d) | ![Checks](https://github.com/Nithish-kumar-git/chitfund-analytics/actions/workflows/ci.yml/badge.svg?branch=main) | [App, sign-in required](https://chitfund-analytics.vercel.app/) | [Handoff](https://github.com/Nithish-kumar-git/chitfund-analytics/blob/main/docs/PROJECT_HANDOFF.md) · [Changelog](https://github.com/Nithish-kumar-git/chitfund-analytics/blob/main/CHANGELOG.md) |
| [Portfolio](https://github.com/Nithish-kumar-git/Nithish-Portfolio) | ![Last change](https://img.shields.io/github/last-commit/Nithish-kumar-git/Nithish-Portfolio?label=&color=17233d) | No automated checks | [Site](https://nithish-portfolio-seven.vercel.app/) | [Handoff](https://github.com/Nithish-kumar-git/Nithish-Portfolio/blob/main/docs/PORTFOLIO_HANDOFF.md) · [Changelog](https://github.com/Nithish-kumar-git/Nithish-Portfolio/blob/main/CHANGELOG.md) |

## Complete

| Project | Last change | Checks | Try it | What it is |
|:--|:--|:--|:--|:--|
| [Home Budget](https://github.com/Nithish-kumar-git/Expenses-tracker) | ![Last change](https://img.shields.io/github/last-commit/Nithish-kumar-git/Expenses-tracker?label=&color=17233d) | ![Checks](https://github.com/Nithish-kumar-git/Expenses-tracker/actions/workflows/ci.yml/badge.svg?branch=main) | [Open the app](https://nithish-kumar-git.github.io/Expenses-tracker/) | A browser-only income and expense tracker |
| [UPI Transaction Flow](https://github.com/Nithish-kumar-git/upi-transaction-flow-analysis) | ![Last change](https://img.shields.io/github/last-commit/Nithish-kumar-git/upi-transaction-flow-analysis?label=&color=17233d) | None (a document) | [Read it](https://github.com/Nithish-kumar-git/upi-transaction-flow-analysis#readme) | A requirements study of UPI payments |

## Archived

Read-only, kept for reference.

| Repository | What it is |
|:--|:--|
| [vaccine-reminder-system](https://github.com/Nithish-kumar-git/vaccine-reminder-system) | Fork of a [team project](https://github.com/Mugilan-44/vaccine-reminder-system) I worked on |
| [Kanakku](https://github.com/Nithish-kumar-git/Kanakku) | Placeholder for a Tamil voice bookkeeping idea; no application code |
| [aiiot-womens-safety](https://github.com/Nithish-kumar-git/aiiot-womens-safety) | Empty repository |

## What has been checked, and what has not

| Project | Latest recorded tests | Known limits |
|:--|:--|:--|
| Evidence-Grounded RAG | 96 backend, 16 frontend, and 6 against a real pgvector database. Hosted demo checked by hand with live Gemini on 25 December 2026. | Answer quality has not been measured at scale. A matching quote does not prove an answer is right. |
| Finora | 191 frontend and 101 backend, 24 December 2026. | Personal cloud sync is not connected. The demo assistant does not see your edits. |
| FWMS | Security, final approval and allocation tests pass on every change, 22 December 2026. | The dependency check is red: Pillow has a published advisory with no fixed release. FWMS does not call the affected function. Some older database tests are out of date. |
| Chit Fund Analytics | 502 passed and 17 placeholders skipped, 21 December 2026. | Not production-ready financial software. Sign-in and row-level security have not been tested together end to end. |
| Home Budget | Runs on every change. | Data lives in one browser. Clearing browser data deletes it. |

## Keeping this current

1. When a project is released, update its `CHANGELOG.md` and `docs/PROJECT_HANDOFF.md`.
2. If its status, tests or limits changed, update this page and the review date.
3. This page is public: list public repositories only, and keep security notes and credentials out.

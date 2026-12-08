# R-anything-llm-01 — inventory and proposed plan

Checked 2026-12-08 against `cryptonomicsed-byte/anything-llm` branch `master` (commit `98674b0b`) and parent `Mintplex-Labs/anything-llm` `master`.

This note is the inventory and the plan. It does not change the app. Bino still has to approve it before the checklist row is ticked. This pull request must not be merged as a product change until that approval.

## Inventory

| Fact | What was checked |
| --- | --- |
| What it is | AnythingLLM 1.20.0. A local-first workspace to chat with your own documents, with agents and more than one user. |
| Language | JavaScript (`package.json` has `"type": "module"`). Node `v24.22.2` (`.nvmrc`). Root engines say Node 18 or newer. |
| License | MIT. Author on the package file: Timothy Carambat (Mintplex Labs). |
| Fork | `cryptonomicsed-byte/anything-llm` is a fork of `Mintplex-Labs/anything-llm`. Compare on 2026-12-08: ahead 0, behind 0, identical. Only branch: `master`. No open pull requests. Issues are turned off on the fork. |
| Root scripts | `yarn dev` runs server, frontend, and collector together. Tests: Jest. Lint walks server, frontend, and collector. |

Three apps sit side by side. Yarn is used inside each one.

| Folder | Package name | Role |
| --- | --- | --- |
| `server` | `anything-llm-server` 1.20.0 | API, Prisma database, jobs, models. 79 runtime dependencies. |
| `frontend` | `anything-llm-frontend` | Browser app (Vite). Icons, i18n, and the chat UI live here. |
| `collector` | `anything-llm-document-collector` | Turns files, links, and raw text into documents the server can use. |

Also at the root, not opened file by file in this pass: `docker`, `cloud-deployments`, `extras`, `.github`, `.devcontainer`, `browser-extension`, `embed`.

## Proposed plan

1. Keep this fork equal to upstream until Bino names one fork-only change. There is no fork-only code today, so inventing a feature here would be a guess.
2. After that name exists, do the change on its own branch, with the existing root lint and the tests that cover the touched app (`server`, `frontend`, or `collector`).
3. Do not merge, do not tick `R-anything-llm-01`, and do not touch deploy, secrets, or money from this row.

## Owner choice (not guessed)

The next product change is Bino's. This document only records that the fork matches upstream and that the first real code change waits on that choice.

## Evidence

- GitHub compare `Mintplex-Labs:master...cryptonomicsed-byte:master`: identical, 0 files.
- Root `package.json` version `1.20.0`, scripts listed above.
- Latest commit on the fork at check time: `98674b0b` (upstream, 2026-12-08).

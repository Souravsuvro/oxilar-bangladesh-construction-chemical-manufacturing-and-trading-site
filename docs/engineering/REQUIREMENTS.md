# Requirements completion register — oxilar-bangladesh-construction-chemical-manufacturing-and-trading-site

| Field | Value |
|---|---|
| Repository | [Souravsuvro/oxilar-bangladesh-construction-chemical-manufacturing-and-trading-site](https://github.com/Souravsuvro/oxilar-bangladesh-construction-chemical-manufacturing-and-trading-site) |
| Default branch | `main` |
| Visibility | public |
| Primary language | TypeScript |
| Last push seen | 2026-12-07 |
| Audit date | 2026-12-27 |
| Auditor | Requirements pass under the github-ops rules. Tree, README, and open PRs. Not a runtime test. |
| Source of truth | This file for scope. Existing non-boilerplate `AGENTS.md` / `CLAUDE.md` / `PLANNING.md` still win on contributor mechanics. |

## Purpose

Marketing and RFQ site for Oxilar Bangladesh, construction chemicals manufacturer. Production domain oxilarbd.com. Established 6 September 2019. Slogan: For Better Future.

- **Live:** https://oxilarbd.com
- **Host:** Vercel (`vercel.json`).
- **Stack evidence:** TypeScript app (src, server, migrations). Sandbox-boilerplate AGENTS.md is NOT product scope.
- **GitHub description:** Preview: https://oxilar-bangladesh-stag-git-aae63c-sourav-sarker-suvras-projects.vercel.app / Production: https://oxilarbd.com / Constructio

## How a human or an agent must use this file

1. Do not start work that has no requirement ID below.
2. If the task is missing, add a requirement with status `NOT_STARTED` in the same PR, before the code.
3. Do not move a requirement to `DONE` without evidence (path, test command, or URL).
4. Status values: `DONE`, `PARTIAL`, `NOT_STARTED`, `FROZEN`, `OUT_OF_SCOPE`, `OPEN`, `UNVERIFIED`.
5. `OPEN` means an existing branch or pull request already tracks it. Do not start a second solution.
6. Do not merge to the default branch unless the owner explicitly says to merge.
7. Bot branches are not product branches: `dependabot/*`, `imgbot`, `gh-pages`. Never commit product work onto them.

## Branches at audit time

Human or long-lived branches (this register is committed here):

- `main` **(default)**
- `souravsuvro-build-oxilar-manufacturing-site`
- `vercel/install-and-configure-vercel-w-z3ol9d`

Bot or publish branches (left untouched on purpose):

- `dependabot/npm_and_yarn/npm_and_yarn-41d2db31bb`

## Open pull requests (do not merge from a docs pass)

- #8 Bump minimatch from 11.0.9 to 11.0.10 in the npm_and_yarn group across 1 directory (`dependabot/npm_and_yarn/npm_and_yarn-41d2db31bb` → `main`)

## Register

### REQ-OX-001 — Company facts are frozen

- **Status:** `DONE`
- **Priority:** P0
- **Statement:** The site shall describe Oxilar Bangladesh as an independent manufacturer, marketer, and supplier of construction chemicals and waterproofing. Plant: Kalampur, Dhamrai, Dhaka. Office: 31/1 Babar Road, Mohammadpur. Email oxilarbangladesh@gmail.com. WhatsApp and voice 01826736886. Dealership and HR 01960198313. It is not affiliated with Filament Group.
- **Rationale:** README states the facts and the non-affiliation.
- **Acceptance:**
  - [x] README records address, phones, email, and the Filament disclaimer
- **Evidence:** README.md.
- **Stop rule:** Do not restore filamentbd.com links. Do not invent extra plants.

### REQ-OX-002 — Audiences

- **Status:** `PARTIAL`
- **Priority:** P0
- **Statement:** The site shall serve civil engineers (TDS, dosage calculators, RFQ basket), procurement (pack sizes, lab references, WhatsApp), dealers (B2B path), and job seekers (`/careers`).
- **Rationale:** README audience table.
- **Acceptance:**
  - [x] README lists the four audiences
  - [ ] Routes not re-clicked in this audit
- **Evidence:** README.md What the site is for.
- **Stop rule:** Do not turn this into a consumer shop or a game.

### REQ-OX-003 — Ignore sandbox AGENTS.md as product law

- **Status:** `OPEN`
- **Priority:** P0
- **Statement:** Any AGENTS.md that tells the editor to 'ship a playable demo' inside an app-builder sandbox shall not define this site. Product scope is this register plus README.
- **Rationale:** The committed AGENTS.md is a copy of a generic sandbox contract and will pull the next agent off the chemical catalogue.
- **Acceptance:**
  - [x] AGENTS.md content matches the app-builder boilerplate
  - [x] This commit replaces that boilerplate with a pointer
- **Evidence:** AGENTS.md before this commit.
- **Stop rule:** Do not reintroduce the sandbox AGENTS.md. Do not add scoring, levels, or a fake product catalogue.

## Toolchain — what is allowed to touch this repository

These tools are connected to the owner. They are not all in scope here.

| Tool | Rule for this repo |
|---|---|
| GitHub (`github-ops`) | Source of truth. Read this register before editing. Do not merge to the default branch, force-push, delete branches, or close issues without an explicit instruction. |
| Python PEP 8 reviewer | Does not apply. Do not reformat this repo with PEP 8 or Black. |
| Vercel | In use (`vercel.json` or a known production URL). Do not add a second host. |
| Netlify | Not evidenced. Do not add Netlify beside an existing host. |
| Figma | Design reference only if a file URL is already in the repo. Do not redesign the UI from a blank file. |
| HyperFrames by HeyGen | Video only if a requirement ID in this register asks for video. |
| Metricool, Canva, Gamma | Marketing side-tools. Do not import their exports as application source, and do not put client tokens in git. |
| Whop | Not a payment rail unless a requirement names Whop. |
| ClickUp, Excalidraw, Google Drive | Notes, diagrams, and assets. They do not override this register. Do not dump Drive folders into the repo. |
| Wix | Only if this register or `wix.config.json` / `wix-blocks/` says this is a Wix app. |

If a tool is not named by a requirement, leave it alone.

## Verification note

This audit did not install dependencies, run test suites, or click through production. `DONE` means the repository already documents or contains the artifact. `PARTIAL` means the contract is written and the behavior was not re-executed. Re-check before telling a client the feature is finished.

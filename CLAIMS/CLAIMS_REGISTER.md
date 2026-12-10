# Claims Register

**ID:** TC-REG-001
**Status:** DRAFT
**Owner:** Justin Grimes

The only source of numbers & statements Town_Crier may use in public. If it is not here, it is not said.

## How to read it

| Status | Meaning |
| :--- | :--- |
| `VERIFIED` | Read from a public source on the date shown. Anyone can re-check it. |
| `SOURCED` | Stated by a product's own documentation. Not independently counted or tested. |
| `HEDGED` | True only with the wording in the *Say it like this* column. |
| `PENDING` | A security or privacy claim. Not used until Purple_Team clears it against its records. |
| `RETIRED` | No longer true, or no longer used. Kept so the number is never reused. |

*Cleared by* holds the Purple_Team record that cleared a security or privacy claim. Town_Crier uses the wording that record allows, word for word. Claims that make no such promise read `n/a`.

A number older than 31 days is re-checked before it is used. Figures that move, such as stars & pulls, are always quoted with their date.

## Claims

| ID | Claim | Say it like this | Evidence | Checked | Status | Cleared by |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| CLM-0001 | HRConvert2 has 1,406 GitHub stars. | "1,406 stars on GitHub" | GitHub API, `zelon88/HRConvert2`, `stargazers_count` | 2026-12-10 | `VERIFIED` | n/a |
| CLM-0002 | HRConvert2 has 82 forks. | "82 forks" | GitHub API, `forks_count` | 2026-12-10 | `VERIFIED` | n/a |
| CLM-0003 | HRConvert2 has 23 releases. The latest is v4.4.3, published 2026-12-09. | "23 releases, the latest on 9 Dec 2026" | GitHub API, releases | 2026-12-10 | `VERIFIED` | n/a |
| CLM-0004 | HRConvert2 is licensed GPL-3.0. | "Free software under the GPLv3" | GitHub API, `license`; the `LICENSE` file | 2026-12-10 | `VERIFIED` | n/a |
| CLM-0005 | HRConvert2 has been developed in the open since February 2018. | "In the open since 2018" | GitHub API, `created_at` is 2018-02-24 | 2026-12-10 | `VERIFIED` | n/a |
| CLM-0006 | Docker Hub shows 50K+ pulls for the HRConvert2 image. | "Docker Hub shows 50K+ pulls" | [hub.docker.com/r/zelon88/hrconvert2](https://hub.docker.com/r/zelon88/hrconvert2). The page does not say what the count covers. | 2026-12-10 | `HEDGED` | n/a |
| CLM-0007 | HRConvert2 has 10 published security advisories, dated 4 May to 10 Nov 2026: 2 critical, 3 high, 3 medium & 2 low. Each was fixed. | "10 published advisories this year, each fixed & written up in public" | GitHub API, repository security advisories | 2026-12-10 | `VERIFIED` | n/a |
| CLM-0008 | HRConvert2 handles 530+ formats. | "530+ formats" | HRConvert2 README. Not independently counted. | 2026-12-10 | `SOURCED` | n/a |
| CLM-0009 | HRConvert2 ships in 26 languages. | "26 languages" | HRConvert2 README. Not independently counted. | 2026-12-10 | `SOURCED` | n/a |
| CLM-0010 | HRConvert2 runs on a Raspberry Pi. | "Runs on a Raspberry Pi" | HRConvert2 README, hardware row: Raspberry Pi Model B+. Not tested by Town_Crier. | 2026-12-10 | `SOURCED` | n/a |
| CLM-0011 | Every converter that parses an upload runs in a bubblewrap sandbox with no network. | Not yet. It must carry its condition: the README says the Docker image needs `SYS_ADMIN` to build the sandbox. | HRConvert2 README. Purple_Team's Quality Manual treats the sandbox as the security boundary. | 2026-12-10 | `PENDING` | pending |
| CLM-0012 | HRConvert2 uses no cookies, no database, no CDN, no analytics & no telemetry. | Not yet. The README also describes optional accounts, so the exact wording needs clearing. | HRConvert2 README | 2026-12-10 | `PENDING` | pending |
| CLM-0013 | Purple_Team is public: a Quality Manual, 7 SOPs, 3 work instructions, 15 nonconformance reports, 3 CAPAs & 3 audits. | "Our quality system is public, with its failures written down" | [Purple_Team repository](https://github.com/zelon88/Purple_Team) tree. Counts move; quote them with the date. | 2026-12-10 | `VERIFIED` | n/a |
| CLM-0014 | HonestRepair Software was formerly Honest PC Repair. | "Honest PC Repair is now HonestRepair Software" | The Owner, announced 2026-12-08 | 2026-12-10 | `SOURCED` | n/a |

## Words we do not use

*Unhackable*, *secure*, *military-grade*, *enterprise-grade*, *trusted by* (without permission), *thousands of users*, *50,000 downloads* & any count of people. We have pulls, stars & forks, & we call them that.

## Adding a claim

1. Add a row with the next free `CLM-` number. Never reuse one.
2. Name a source anyone can open, & the date you read it.
3. Write the exact wording it allows.
4. If it is about what the software does or does not do for security or privacy, mark it `PENDING` & stop. Purple_Team clears it.

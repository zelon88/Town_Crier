# Claims Register

**ID:** TC-REG-001
**Status:** EFFECTIVE
**Owner:** Justin Grimes

This register has been `EFFECTIVE` since 2026-12-11, when the Owner approved it. That approves the register as the one place claims live. It clears no claim: each claim still carries its own status below, & a `PENDING`, `SUSPENDED` or `RETIRED` claim is not used.

The only source of numbers & statements Town_Crier may use in public. If it is not here, it is not said.

## How to read it

| Status | Meaning |
| :--- | :--- |
| `VERIFIED` | Read from a public source on the date shown. Anyone can re-check it. |
| `SOURCED` | Stated by a product's own documentation. Not independently counted or tested. |
| `STATED` | The Owner told us this about his own work, offer or contact details. We cannot check it. Quote it as his statement, & ask him again if it is older than 31 days. |
| `HEDGED` | True only with the wording in the *Say it like this* column. |
| `PENDING` | A security or privacy claim. Not used until Purple_Team clears it against its records. |
| `CLEARED` | A security or privacy claim Purple_Team has cleared. Use the wording in its record, word for word. Check the record's status on the day you use it. |
| `SUSPENDED` | Its Purple_Team record is suspended or has lapsed. The claim comes down from every public page until the record is `CLEARED` again. |
| `RETIRED` | No longer true, or no longer used. Kept so the number is never reused. |

*Cleared by* holds the Purple_Team record that cleared a security or privacy claim. Town_Crier uses the wording that record allows, word for word. Claims that make no such promise read `n/a`.

A number older than 31 days is re-checked before it is used. Figures that move, such as stars & pulls, are always quoted with their date.

## Claims

| ID | Claim | Say it like this | Evidence | Checked | Status | Cleared by |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| CLM-0001 | HRConvert2 has 1,407 GitHub stars. | "1,407 stars on GitHub" | GitHub API, `zelon88/HRConvert2`, `stargazers_count` | 2026-12-18 | `VERIFIED` | n/a |
| CLM-0002 | HRConvert2 has 82 forks. | "82 forks" | GitHub API, `forks_count` | 2026-12-18 | `VERIFIED` | n/a |
| CLM-0003 | HRConvert2 has 25 releases. The latest is v4.4.7, published 2026-12-18. | "25 releases, the latest on 18 Dec 2026" | GitHub API, releases | 2026-12-18 | `VERIFIED` | n/a |
| CLM-0004 | HRConvert2 is licensed GPL-3.0. | "Free software under the GPLv3" | GitHub API, `license`; the `LICENSE` file | 2026-12-10 | `VERIFIED` | n/a |
| CLM-0005 | HRConvert2 has been developed in the open since February 2018. | "In the open since 2018" | GitHub API, `created_at` is 2018-02-24 | 2026-12-10 | `VERIFIED` | n/a |
| CLM-0006 | Docker Hub shows 50K+ pulls for the HRConvert2 image. | "Docker Hub shows 50K+ pulls" | [hub.docker.com/r/zelon88/hrconvert2](https://hub.docker.com/r/zelon88/hrconvert2). The page does not say what the count covers. | 2026-12-10 | `HEDGED` | n/a |
| CLM-0007 | HRConvert2 has 10 published security advisories, dated 4 May to 10 Nov 2026: 2 critical, 3 high, 3 medium & 2 low. Each was fixed. | "10 published advisories this year, each fixed & written up in public" | GitHub API, repository security advisories | 2026-12-10 | `VERIFIED` | n/a |
| CLM-0008 | HRConvert2 handles 530+ formats. | "530+ formats" | HRConvert2 README. Not independently counted. | 2026-12-10 | `SOURCED` | n/a |
| CLM-0009 | HRConvert2 ships in 26 languages. | "26 languages" | HRConvert2 README. Not independently counted. | 2026-12-10 | `SOURCED` | n/a |
| CLM-0010 | HRConvert2's README lists a Raspberry Pi Model B+ as its minimum hardware. | "Its README lists a Raspberry Pi Model B+ as the minimum hardware" | HRConvert2 README, requirements table, *Minimum* column, *Hardware* row. Not tested by Town_Crier. The Docker Hub page does not show which CPU architectures the image is built for, so nothing here says the Docker image runs on a Pi. | 2026-12-18 | `HEDGED` | n/a |
| CLM-0011 | HRConvert2 runs its file converters in a bubblewrap sandbox, & the Docker image needs `--cap-add SYS_ADMIN` to build it. | "HRConvert2 runs its file converters inside a bubblewrap sandbox. A server that cannot build the sandbox refuses those conversions by default. In Docker, start the container with `--cap-add SYS_ADMIN` so it can build the sandbox. Without it, most converters are refused & the rest run unprotected, with a warning." Publish it whole: the Docker condition is part of the claim. | [Purple_Team CLR-0001](https://github.com/zelon88/Purple_Team/blob/main/RECORDS/CLEARANCES/CLR-0001.md), checked against the HRConvert2 version the record names. Barred wording is in the record. | 2026-12-10 | `CLEARED` | CLR-0001 |
| CLM-0012 | HRConvert2 uses no cookies, no database, no CDN, no analytics & no telemetry. | "HRConvert2 uses no cookies, no database, no CDN, no analytics & no telemetry. Its optional accounts sign in without cookies." | [Purple_Team CLR-0002](https://github.com/zelon88/Purple_Team/blob/main/RECORDS/CLEARANCES/CLR-0002.md), checked against the HRConvert2 version the record names. Barred wording is in the record. | 2026-12-10 | `CLEARED` | CLR-0002 |
| CLM-0013 | Purple_Team is public: a Quality Manual, 7 SOPs, 3 work instructions, 15 nonconformance reports, 3 CAPAs & 3 audits. | "Our quality system is public, with its failures written down" | [Purple_Team repository](https://github.com/zelon88/Purple_Team) tree. Counts move; quote them with the date. | 2026-12-10 | `VERIFIED` | n/a |
| CLM-0014 | HonestRepair Software was formerly Honest PC Repair. | "Honest PC Repair is now HonestRepair Software" | The Owner, announced 2026-12-08 | 2026-12-10 | `SOURCED` | n/a |
| CLM-0015 | HRConvert2 converts 3D models. It reads OBJ, FBX, glTF, GLB, STL, PLY, OFF, 3DS & Collada, & writes those plus X3D, CTM, 3MF, X, DXF & WRL. | "Converts 3D models: STL, OBJ, FBX, glTF & more in, & those plus 3MF & DXF out" | HRConvert2 README, *3D Models* row of the format table. 3MF & DXF are written, not read. Not tested by Town_Crier. | 2026-12-18 | `SOURCED` | n/a |
| CLM-0016 | HRConvert2 runs as a Docker image, or installs directly on Debian or Ubuntu. | "A Docker image, or a direct install on Debian or Ubuntu" | HRConvert2 README, install sections | 2026-12-10 | `SOURCED` | n/a |
| CLM-0017 | On 7 Mar 2025 the FBI's Denver office warned that agents were increasingly seeing criminals use free online document converters to load malware, including ransomware, onto victims' computers. | "In March 2025 the FBI's Denver office warned that criminals use free online document converters to load malware" | [FBI Denver, *FBI Denver Warns of Online File Converter Scam*](https://www.fbi.gov/contact-us/field-offices/denver/news/fbi-denver-warns-of-online-file-converter-scam), 2025-03-07 | 2026-12-10 | `VERIFIED` | n/a |
| CLM-0018 | Cybernews researchers reported two online PDF sites exposing 89,062 uploaded files through an open cloud storage bucket, as of their 2024 report. | "In 2024, researchers at Cybernews found two online PDF sites leaking 89,062 uploaded files" | [Cybernews, *Online PDF maker leaks user-uploaded documents*](https://cybernews.com/security/online-pdf-maker-leaks-user-documents/). The count is as of that report. | 2026-12-10 | `VERIFIED` | n/a |
| CLM-0019 | OWASP's cheat sheet on server-side document & media rendering recommends a throwaway sandbox for each conversion. | "OWASP recommends a throwaway sandbox for every conversion" | [OWASP, *Server-Side Document and Media Rendering Cheat Sheet*](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Document_and_Media_Rendering_Cheat_Sheet.html) | 2026-12-10 | `VERIFIED` | n/a |
| CLM-0020 | In 2018 CERT/CC documented Ghostscript `-dSAFER` sandbox bypasses that could let a remote, unauthenticated attacker run commands on a vulnerable system. | "In 2018 CERT/CC documented Ghostscript sandbox bypasses that could allow remote command execution" | [CERT/CC VU#332928](https://kb.cert.org/vuls/id/332928) | 2026-12-10 | `VERIFIED` | n/a |
| CLM-0021 | The US Department of Education publishes guidance for schools on protecting student privacy when using online educational services, last updated February 2014. | "The US Department of Education publishes guidance for schools on student privacy & online services" | [studentprivacy.ed.gov guidance](https://studentprivacy.ed.gov/resources/protecting-student-privacy-while-using-online-educational-services-requirements-and-best) | 2026-12-10 | `VERIFIED` | n/a |
| CLM-0022 | HRConvert2's quality system is Purple_Team's Quality Manual, which includes a map to ISO 9001:2015 & AS9100D. | "A Quality Manual that maps to ISO 9001 & AS9100D. It is a map, not a certificate." | Purple_Team `QUALITY_MANUAL.md`, section 6, *ISO 9001:2015 & AS9100D map*. The manual calls it a map. Town_Crier has seen no certificate, & none is claimed. | 2026-12-10 | `HEDGED` | n/a |
| CLM-0023 | HRConvert2's dependencies are approved in a written manifest, & the approvals are renewed each year. | "Its dependencies are approved in a written manifest, & the approvals are renewed each year" | HRConvert2 README (the manifest is the authoritative list); Purple_Team `WO-0003`, which renews every approval before 2027-01-01. The renewal was open on 2026-12-10. Do not say *audited*, *fully audited* or *verified*. | 2026-12-10 | `HEDGED` | n/a |
| CLM-0024 | HRConvert2 documents its error messages in a catalogue. | "It documents its error messages in a catalogue" | HRConvert2 `Documentation/ERROR_DESCRIPTIONS.txt`. Not read in full. Do not say *all* or *every*. | 2026-12-10 | `HEDGED` | n/a |
| CLM-0025 | HRConvert2's installer sets up its dependencies, storage, AppArmor profile, PHP & systemd units, & it has commands that repair permissions & configuration. | "An installer that sets up its dependencies, storage, AppArmor profile, PHP & systemd units, & commands that repair permissions & configuration" | HRConvert2 README, install section & the `convertCore.php` command list (`-fp`, `--config --repair`). Not tested by Town_Crier. | 2026-12-10 | `SOURCED` | n/a |
| CLM-0026 | HRConvert2's README says to install it where only root can change it. | "Its README tells you to install it where only root can change it" | HRConvert2 README, install section. Say what the README tells you to do. Do not say the install is *secure* or *completely* anything. | 2026-12-10 | `HEDGED` | n/a |
| CLM-0027 | HRConvert2's `.github/FUNDING.yml` points to GitHub Sponsors for zelon88. | "HRConvert2's funding file points to GitHub Sponsors" | HRConvert2 `.github/FUNDING.yml`, line `github: [zelon88]`, read 2026-12-11. The README lists no payment link, so do not say the repository lists payment links. Whether the Sponsors profile is live is not checked. | 2026-12-11 | `VERIFIED` | n/a |
| CLM-0028 | HRConvert2's development is AI-assisted. Purple_Team's WI-002 names the Claude models qualified to write its code, & Purple_Team's quality records are public. | "Development is AI-assisted, under written procedures, & the quality records are public" | [Purple_Team WI-002](https://github.com/zelon88/Purple_Team/blob/main/WI/WI-002_QUALIFIED_MODELS.md), `EFFECTIVE`, & [AGENTS.md](https://github.com/zelon88/Purple_Team/blob/main/AGENTS.md). Say it wherever a community asks about AI, & wherever its rules ask for a disclosure. | 2026-12-11 | `VERIFIED` | n/a |
| CLM-0029 | The Owner offers paid setup & support for HRConvert2: installing it on a server, & help when it breaks. | "I do setup & support" | The Owner, 2026-12-11, in the *Work with me* page. No price, client, customer count or response time. | 2026-12-11 | `STATED` | n/a |
| CLM-0030 | The Owner is paid for this work by invoice, through Cash App or Venmo, at any amount. | "I send an invoice through Cash App or Venmo. Small jobs are fine." | The Owner, 2026-12-11. Both services ask a seller to use their business profile or account (Venmo's user agreement, Cash App's help centre); that is the Owner's to arrange. Never publish a handle, the EIN or any account number. | 2026-12-11 | `STATED` | n/a |
| CLM-0031 | The Owner's address for work enquiries is zelon88@gmail.com. | "Email zelon88@gmail.com" | The Owner, 2026-12-11. | 2026-12-11 | `STATED` | n/a |

## Words we do not use

*Unhackable*, *secure*, *military-grade*, *enterprise-grade*, *trusted by* (without permission), *thousands of users*, *50,000 downloads* & any count of people. We have pulls, stars & forks, & we call them that.

*FERPA compliant*, *HIPAA compliant*, *GDPR compliant* & *certified*. Whether an organisation complies is its own decision, & its counsel's. We say what the software is & does, & never that it makes a school or a clinic compliant.

*Funded by GitHub*, *selected for*, *accepted into* & *backed by* the GitHub Secure Open Source Fund, until GitHub has said so in writing & the Owner has approved the wording.

The Owner's EIN, any tax or account number, & any payment handle. They never appear in a Town_Crier file or a draft.

*Independently audited* & *audited by experts*. Purple_Team audits our own work. An outside review is a plan, not a fact.

## Clearances lapse

A clearance is checked against the version its record names. Purple_Team's records say it ends in three ways:

- A release does not re-confirm it. It lapses when that release is pushed.
- An open NCR or hold contradicts it. It is suspended until that record closes.
- On 1 January each year.

Before any post, email or application uses a `CLEARED` claim, open its record. If it is not `CLEARED`, the claim comes down & its status here becomes `SUSPENDED`.

## Adding a claim

1. Add a row with the next free `CLM-` number. Never reuse one.
2. Name a source anyone can open, & the date you read it.
3. Write the exact wording it allows.
4. If it is about a defect in a dependency, a report we sent to its maintainers or a patch or fork we carry for it, do not add it. It is embargoed until that project has published. Ask the Owner.
5. If it is about what the software does or does not do for security or privacy, mark it `PENDING` & stop. Purple_Team clears it. Once a `CLR-` record exists, mark it `CLEARED`, copy the record's wording word for word & put the record's ID in *Cleared by*. Barred wording stays in the record, & Town_Crier does not use it.

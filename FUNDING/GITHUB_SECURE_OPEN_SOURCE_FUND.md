# GitHub Secure Open Source Fund application

**ID:** FND-0001
**Status:** SUBMITTED
**Owner:** Justin Grimes
**Drafted:** 2026-12-10
**Submitted:** 2026-12-11, by the Owner, on the form's own page

Draft answers for HRConvert2 on the general application form, written in the Owner's voice & ready to paste, field by field. The Owner submitted the application on 2026-12-11. This public copy leaves out his personal answers & his figures, & the form's own wording may differ in small ways.

**While it is pending,** no copy says the project has been funded, selected or accepted. *Applied* is the most we say, & only when the Owner says so.

**Governance.** The program asks for a clear governance structure before kickoff. HRConvert2's [GOVERNANCE.md](https://github.com/zelon88/HRConvert2/blob/HEAD/.github/GOVERNANCE.md) was merged on 2026-12-18. It lists its own open gaps.

## Before you submit

Applications are taken on a rolling basis, & one submission covers every upcoming session. Eight things need the Owner's call first.

1. **Your own details.** Name, email, city, country, GitHub handle & the underrepresented-in-tech question are yours alone. They are left out below.
2. **Training & self-rating.** Add any formal security training to that field. The draft picks *High* for security understanding, because the project's own records back it, but it is the Owner's self-assessment.
3. **AI disclosure.** The answers say plainly that development & quality control are AI-assisted under written procedures the Owner approves. Purple_Team's public `AGENTS.md` already says so, so the form should match it.
4. **The $10,000 plan.** This public copy names priorities & no amounts. The Owner's own figures are personal finances, so they stay in the private copy.
5. **Security wording is Purple_Team's.** The Project description uses the wording QC cleared for the sandbox ([CLM-0011](../CLAIMS/CLAIMS_REGISTER.md), CLR-0001) & for cookies, database, CDN, analytics & telemetry (CLM-0012, CLR-0002), word for word. Two phrases from the first draft had no clearance & are cut: *uploads are scanned first by ScanCore* & *security-first PHP foundation*. Ask QC to clear them if you want them back. Also cut, because nothing in the records backs the wording: *fully audited supply chain*, *calibrated build tooling*, *all potential error messages* & *completely root-owned*. Three more are cut because the records bar them: *files never leave it*, *every converter runs inside a sandbox* & *no third-party connections*. The sandbox paragraph repeats the README's Docker command, which NCR-0018 questions. Wait for NCR-0018 to close before you paste it.
6. **Numbers & advisories.** Stars, forks, releases & pulls are as of 2026-12-10. Re-check them on the day you submit, & check the advisory list below against the repository's published list. Open CLR-0001 & CLR-0002 too. If either is not `CLEARED` that day, the sentences that rest on it come out.
7. **Program time.** A selected project commits about 20 hours: 15 over three weeks, then 2.5 at each of the 6 & 12 month check-ins. Sessions run on Pacific time. The form's agreement asks you to attend at least 80% of program modules with your camera on. The program page, as stored on 6 Nov 2026, does not say whether sessions are recorded or can be made up. Ask GitHub before you commit.
8. **Governance.** The program wants a clear governance structure before kickoff. Purple_Team's Quality Manual covers roles, & a short `GOVERNANCE.md` in the HRConvert2 repository would give you something to point at.

## Short fields

The dropdowns & one-line answers, in the order the form asks them. The long answers follow.

| Form field | Answer |
| :--- | :--- |
| Application type | General Application |
| Referral details | N/A |
| Email, name, city, state, country, GitHub handle | Yours to fill in |
| Repository URL | https://github.com/zelon88/HRConvert2 |
| License | GNU GPLv3. Other terms are negotiable on request. |
| Core team size | One maintainer, me. GitHub lists six contributors. Development & quality control are AI-assisted under written procedures that I approve. |
| Your role | I am the owner & sole maintainer of HRConvert2, & the lead developer of HonestRepair Software. I decide what ships: I approve releases & dependency approvals myself. Development & quality control are AI-assisted under written procedures that I approve. The Purple Team, which is separate from the builders, inspects releases & can hold them. |
| Other maintainers or contributors joining | None |
| Working full-time on the project | No |
| Security lead or committee | Yes. The Purple Team is a standing function, separate from the builders, that audits every release & can hold one. It is one human & AI roles under written procedures. |
| Security training | [Add any formal training or certifications.] In practice I run each release through a written process: planted-fault tests, an inspection by a reviewer who has not seen the build, & coordinated disclosure of the flaws it finds. |
| Security understanding level | High |
| Funding received to date | None ($0) |
| Underrepresented in tech | Yours to answer |
| Referral source | None. General application. |
| Project URLs | https://github.com/zelon88/zelon88, https://github.com/zelon88/Purple_Team, https://hub.docker.com/r/zelon88/hrconvert2 |

## Project description

HRConvert2 is a self-hosted web application, not a library. It converts hundreds of file formats on the user's own server. HRConvert2 uses no cookies, no database, no CDN, no analytics & no telemetry. Its optional accounts sign in without cookies. It runs on the HRProprietary Engine, our PHP foundation. Its quality system is a Quality Manual that maps to ISO 9001 & AS9100D. It is a map, not a certificate. Its dependencies are approved in a written manifest, & the approvals are renewed each year.

HRConvert2 runs its file converters inside a bubblewrap sandbox. A server that cannot build the sandbox refuses those conversions by default. In Docker, start the container with `--cap-add SYS_ADMIN` so it can build the sandbox. Without it, most converters are refused & the rest run unprotected, with a warning.

It ships in 26 languages, as a Docker image or a direct install on Debian or Ubuntu. Its README lists a Raspberry Pi Model B+ as the minimum hardware. Its installer sets up its dependencies, storage, AppArmor profile, PHP & systemd units, & it has commands that repair permissions & configuration. Its README tells you to install it where only root can change it. It documents its error messages in a catalogue. It has been developed in the open since February 2018. GitHub shows 1,405 stars, 82 forks & 23 releases, & Docker Hub shows 50K+ pulls.

## External impact of a security issue

A flaw in HRConvert2 is a flaw on the server of everyone who runs it, & many of those servers face the public internet. The application accepts files from strangers & hands them to third-party converters, which is exactly the surface attackers use.

The worst realistic outcome is remote command execution on the host, which exposes everything else on that machine & its network. Smaller flaws let one visitor read, delete or block another visitor's files. I do not know most of the people who run it, so they cannot easily audit my work or absorb my mistakes. Docker Hub shows 50K+ pulls of the image.

## Reported security issues

HRConvert2 has 10 published GitHub security advisories, dated 4 May to 10 Nov 2026: two critical, three high, three medium & two low. Each was fixed & published. The two critical ones allowed unauthenticated command execution.

I am applying because fixing flaws one at a time is not enough. The Purple Team process I started this month exists to stop the next one, & this program would help me finish it.

- GHSA-4cmg-x3g6-p322, high, 10 Nov 2026: an insufficient minimum 7-Zip version allowed symlink path traversal (zip-slip).
- GHSA-mqvr-h4q5-chg9, low, 31 Oct 2026: a block comment bypassed rectifySCAD() line-prefix removal, an incomplete fix for GHSA-qcq3-837w-2c9c.
- GHSA-mqqw-cx3x-cf7w, medium, 30 Oct 2026: an archive containing a symlink caused a persistent denial of service.
- GHSA-hrq7-pfhf-r2fw, low, 2 Sep 2026: stored cross-site scripting through an uploaded SVG served from the same origin.
- GHSA-4jp5-8jhf-cmgw, medium, 26 Aug 2026: server-side request forgery through unsandboxed LibreOffice conversion.
- GHSA-qcq3-837w-2c9c, high, 5 Aug 2026: unauthenticated arbitrary file read through a sanitizeSCAD() bypass.
- GHSA-wg57-wvw2-9cj8, critical, 3 Aug 2026: unauthenticated OS command injection through the order of operations in sanitizeString().
- GHSA-qj74-5h4j-f368, high, 3 Aug 2026: anonymous cross-session file disclosure through predictable session hashes & web-served logs.
- GHSA-cwc2-f9j8-x8m2, medium, 3 Aug 2026: file deletion never removed the web-served copy.
- GHSA-f74g-4wj8-j35h (CVE-2026-44666), critical, 4 May 2026: missing sanitization enabled unauthenticated remote command execution.

## Positive ecosystem impact

HRConvert2 runs on other people's servers, & many of them face the public internet, so each security improvement protects the people who run it & everything else on their machines. Every flaw I fix is published as an advisory, so operators can see what changed.

The sandbox profiles, the dependency approval manifest, & the written procedures, nonconformance records & test tools in Purple_Team are all public, so other small projects can copy the method. HRConvert2 is a thin application on a reusable engine, so security work done in the Engine is shared by every application built on it.

In my opinion the largest effect is on trust. In March 2025 the FBI's Denver office warned that criminals use free online document converters to load malware. A converter people can trust on their own server gives them a reason not to upload their files to those.

## Area of security I most want to explore

Handling untrusted files. HRConvert2 takes files from strangers & hands them to converters, & eight of its ten published advisories involved untrusted input: missing or bypassed sanitization, archive & symlink handling, an uploaded SVG, & a server-side request forgery through a converter.

I want to learn to test a sandbox from the attacker's side: what a converter can still reach, including the network, & what a hostile archive or document can do before the sandbox begins. My own records show the gap. The test for network access from inside the sandbox stays open as NCR-0011 until it passes on a sandboxed host.

Second, I want to learn how to build a script policy that holds up. The nonce-based policy (ASP-0002) is the one control against script injection that I have not built yet.

## Existing sponsorship or funding strategy

No. The project has no operating revenue, no recurring sponsors & no grants. HRConvert2's funding file points to GitHub Sponsors, & I am still setting up that profile. My plan is to fund it from the people who use it: small donations from individuals, & paid setup & support for IT providers who install it for clients. Companies that cannot use the GPL can ask for other licensing terms. I have started a written marketing plan in a public repository, Town_Crier, but none of it has produced income yet.

## How funding will help security outcomes

Funding turns security work that now gets only the hours I can spare into full-time work for a year. Funding would pay, in order of priority, for my time & for the AI tooling that builds the software & runs the Purple Team. My time goes to the nonce-based script policy (ASP-0002), the control against script injection that is not built yet; renewing every dependency approval each year; working down the open nonconformance records; & fixing & publishing any flaw reported to me, as I have for the ten so far. The tooling keeps running the AI roles that build the software & run the Purple Team's inspection of every release.

## Claims used

[CLM-0001](../CLAIMS/CLAIMS_REGISTER.md) to CLM-0012, CLM-0017 & CLM-0022 to CLM-0027. CLM-0011 & CLM-0012 are `CLEARED` as CLR-0001 & CLR-0002; see *Before you submit*, item 5.

## Sources

- [Application form](https://docs.google.com/forms/d/e/1FAIpQLScDBalom0XhmJrvyI3kwD7dZ-dD4_uhmLNysVXtA8fH_WUKoA/viewform): the 29 fields & the eligibility terms.
- [Program page](https://github.com/open-source/github-secure-open-source-fund): eligibility, the $10,000 in three tranches & the 20 hour commitment. The copy read was stored on 6 Nov 2026.
- [HRConvert2 repository](https://github.com/zelon88/HRConvert2): 1,405 stars, 82 forks, 23 releases, GPL-3.0, created 24 Feb 2018, six listed contributors, read through the GitHub API on 10 Dec 2026.
- [HRConvert2 security advisories](https://github.com/zelon88/HRConvert2/security/advisories): the ten published advisories, read through the GitHub API on 10 Dec 2026.
- [Docker Hub page](https://hub.docker.com/r/zelon88/hrconvert2): shows 50K+, a count the page does not label.
- [Purple_Team](https://github.com/zelon88/Purple_Team): the Quality Manual, seven SOPs & the nonconformance records.
- [FBI Denver, *FBI Denver Warns of Online File Converter Scam*](https://www.fbi.gov/contact-us/field-offices/denver/news/fbi-denver-warns-of-online-file-converter-scam): the 7 March 2025 warning, CLM-0017.

# Audience research: who is likely to fund HonestRepair

**ID:** TC-RES-001
**Status:** EFFECTIVE
**Owner:** Justin Grimes
**Researched:** 2026-12-10
**Approved:** 2026-12-11, by the Owner

Who is most likely to give money to, or pay for, a one-maintainer self-hosted file converter, & how to reach them. Internal research. Nothing here is public copy; public copy uses only the [Claims Register](../CLAIMS/CLAIMS_REGISTER.md). Every link below was opened & read on the day of research. Where a source is old, weak or a vendor's own, it says so.

## Bottom line

- **Institutions rarely donate.** In Tidelift's 2024 maintainer survey, 60% of maintainers called themselves unpaid hobbyists. Of the sources of payment they reported, companies were 5%, individuals 5%, foundations 3% & governments or public bodies 1%. An employer was 24% & donation programs 25%. A campaign that asks a school or a town for a donation is aimed at the smallest slice. Setup & support is the better offer.
- **Reach is the bottleneck.** *Inference:* one maintainer cannot approach hospitals & town halls one by one. IT service providers already serve them, so they are the channel.
- **Small money comes from individuals who save time with the tool.** Engineers & makers are the clearest case. FreeCAD raised $144,087 in donations in 2025, mostly from individuals, & its largest single gift was €5,000. That is the scale a far bigger project reaches.
- **Developers are not the payers.** *Judgement:* they bring credibility, review & contributions, & some have an employer who can sponsor.

## The ranking

Judgement, not measurement. The evidence for each rating follows the table.

| # | Segment | Pain | Can pay | Reach | Fit for one maintainer | Verdict |
| :-: | :--- | :-: | :-: | :-: | :-: | :--- |
| 1 | IT service providers & consultants | Medium | **High** | Medium | High | **Campaign.** Buys setup, hardening & support, & is the road to the rest. |
| 2 | Schools & districts | **High** | Low | Medium | Medium | **Campaign.** Strongest pain among institutions. Money arrives as a support order, not a gift. |
| 3 | Engineers & makers | Medium | Medium | High | High | **Campaign.** A community that funds its own tools. |
| 4 | Privacy-minded people & small high-risk offices | **High** | Low | Medium | High | **Campaign** (opsec). Amplifies more than it pays. |
| 5 | Developers who process uploads | Medium | Low | High | High | **Campaign** (developer). Credibility, contributors, employer sponsors. |
| 6 | Self-hosters & homelabbers | Medium | Low | **High** | High | No campaign. The base audience, already served by the [checklist](../CHECKLISTS/LOW_HANGING_FRUIT.md). |
| 7 | Local governments | Medium | Low | Low | Low | Parked. Reached through #1. |
| 8 | Healthcare: clinics & hospitals | **High** | Medium | Low | Low | Parked. Reached through #1. |

## Evidence

### Money & funders in general

- Tidelift's 2024 survey, as reported by [Help Net Security](https://www.helpnetsecurity.com/2024/09/23/open-source-maintainers-security/) on 23 Sep 2024: 60% unpaid hobbyists, & the payment sources above. The article does not say whether the sources overlap. Strong for direction, loose on exact shares.
- A 2024 funding survey by GitHub, the Linux Foundation & Harvard estimated that organisations contribute about $7.7 billion a year to open source. [TechRadar](https://techradar.com/pro/open-source-software-is-now-a-multi-billion-dollar-industry) reports 501 respondents, who gave $1.7 billion between them, & calls the figures estimates from a limited sample. Companies fund, & mostly the large projects. Weak for a project our size.
- Organisations can pay GitHub Sponsors by invoice. [GitHub Docs](https://docs.github.com/en/sponsors/sponsoring-open-source-contributors/paying-for-github-sponsors-by-invoice): a 3% service fee still applies, **each invoice must be at least $5,000**, invoices are due in 30 days & the invoiced sponsor agreement lasts 3 years. Strong. This route suits one large sponsor. It does not suit a school paying a few hundred dollars for help.
- The [Google Open Source Blog](https://opensource.googleblog.com/2026/06/community-feedback-how-can-corporations-improve-support-for-open-source-maintainers.html), 30 Jun 2026, says paying maintainers who have no contractual relationship with the payer remains complex, especially across countries' legal & tax systems. Strong, & it is why a payer needs a name to invoice.
- [FreeCAD Project Association's report for 2025](https://fpa.freecad.org/annualreports/2026.html): income is entirely donations, predominantly from individuals, with a small & growing group of professional organisations. Total $144,087. Strong, & a much larger project than ours.

### 1. IT service providers

- [HashiCorp's 2021 survey write-up](https://www.hashicorp.com/blog/when-free-isn-t-good-enough-why-companies-buy-infrastructure-tools): support is the top reason companies buy infrastructure tools, then compliance & management. A vendor's survey & 5 years old. Moderate.
- [A sponsored July 2025 press release](https://www.silicon.co.uk/press-release/openmsp-launches-to-boost-msps-margins-with-open-source-ai-and-community-insights) from OpenMSP says managed service providers have adopted open source tools only in isolated cases so far. Thin, & promotional.
- *Inference:* a provider who serves several schools, clinics & town offices is the one buyer who reaches all of them. I found no study of how many pay for support on a one-maintainer project.

### 2. Schools & districts

- The US Department of Education's [guidance on student privacy & online educational services](https://studentprivacy.ed.gov/resources/protecting-student-privacy-while-using-online-educational-services-requirements-and-best), last updated February 2014, shows schools are expected to check where student data goes. Strong that the expectation exists, & dated.
- Fordham CLIP's December 2013 study, [*Privacy and Cloud Computing in Public Schools*](https://edworkforce.house.gov/uploadedfiles/reidenberg_testimony_-_supplement_final.pdf), analysed documents from 20 districts. 19 had outsourced at least one function involving student information to cloud services, & a sizeable plurality had rampant gaps in contract documentation. A small sample, 13 years old. Weak as a current figure.
- *Inference:* a self-hosted tool shortens the question of where student files go. A school's money comes as a purchase order, not a gift.

### 3. Engineers & makers

- HRConvert2's own README lists STL, OBJ, 3MF, FBX & DXF among its formats, & warns against putting a client's CAD drawing on a stranger's server. Claim CLM-0015.
- The FreeCAD figures above are the benchmark for how an engineering community gives.

### 4. Opsec: privacy-minded people & small high-risk offices

- The FBI's Denver office warned on 7 Mar 2025 that agents were increasingly seeing criminals use free online document converters to load malware, including ransomware. [FBI Denver](https://www.fbi.gov/contact-us/field-offices/denver/news/fbi-denver-warns-of-online-file-converter-scam). Claim CLM-0017. Strong.
- Cybernews reported two online PDF sites exposing 89,062 uploaded files through an open cloud storage bucket. [Cybernews](https://cybernews.com/security/online-pdf-maker-leaks-user-documents/). Claim CLM-0018. Strong.
- In May 2022 the Freedom of the Press Foundation took on development of Dangerzone, which [takes documents in many formats & converts them to safe PDFs](https://freedom.press/news/welcome-to-the-dangerzone/). It shows a funded organisation sees the problem. It is adjacent, not a rival: its output is safe PDFs & it does not convert between formats. A possible ally.

### 5. Developers

- OWASP's [Server-Side Document and Media Rendering Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Document_and_Media_Rendering_Cheat_Sheet.html) calls for a throwaway sandbox per conversion. Claim CLM-0019. Strong.
- [CERT/CC VU#332928](https://kb.cert.org/vuls/id/332928), first published 21 Aug 2018, documents multiple Ghostscript `-dSAFER` sandbox bypasses that may allow a remote, unauthenticated attacker to run commands. Claim CLM-0020. Strong. It is about Ghostscript. It says nothing about HRConvert2.
- Of the payment sources maintainers reported, 24% was an employer. An employer's sponsorship is a real path, but the evidence for it is the Tidelift figure only.

### 6. Self-hosters

- selfh.st's 2024 survey drew about 3,700 responses. The results page I could open has no question about donating. A figure I saw elsewhere, that about 60% had not donated in the past year, is unconfirmed & is not used.

### 7 & 8. Local governments & healthcare

- Tidelift's 1% for governments & public bodies is the best evidence in this file that they do not donate.
- I could not re-open the EU study of open source in local governments that I found earlier, so it is not used. I found no comparable US study.
- The healthcare case rests on HIPAA & on vendor guides saying that uploading patient records to an online converter creates compliance problems. Those guides sell competing products. Weak. That a hospital will adopt software from one maintainer is my inference.

## What the Owner needs for institutions to pay

None of these is Town_Crier's decision. Each is the Owner's.

- **A way to be invoiced** at small amounts. GitHub's invoiced sponsorship starts at $5,000 an invoice & runs on a 3-year agreement, so a school or a small firm needs another route, such as an invoice under the HonestRepair name. The Owner's accountant decides what paperwork a payer will ask for.
- **A short *Work with me* page** saying what is on offer & how to ask. Prices, if any, are the Owner's.
- **An email address** on that page. No forms & no mailing lists, so there is no database to keep.

## What I could not confirm

- US municipal adoption of open source, & whether small clinics buy support for free software.
- The self-hoster non-donor figure, on the survey itself.
- Whether IT service providers pay for support on a project this size.

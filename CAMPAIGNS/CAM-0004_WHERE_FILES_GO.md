# CAM-0004 Where do your files go?

**ID:** CAM-0004
**Title:** Where do your files go?
**Status:** DRAFT, held back in part. See *Held back* below.
**Owner:** Justin Grimes
**Audience:** Privacy-minded people & small offices that handle files they cannot share: journalists, legal & clinical offices, security-conscious self-hosters
**Time budget:** 6 hours, & the stop date 2027-03-15

## Goal

People who handle sensitive files learn that a self-hosted converter exists, & some read its source.

## Who it is for

This audience feels the pain most & pays least ([research](../RESEARCH/AUDIENCES.md), segment 4). Its value is amplification: security-minded people repeat what they trust & they read source. A funded organisation, the Freedom of the Press Foundation, took on Dangerzone in 2022 to turn dangerous documents into safe PDFs, so this audience pays attention to the problem. Dangerzone is adjacent, not a rival: it outputs safe PDFs & does not convert between formats.

## What it says

Free online converters are a documented risk. If a file is not yours to upload, convert it on a machine you control. HRConvert2 is open source, so the code is there to read.

**Draft post, written & posted by the Owner as himself:**

> In March 2025 the FBI's Denver office warned that criminals use free online document converters to load malware. In 2024, researchers at Cybernews found two online PDF sites leaking 89,062 uploaded files.
>
> If a file is not yours to upload, convert it on a machine you control. HRConvert2 is an open-source file converter, GPL-3.0, that installs from a Docker image or directly on Debian or Ubuntu. The code is on GitHub.

**Claims used:** CLM-0004, CLM-0016, CLM-0017, CLM-0018.

## Held back

The draft above says nothing about what HRConvert2 does with a hostile file or what it sends over a network. The stronger version does, & it waits on Purple_Team:

- **CLM-0011**, the sandbox claim, `PENDING`. It must carry the Docker `SYS_ADMIN` condition.
- **CLM-0012**, no cookies, database, CDN, analytics or telemetry, `PENDING`.
- Purple_Team's **NCR-0011**, open, concerns HRConvert2's egress test. Until it is closed or QC words the claim, no copy says anything about network isolation.

Until then the campaign does not use *secure*, *safe* or *private* for HRConvert2. The draft above can run without them. The stronger version cannot run until QC clears both claims & records it.

## Where & how

- **The Owner posts it himself** in up to 3 communities where self-promotion is allowed, after reading each one's rules.
- **One to one,** to the Dangerzone maintainers or other privacy-tool maintainers the Owner names, only to ask whether they would list HRConvert2 as a related project. That is the Owner's call & a separate decision from this campaign.

## The ask

Convert the file on a machine you control, & read the source.

## How we will know

- Stars, forks & issues opened, read from GitHub.
- Replies from the maintainers the Owner writes to, counted by the Owner.

*Target, a guess:* 1 reply & 10 stars.

## Pushback

**Marketing manager:** The campaign does not run in its stronger form until Purple_Team clears CLM-0011 & CLM-0012. A claim that a product is safe, where an inspector's own record is open on it, is a mistake that is hard to retract. The short version is true as written, because it is about other people's services.

**Owner:** pending.

## Result

Filled in when the campaign closes.

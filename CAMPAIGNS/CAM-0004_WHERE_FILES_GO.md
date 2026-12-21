# CAM-0004 Where do your files go?

**ID:** CAM-0004
**Title:** Where do your files go?
**Status:** DRAFT
**Owner:** Justin Grimes
**Audience:** Privacy-minded people & small offices that handle files they cannot share: journalists, legal & clinical offices, security-conscious self-hosters
**Time budget:** 6 hours, & the stop date 2027-03-15

## Goal

People who handle sensitive files learn that a self-hosted converter exists, & some read its source.

## Who it is for

This audience feels the pain most & pays least ([research](../RESEARCH/AUDIENCES.md), segment 4). Its value is amplification: security-minded people repeat what they trust & they read source. A funded organisation, the Freedom of the Press Foundation, took on Dangerzone in 2022 to turn dangerous documents into safe PDFs, so this audience pays attention to the problem. Dangerzone is adjacent, not a rival: it outputs safe PDFs & does not convert between formats.

## What it says

Free online converters are a documented risk. If a file is not yours to upload, convert it on a machine you control. HRConvert2 is open source, so the code is there to read, & Purple_Team has cleared its wording on the sandbox & on tracking.

**Draft post, written & posted by the Owner as himself:**

> In March 2025 the FBI's Denver office warned that criminals use free online document converters to load malware. In 2024, researchers at Cybernews found two online PDF sites leaking 89,062 uploaded files.
>
> If a file is not yours to upload, convert it on a machine you control. HRConvert2 is an open-source file converter, GPL-3.0, that installs from a Docker image or directly on Debian or Ubuntu. The code is on GitHub.
>
> HRConvert2 runs its file converters inside a bubblewrap sandbox. A server that cannot build the sandbox refuses those conversions by default. In Docker, start the container with `--cap-add SYS_ADMIN` so it can build the sandbox. Without it, most converters are refused & the rest run unprotected, with a warning.
>
> HRConvert2 uses no cookies, no database, no CDN, no analytics & no telemetry. Its optional accounts sign in without cookies.

**Claims used:** CLM-0004, CLM-0011, CLM-0012, CLM-0016, CLM-0017, CLM-0018.

## Cleared wording & what stays barred

Purple_Team cleared CLM-0011 as [CLR-0001](https://github.com/zelon88/Purple_Team/blob/main/RECORDS/CLEARANCES/CLR-0001.md) & CLM-0012 as [CLR-0002](https://github.com/zelon88/Purple_Team/blob/main/RECORDS/CLEARANCES/CLR-0002.md) on 2026-12-10, each against the HRConvert2 version the record names. The post uses their wording word for word. The sandbox paragraph is published whole, because its Docker condition is part of the claim.

The records bar this wording, so it is never used here:

- Any claim about network isolation, such as *no network access*, *sandboxed from the internet* or *egress filtered*. NCR-0011 is open.
- *Every conversion is sandboxed* & *always sandboxed*.
- *Cannot be exploited*, *secure* as an absolute & any guarantee.
- *No third-party connections*, *never connects to the internet* & *works offline*.
- *Your files never leave your server*. It has no clearance of its own.

A clearance lapses when a release does not re-confirm it, is suspended while an open NCR or hold contradicts it, & lapses on the 1 January its record names (CLR-0001 & CLR-0002: 2028-01-01). **Before each post the Owner opens CLR-0001 & CLR-0002.** If either is not `CLEARED`, that paragraph comes down. Purple_Team's NCR-0018 is open on a mismatch between the README's Docker command & `config.php`'s comment. If it finds the README wrong, CLR-0001 is suspended.

## Where & how

- **The Owner posts it himself** in up to 3 communities where self-promotion is allowed, after reading each one's rules & opening the two `CLR-` records.
- **One to one,** to the Dangerzone maintainers or other privacy-tool maintainers the Owner names, only to ask whether they would list HRConvert2 as a related project. That is the Owner's call & a separate decision from this campaign.

## The ask

Convert the file on a machine you control, & read the source.

## How we will know

- Stars, forks & issues opened, read from GitHub.
- Replies from the maintainers the Owner writes to, counted by the Owner.

*Target, a guess:* 1 reply & 10 stars.

## Pushback

**Marketing manager:** Post the short form first. Hold the sandbox paragraph until NCR-0018 closes, because it repeats the README's Docker command & a wrong command in a public post is hard to retract. Even cleared, the campaign does not use *secure*, *safe* or *private* for HRConvert2.

**Owner:** pending.

## Result

Filled in when the campaign closes.

# CAM-0005 Converting files you do not trust

**ID:** CAM-0005
**Title:** Converting files you do not trust
**Status:** DRAFT
**Owner:** Justin Grimes
**Audience:** Developers who accept file uploads & convert them on a server
**Time budget:** 10 hours, & the stop date 2027-03-31

## Goal

Developers read one honest article about converting untrusted files, & some of them review how HRConvert2 does it.

## Who it is for

Developers rarely pay. They bring credibility, review, contributions & sometimes an employer who sponsors ([research](../RESEARCH/AUDIENCES.md), segment 5). The audience is large & search engines reward a clear technical article, which suits the Owner's wish for a visible write-up.

## What it says

A converter parses hostile input, so it needs a sandbox. Sandboxes fail, so the sandbox needs checking. The article lays out the problem from public sources & then shows how HRConvert2 handles it.

**Outline of the article:**

1. Why a file converter is an attack surface. General engineering, no claims.
2. What OWASP recommends: a throwaway sandbox per conversion. CLM-0019.
3. Why a sandbox is not enough on its own: CERT/CC documented Ghostscript `-dSAFER` sandbox bypasses in 2018 that could allow remote command execution. CLM-0020. The article says this is about Ghostscript & not about HRConvert2.
4. How HRConvert2 runs its converters, in Purple_Team's cleared wording for CLM-0011 (CLR-0001), word for word, with its Docker condition. Nothing about network isolation.
5. The invitation: read the design, try to break it, open an issue. The source is on GitHub under GPL-3.0.

**Claims used:** CLM-0004, CLM-0011, CLM-0016, CLM-0019, CLM-0020.

## Cleared wording & what stays barred

Section 4 uses [CLR-0001](https://github.com/zelon88/Purple_Team/blob/main/RECORDS/CLEARANCES/CLR-0001.md), cleared 2026-12-10 against the HRConvert2 version the record names:

> HRConvert2 runs its file converters inside a bubblewrap sandbox. A server that cannot build the sandbox refuses those conversions by default. In Docker, start the container with `--cap-add SYS_ADMIN` so it can build the sandbox. Without it, most converters are refused & the rest run unprotected, with a warning.

The article adds no claim of its own about the sandbox. The record bars any claim about network isolation (NCR-0011 is open), *every conversion is sandboxed*, *always sandboxed*, *cannot be exploited*, *secure* as an absolute & any guarantee. The article says, citing CLM-0020, that sandbox bypasses have happened in Ghostscript, & that its wording on HRConvert2 is what QC cleared.

A clearance lapses when a release does not re-confirm it, is suspended while an open NCR or hold contradicts it, & lapses on the 1 January its record names (CLR-0001 & CLR-0002: 2028-01-01). **Open CLR-0001 on the day the article goes out & again at each edit.** NCR-0018, open, concerns a mismatch between the README's Docker command & `config.php`'s comment. If it finds the README wrong, CLR-0001 is suspended & the article's section 4 comes down.

## Where & how

- **Drafted by Town_Crier** as a markdown file in this repository, for the Owner to edit.
- **Where it lives is the Owner's decision.** Medium & dev.to add their own tracking to readers. Town_Crier adds none, but the Owner decides whether that is acceptable. The nearest option that adds nothing is the article as a file in a repository, which GitHub renders.
- **Shared by the Owner** as himself, in up to 3 developer communities whose rules allow it. Reddit & Hacker News are closed (CAM-0001 & CAM-0003, 2026-12-20), so he names the places.

## The ask

Read the design & try to break it.

## How we will know

- Issues & pull requests opened by people the Owner has not met, read from GitHub.
- Stars & forks, & Docker Hub pulls, read from GitHub & Docker Hub.

*Target, a guess:* 2 outside issues or reviews.

## Pushback

**Marketing manager:** Publish after NCR-0018 closes. An article lives longer than a post, & section 4 repeats the README's Docker command. No numbers about how many vulnerabilities HRConvert2 has fixed, & no mention of any advisory under embargo; CLM-0007 is the only advisory count allowed. The article does not claim the sandbox is unbreakable & does not use *secure*.

**Owner:** pending.

## Result

Filled in when the campaign closes.

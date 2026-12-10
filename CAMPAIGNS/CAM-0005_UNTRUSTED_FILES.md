# CAM-0005 Converting files you do not trust

**ID:** CAM-0005
**Title:** Converting files you do not trust
**Status:** DRAFT, held back in part. See *Held back* below.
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
4. **Held back.** How HRConvert2 runs each converter, in the words Purple_Team clears.
5. The invitation: read the design, try to break it, open an issue. The source is on GitHub under GPL-3.0.

**Claims used:** CLM-0004, CLM-0016, CLM-0019, CLM-0020.

## Held back

Section 4 needs **CLM-0011**, the sandbox claim, which is `PENDING` & must carry the Docker `SYS_ADMIN` condition. Purple_Team's **NCR-0011** (open) concerns HRConvert2's egress test, so the article says nothing about network isolation. Sections 1 to 3 & 5 can be written now. The article is not published until section 4 is cleared, because an article about sandboxes that skips the product's own is not worth the Owner's hours.

## Where & how

- **Drafted by Town_Crier** as a markdown file in this repository, for the Owner to edit.
- **Where it lives is the Owner's decision.** Medium & dev.to add their own tracking to readers. Town_Crier adds none, but the Owner decides whether that is acceptable. The nearest option that adds nothing is the article as a file in a repository, which GitHub renders.
- **Shared by the Owner** as himself, in up to 3 developer communities whose rules allow it.

## The ask

Read the design & try to break it.

## How we will know

- Issues & pull requests opened by people the Owner has not met, read from GitHub.
- Stars & forks, & Docker Hub pulls, read from GitHub & Docker Hub.

*Target, a guess:* 2 outside issues or reviews.

## Pushback

**Marketing manager:** No publication until Purple_Team has cleared CLM-0011. No numbers about how many vulnerabilities HRConvert2 has fixed, & no mention of any advisory under embargo; CLM-0007 is the only advisory count allowed. The article does not claim the sandbox is unbreakable & does not use *secure*.

**Owner:** pending.

## Result

Filled in when the campaign closes.

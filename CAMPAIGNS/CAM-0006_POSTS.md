# CAM-0006 post pack

**Campaign:** [CAM-0006](CAM-0006_FACEBOOK_WEEK.md)
**Status:** DRAFT
**Owner:** Justin Grimes
**Drafted:** 2026-12-20

Six posts for the HonestRepair Software page on Facebook (@honestrepair), one a day, in the Owner's order. The Owner posts them himself. Nothing here has been posted. Each post is written in the Owner's voice & carries only claims from the [register](../CLAIMS/CLAIMS_REGISTER.md).

## Before each post

The Owner, in this order:

1. **Check Purple_Team's `RECORDS/HOLDS`.** On 2026-12-20 HOLD-0001 to HOLD-0006 were all released & none was open. If a hold is open on the product the post is about, skip that post.
2. **Re-check the numbers against the text.** HRConvert2's stars, HRProprietary's v5.1.5, HRProtect's v0.0.9, ScanCore's v2.0.0 & Purple_Team's counts, including how many SOPs are `DRAFT`. If one moved, change the text & its register row.
3. **Day 1 only: open [CLR-0002](https://github.com/zelon88/Purple_Team/blob/main/RECORDS/CLEARANCES/CLR-0002.md).** It must say `CLEARED`. If it does not, the no-cookies paragraph comes out.
4. **Open the link & read the top of the README.** If the page does not say what the post says, change the post.
5. **Attach the square logo with its alt text.** No hashtags. No asking for likes, shares or tags.

## The week

| Day | Project | Image | Claims |
| :-: | :--- | :--- | :--- |
| 1 | HRConvert2 | `HRConvert2_square` | CLM-0001, 0004, 0005, 0008, 0009, 0012, 0016 |
| 2 | HRCloud3 | `HRCloud3_square` | CLM-0032 to 0036 |
| 3 | HRProprietary | `HRProprietary_square` | CLM-0038 to 0040 |
| 4 | Purple_Team | `Purple_Team_square` | CLM-0013, 0022, 0028, 0041, 0042 |
| 5 | HRProtect | `HRProtect_square` | CLM-0043, 0044 |
| 6 | ScanCore | `ScanCore_square` | CLM-0045 to 0048 |
| 7 | none | | A day for replies. |

Each square logo is in its repository under `Documentation/Logos`, & in the Owner's Logo Family folder at 1024 pixels. Purple_Team's is `ASSETS/Purple_Team_square.png` in its own repository. The banners are too wide for the feed.

## Day 1: HRConvert2

Alt text: *The HRConvert2 logo.*

```
Day 1 of 6: HRConvert2

I'm posting one HonestRepair project a day this week. This is the first.

HRConvert2 is a file converter you run on your own server. It handles 530+ formats & comes in 26 languages. You can run it as a Docker image, or install it directly on Debian or Ubuntu.

HRConvert2 uses no cookies, no database, no CDN, no analytics & no telemetry. Its optional accounts sign in without cookies.

It's free software under the GPLv3, in the open since 2018, with 1,408 stars on GitHub as of 20 Dec 2026.

https://github.com/zelon88/HRConvert2
```

The no-cookies paragraph is [CLR-0002](https://github.com/zelon88/Purple_Team/blob/main/RECORDS/CLEARANCES/CLR-0002.md) word for word. Say nothing more about privacy. It does not clear "your files never leave your server" or "no third-party connections".

## Day 2: HRCloud3

Alt text: *The HRCloud3 logo.*

```
Day 2 of 6: HRCloud3

HRCloud3 is a home-hosted cloud storage platform for Linux, built on the HRProprietary Engine. It's the successor to HRCloud2, rebuilt from scratch.

Today it has sign-in, a Files page with folders & a trash, an Apps page with a Notes app, settings & an admin page. HRAI, a helper on the Home page, reads plain-English requests by rules, on your own server: it opens a page or a library, finds files by name, says how much space you use & makes a folder.

More apps, sharing, friends & teams are planned. None of that is built yet.

It's free software under the GPLv3. Its README describes version 1.1.5.

https://github.com/zelon88/HRCloud3
```

Do not say *released*, & do not say it is encrypted or private: CLM-0036 & CLM-0037. If Purple_Team clears an encryption sentence first, it is added word for word.

## Day 3: HRProprietary

Alt text: *The HRProprietary logo.*

```
Day 3 of 6: HRProprietary

Games don't each reinvent rendering & physics. They ship on an engine. HRProprietary is that idea for self-hosted PHP applications.

The Engine brings the installer, dependencies, a configuration utility, the command line, logs, resource budgets, workflows & accounts with email. You write the part that makes your application yours. Each application carries its own copy, so two apps on one server share none of their files.

HRConvert2, HRCloud3 & HRProtect are built on it.

Version 5.1.5, released 18 Dec 2026. Free software under the GPLv3.

https://github.com/zelon88/HRProprietary
```

Leave out the sandbox, *security-first* & every line about what the Engine protects. None is cleared.

## Day 4: Purple_Team

Alt text: *The Purple_Team logo.*

```
Day 4 of 6: Purple_Team

Purple_Team is how HonestRepair checks its own work. Our quality system is public, with its failures written down: a Quality Manual, 8 SOPs (4 in force & 4 still drafts), 3 work instructions, 3 CAPAs & 3 audits, as of 21 Dec 2026.

The team that builds a release never inspects it. A fresh AI session inspects each one, & Purple_Team is our own quality function, not an outside auditor.

Six holds so far, each fixed or released by me with my reason on the record.

A Quality Manual that maps to ISO 9001 & AS9100D. It is a map, not a certificate.

Development is AI-assisted, under written procedures, & the quality records are public.

https://github.com/zelon88/Purple_Team
```

Do not say *audited*, *independently audited*, *certified* or *compliant*. Count nothing under coordinated disclosure, & do not count the nonconformance reports.

## Day 5: HRProtect

Alt text: *The HRProtect logo.*

```
Day 5 of 6: HRProtect

HRProtect is a self-hosted scanner for the files on a server. It's an early build, v0.0.9, & I want that said up front: it's a command-line program with no web interface, & it does not watch a server while it runs.

Point it at a folder & it hands each file to ScanCore, or to ClamAV if you've installed it. What a scanner calls infected is moved to a quarantine instead of deleted, & a command puts it back. It keeps a record of what it did, & can run a scan on a schedule you turn on.

It's built on the HRProprietary Engine & free software under the GPLv3.

https://github.com/zelon88/HRProtect
```

Do not say what it catches, what it tells you it did not check, or that it is safe. Those are for Purple_Team to clear, & its Opus Quality Manager may read HRProtect's code & documents to do it (MN-0006). If v1.0.0 lands first, change the version.

## Day 6: ScanCore

Alt text: *The ScanCore logo.*

```
Day 6 of 6: ScanCore

ScanCore is a virus scanner for the command line, in one PHP file. It runs on PHP 8, on Linux or Windows.

Point it at a file or a folder. It reads inside archives, including archives inside archives, & prints one line for each thing worth knowing. Each line opens with one of four words: Infected, Suspicious, Classified or Incomplete.

It scans what you point it at, when you run it, & does not watch a machine in the background. Its README says it never deletes, moves or changes a file that it scans.

Version 2.0.0, released 28 Nov 2026. Free software under the GPLv3. HRProtect uses it as its default scanner.

https://github.com/zelon88/ScanCore
```

Do not say how well it detects, or that it is fast, safe or complete. Keep "Its README says".

## Between posts

- **Reply as yourself, in your own words.** Say only what the register allows. Town_Crier does not reply.
- **If someone asks whether something is secure or safe,** do not say yes. Say what is cleared, which is HRConvert2's no-cookies line, & point to Purple_Team's public records.
- **If someone asks where to download HRCloud3,** say from the repository. There is no release yet.
- **Do not name anyone as a user** without their permission.
- **Skip a post** if a hold opens on its product. Say nothing about why.

## Do not say

*Secure*, *safe*, *private*, *compliant*, *certified*, *audited*, *independently audited*, *military-grade* & *trusted by*. Any price, client name, customer count or response time. Anything about how files are read or checked, the libraries behind a converter, or any report or patch sent to another project. The Owner's EIN, a payment handle or an account number. *Funded by*, *selected for* or *backed by* the GitHub Secure Open Source Fund.

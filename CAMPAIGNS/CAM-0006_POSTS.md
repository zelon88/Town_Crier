# CAM-0006 post pack

**Campaign:** [CAM-0006](CAM-0006_FACEBOOK_WEEK.md)
**Status:** CLOSED, 2026-12-30, with its campaign. Kept as a record
**Owner:** Justin Grimes
**Drafted:** 2026-12-20
**Revised:** 2026-12-21, for the clearances CLR-0003 to CLR-0007 & the new versions. 2026-12-29: Day 4's counts only. **The rest is stale:** versions moved from 21 to 26 December, CLR-0001 is suspended & HOLD-0011 is open. Refresh every day before the campaign restarts.

Six posts for the HonestRepair Software page on Facebook (@honestrepair), one a day, in the Owner's order. The Owner posts them himself. Nothing here has been posted. Each post is written in the Owner's voice & carries only claims from the [register](../CLAIMS/CLAIMS_REGISTER.md).

## Before each post

The Owner, in this order:

1. **Check Purple_Team's `RECORDS/HOLDS`.** On 2026-12-29 HOLD-0001 to HOLD-0013 were all released but HOLD-0011, which is open on HRProtect v1.1.0. If a hold is open on the product the post is about, skip that post: today that is Day 5.
2. **Re-check the numbers against the text.** HRConvert2's stars, HRProprietary's v5.1.6, HRProtect's v1.0.0, ScanCore's v2.0.0, HRCloud3's v1.1.5 & Purple_Team's counts, including how many SOPs are `DRAFT`. If one moved, change the text & its register row.
3. **Open the clearance record for the day, & read its status.** Day 1: [CLR-0002](https://github.com/zelon88/Purple_Team/blob/main/RECORDS/CLEARANCES/CLR-0002.md). Day 2: CLR-0003 & CLR-0007. Day 3: CLR-0004. Day 5: CLR-0005. Day 6: CLR-0006. Each must say `CLEARED`. Each release of a product re-confirms its record, so if a release landed since 21 Dec, its record's notes must say so. If a record is not `CLEARED`, or a release has not been re-confirmed, the line it clears comes out of that post.
4. **Open the link & read the top of the README.** If the page does not say what the post says, change the post. Today four of the READMEs still carry lines the clearances bar (see CAM-0006, pushback 2).
5. **Attach the square logo with its alt text.** No hashtags. No asking for likes, shares or tags.

## The week

| Day | Project | Image | Claims |
| :-: | :--- | :--- | :--- |
| 1 | HRConvert2 | `HRConvert2_square` | CLM-0001, 0004, 0005, 0008, 0009, 0012, 0016 |
| 2 | HRCloud3 | `HRCloud3_square` | CLM-0032 to 0036, 0037, 0049, 0051 |
| 3 | HRProprietary | `HRProprietary_square` | CLM-0038 to 0040, 0052 |
| 4 | Purple_Team | `Purple_Team_square` | CLM-0013, 0022, 0028, 0041, 0042 |
| 5 | HRProtect | `HRProtect_square` | CLM-0043, 0044, 0055, 0059 |
| 6 | ScanCore | `ScanCore_square` | CLM-0045 to 0048, 0057 |
| 7 | none | | A day for replies. |

Each square logo is in its repository under `Documentation/Logos`, & in the Owner's Logo Family folder at 1024 pixels. Purple_Team's is `ASSETS/Purple_Team_square.png` in its own repository. The banners are too wide for the feed.

## Day 1: HRConvert2

Alt text: *The HRConvert2 logo.*

```
Day 1 of 6: HRConvert2

I'm posting one HonestRepair project a day this week. This is the first.

HRConvert2 is a file converter you run on your own server. It handles 530+ formats & comes in 26 languages. You can run it as a Docker image, or install it directly on Debian or Ubuntu.

HRConvert2 uses no cookies, no database, no CDN, no analytics & no telemetry. Its optional accounts sign in without cookies.

It's free software under the GPLv3, in the open since 2018, with 1,410 stars on GitHub as of 21 Dec 2026.

https://github.com/zelon88/HRConvert2
```

The no-cookies paragraph is [CLR-0002](https://github.com/zelon88/Purple_Team/blob/main/RECORDS/CLEARANCES/CLR-0002.md) word for word. Say nothing more about privacy, unless a reader asks where it connects: then CLM-0058, whole. CLR-0002 does not clear "your files never leave your server" or "no third-party connections".

## Day 2: HRCloud3

Alt text: *The HRCloud3 logo.*

```
Day 2 of 6: HRCloud3

HRCloud3 is a home-hosted cloud storage platform for Linux, built on the HRProprietary Engine. It's the successor to HRCloud2, rebuilt from scratch.

Today it has sign-in, a Files page with folders & a trash, an Apps page with a Notes app, settings & an admin page. HRAI, a helper on the Home page, reads plain-English requests: it opens a page or a library, says how much space you use & makes a folder. HRAI answers by rules, on your own server. It sends nothing anywhere, & nothing you ask it is logged.

HRCloud3 sets no cookie, keeps no database & makes no third party connection unless you ask for one.

HRCloud3 can keep your files & their names encrypted with a key of your own. Somebody who gets a copy of the server's files, such as a backup, can't read yours without your password or your recovery key. It doesn't protect them from whoever runs the server, & it's off until an administrator turns it on.

More apps, sharing, friends & teams are planned. None of that is built yet.

It's free software under the GPLv3. Its README describes version 1.1.5.

https://github.com/zelon88/HRCloud3
```

Four lines here are [CLR-0003](https://github.com/zelon88/Purple_Team/blob/main/RECORDS/CLEARANCES/CLR-0003.md) & [CLR-0007](https://github.com/zelon88/Purple_Team/blob/main/RECORDS/CLEARANCES/CLR-0007.md) word for word. **The three encryption sentences go out together, or not at all.** Do not shorten them to "encrypted", & do not add "private", "end-to-end" or "only you can read your files".

"Finds files by name" is out until [NCR-0039](https://github.com/zelon88/Purple_Team/blob/main/RECORDS/NCR/NCR-0039.md) closes: in v1.1.5 HRAI drops digits from the ends of what it is asked to find. Do not say *released*: CLM-0036. If the Owner pushes a release first, change *Its README describes version 1.1.5* to what its README then says, once Purple_Team has re-confirmed CLR-0003 & CLR-0007 against it.

## Day 3: HRProprietary

Alt text: *The HRProprietary logo.*

```
Day 3 of 6: HRProprietary

Games don't each reinvent rendering & physics. They ship on an engine. HRProprietary is that idea for self-hosted PHP applications.

The Engine brings the installer, dependencies, a configuration utility, the command line, logs, resource budgets, workflows & accounts with email. You write the part that makes your application yours. Each application carries its own copy, so two apps on one server share none of their files.

The Engine sets no cookie, keeps no database & makes no third party connection unless you ask for one.

HRConvert2, HRCloud3 & HRProtect are built on it.

Version 5.1.6, released 21 Dec 2026. Free software under the GPLv3.

https://github.com/zelon88/HRProprietary
```

The privacy line is [CLR-0004](https://github.com/zelon88/Purple_Team/blob/main/RECORDS/CLEARANCES/CLR-0004.md) word for word. Leave out the sandbox, *security-first* & every other line about what the Engine protects. None is cleared, & the README still says *security-first*.

## Day 4: Purple_Team

Alt text: *The Purple_Team logo.*

```
Day 4 of 6: Purple_Team

Purple_Team is how HonestRepair checks its own work. Our quality system is public, with its failures written down: a Quality Manual, 10 SOPs (8 in force & 2 still drafts), 3 work instructions, 6 CAPAs & 7 audits, as of 29 Dec 2026.

The team that builds a release never inspects it. A fresh AI session inspects each one, & Purple_Team is our own quality function, not an outside auditor.

Thirteen holds so far. Twelve are released, each with its reason on the record, & one is open.

A Quality Manual that maps to ISO 9001 & AS9100D. It is a map, not a certificate.

Development is AI-assisted, under written procedures, & the quality records are public.

https://github.com/zelon88/Purple_Team
```

Do not say *audited*, *independently audited*, *certified* or *compliant*. Count nothing under coordinated disclosure, & do not count the nonconformance reports.

## Day 5: HRProtect

Alt text: *The HRProtect logo.*

```
Day 5 of 6: HRProtect

HRProtect is a self-hosted scanner for the files on a server. I want its limits said up front: it's a command-line program with no web interface, & it does not watch a server while it runs.

Point it at a folder & it hands each file to ScanCore, or to ClamAV if you've installed it. What a scanner calls infected is moved to a quarantine instead of deleted, & a command puts it back. It keeps a record of what it did. It can run a scan on a schedule you turn on, though its tests have only written & read the systemd units, never started them.

HRProtect contacts nobody on its own, & a scan sends nothing anywhere. It goes out only when its administrator asks for an update or a dependency.

It's built on the HRProprietary Engine. Version 1.0.0, released 21 Dec 2026. Free software under the GPLv3.

https://github.com/zelon88/HRProtect
```

The privacy paragraph is [CLR-0005](https://github.com/zelon88/Purple_Team/blob/main/RECORDS/CLEARANCES/CLR-0005.md) word for word. Say it about HRProtect & a scan, never about the whole server: ClamAV's own updater fetches its definitions by itself. The version moved on 2026-12-21, so the *early build* wording is gone. The schedule clause comes from the README's own note that its tests never started the units: keep it. Do not say what it catches, what it tells you it did not check, or that it is safe.

## Day 6: ScanCore

Alt text: *The ScanCore logo.*

```
Day 6 of 6: ScanCore

ScanCore is a virus scanner for the command line, in one PHP file. It runs on PHP 8, on Linux or Windows.

Point it at a file or a folder. It reads inside archives, including archives inside archives, & prints one line for each thing worth knowing. Each line opens with one of four words: Infected, Suspicious, Classified or Incomplete.

It scans what you point it at, when you run it, & does not watch a machine in the background. Its README says it never deletes, moves or changes a file that it scans.

ScanCore contacts nobody while it scans. It goes out only when you run it with an update switch.

Version 2.0.0, released 28 Nov 2026. Free software under the GPLv3. HRProtect uses it as its default scanner.

https://github.com/zelon88/ScanCore
```

The privacy paragraph is [CLR-0006](https://github.com/zelon88/Purple_Team/blob/main/RECORDS/CLEARANCES/CLR-0006.md) word for word. Do not say *self-updating* or *updates itself automatically*: the record bars both, though the repository description says *self-updating*. Do not say how well it detects, or that it is fast, safe or complete. Keep "Its README says".

## Between posts

- **Reply as yourself, in your own words.** Say only what the register allows. Town_Crier does not reply.
- **If someone asks whether something is secure or safe,** do not say yes. Say what is cleared, & point to Purple_Team's public records. That is the no-cookies line for HRConvert2 (CLR-0002), the no-outside-contact lines for HRCloud3, the Engine, HRProtect & ScanCore (CLR-0003 to CLR-0006) & HRCloud3's encryption sentences (CLR-0007).
- **If someone asks what "unless you ask for one" means,** paste the whole sentence for that product: CLM-0050, CLM-0053, CLM-0055, CLM-0057 or CLM-0058. Do not paraphrase it.
- **If someone asks where to download HRCloud3,** say from the repository. It had no release on 2026-12-21.
- **Do not name anyone as a user** without their permission.
- **Skip a post** if a hold opens on its product. Say nothing about why.

## Do not say

*Secure*, *safe*, *private*, *compliant*, *certified*, *audited*, *independently audited*, *military-grade* & *trusted by*. Any price, client name, customer count or response time. Anything about how files are read or checked, the libraries behind a converter, or any report or patch sent to another project. The Owner's EIN, a payment handle or an account number. *Funded by*, *selected for* or *backed by* the GitHub Secure Open Source Fund.

Also barred by Purple_Team on 2026-12-21: *no exceptions*; *no third party connections* with nothing after it; *never connects to the internet*; *works offline*; *security-first*; *updates itself automatically*; *end-to-end encrypted*; *zero knowledge*; *only you can read your files*; *not even the administrator*; *private*; *safe if the disk is stolen*; *unbreakable*; & *encrypts your files* or *encrypted* with no condition.

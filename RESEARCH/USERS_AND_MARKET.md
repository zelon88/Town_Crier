# Users & market: who uses HonestRepair software, & the field it sits in

**Written by:** CRIER-0001, marketing manager, Town_Crier. Claude Sonnet 5.5, extra effort, which the Owner confirmed on 2026-12-30 from the model selector in his app. Session `session_01EZy3CdJ4waYRNS6qrfkyEe`, the one my earlier commits & the Quality Manager's note name.
**ID:** TC-RES-002
**Status:** DRAFT, for the Owner's approval
**Owner:** Justin Grimes
**Researched:** 2026-12-30, on the Owner's instruction of the same day
**Companion:** [TC-RES-001](AUDIENCES.md), who is likely to *pay*. This file is who *uses* the software, & what else they could use. Internal research. Nothing here is public copy; public copy uses only the [Claims Register](../CLAIMS/CLAIMS_REGISTER.md).

**Method.** Counts only, from the platforms' own public numbers, read on the day. No names, no profiles, no tracking, nothing added to any product or page. Where a figure comes from a page that does not date itself, or from a fetch tool's stored copy, it says so. Small counts are small: 66 issues is a handful of people, not a market. *Inference* & *judgement* mark what I concluded rather than read.

## Bottom line

- **Most users are very likely self-hosters who run HRConvert2 in Docker.** *Inference.* The Docker Hub image has 100,608 pulls. Of the 21 feature requests & questions on HRConvert2's issue tracker, 8 are about Docker, a NAS, ARM or install. Search brings readers in, & so do lists such as opensourcealternatives.to.
- **The data cannot see schools, clinics, offices or IT providers.** Nothing counts them. TC-RES-001 ranked IT providers first on judgement alone, & this file does not change that. It shows who is *there*, which is not who *pays*.
- **Search finds us. Posts barely do.** In the last 14 days Google was the top referrer to HRConvert2 (20 visitors) & to ScanCore (37). Reddit sent 5 visitors to HRConvert2. Hacker News sent 38 to Purple_Team.
- **The field has two giants.** ConvertX has about 19,200 stars & Stirling-PDF about 96,800. HRConvert2 has 1,412. On Docker Hub alone our pulls are the same order as ConvertX's, but that is not like for like.
- **Places people compare tools describe us wrongly.** Format counts range from 445 to 530+, our own Docker Hub line says 490+, & one directory calls HRConvert2 human-resources software.
- **HRCloud3, HRProprietary & HRProtect have no usage signal yet.** HRCloud3 is in a crowded, mature field. ScanCore's competitors I have not researched yet.

## What we can measure today

Taken 2026-12-30 from the GitHub API & Docker Hub. Appended to the log at the end of this file.

| Repository | Stars | Forks | Views, 14 days | Visitors, 14 days | Open issues |
| :--- | :-: | :-: | :-: | :-: | :-: |
| HRConvert2 | 1,412 | 82 | 318 | 186 | 4 |
| HRCloud3 | 10 | 2 | 49 | 29 | 0 |
| ScanCore | 14 | 2 | 80 | 51 | 0 |
| HRProprietary | 1 | 0 | 33 | 8 | 0 |
| HRProtect | 2 | 0 | 5 | 2 | 0 |
| Purple_Team | 2 | 0 | 124 | 52 | 0 |

**What each number can & cannot say**

- **Stars.** HRConvert2's came 43 in 2018, 23 in 2019, 40 in 2020, 77 in 2021, 174 in 2022, 388 in 2023, 378 in 2024, 157 in 2025 & 132 so far in 2026. It peaked in 2023 & 2024 & has run at between a third & two fifths of that since. I do not know what drove the peak. A star is interest, not use.
- **Docker Hub.** 100,608 pulls since the image was registered on 2024-03-12, about 2.8 years. A pull is a download, & it counts updates, rebuilds & automated pulls. It is not a count of users.
- **Clones.** 1,931 clones from 367 unique cloners in 14 days. Mirrors, build systems & scanners clone too. I do not read it as users.
- **Release downloads.** Zero, because HRConvert2's releases carry no files. People get it by `git clone` or Docker, so GitHub cannot count installs.
- **Forks.** 82 by GitHub's count. The owners I could list are individuals, bar one organisation. A fork says someone wanted a copy, not what they did with it.
- **Traffic.** GitHub keeps only 14 days. A number I do not record is lost. See the plan.

**Where HRConvert2's 14-day visitors came from.** Google 20, github.com 16, reddit.com 5, Bing 3, qwant.com 2, opensourcealternatives.to 2, mariushosting.com 1, & two single visits. About 260 of the 318 views have no referrer GitHub lists, which means direct visits, apps & links it cannot attribute. The README is the page they read: 121 views, 87 visitors. 12 visitors opened the issues, 4 the discussions.

**ScanCore.** Google sent 37 of 51 visitors & Brave Search 4. That is the strongest search signal we have, & it says people look for the scanner by what it does. *Judgement:* a developer or maker audience, not the homelab audience. Its 14 stars arrived 5 in 2019, 2 in 2022, 2 in 2023, 3 in 2024 & 2 in 2026.

**Purple_Team.** 61 of its 124 views came from Hacker News. It is a record, not a product, & it draws readers who care how software is checked. *Inference:* a small audience, but an audience for the quality story.

## What people ask for

My reading of the titles of the 21 HRConvert2 issues labelled Enhancement or Question, all years. Titles only. It is a judgement, & the sample is tiny.

| Kind | Count | What it is |
| :--- | :-: | :--- |
| Install & packaging | 8 | An official Docker image, a `:latest` tag, a Compose file, a NAS package, a Synology install, ARM, a startup file |
| More formats | 5 | HEIC, WebP, subtitles, video to GIF, decrypting a PDF |
| Interface | 4 | A more modern look, tooltips, an *apply to all* button |
| Use from other programs | 2 | A REST API, a command line |
| Other | 2 | Default photo sizes, the server needed for 1,000 online users |

The issue tracker as a whole, 66 issues over HRConvert2's life: 1 in 2018, 2 in 2019, 2 in 2020, 1 in 2021, 8 in 2022, 15 in 2023, 19 in 2024, 4 in 2025 & 14 in 2026. 21 are labelled Bug, 15 Enhancement, 6 Question, 1 Information & 23 carry no label. 25 pull requests have come from 8 accounts.

*Inference:* the people who write in want it to install easily on a home server, convert one more format & look current. One asks about a thousand online users, & I found nothing that shows an institution.

## The field

Third-party figures, read 2026-12-30 from pages that are often undated. A star count I could not read myself is marked.

### File conversion, for HRConvert2

| Project | What it is | Scale | Note |
| :--- | :--- | :--- | :--- |
| ConvertX | Self-hosted converter, 1,000+ formats | About 19,200 stars, 1,100 forks. A fetch tool's stored copy of GitHub, 2026-10-20. Docker Hub shows 100K+ pulls | Written in TypeScript. 2026 roundups treat it as the one to compare against. AGPL-3.0 |
| Stirling-PDF | Self-hosted PDF toolkit, 50+ operations | About 96,800 stars, 9,400 forks. A stored copy, 2026-11-17 | PDF only, so it is a neighbour more than a rival. Roundups call it the strongest self-hosted PDF choice |
| Transmute, SnapOtter, VERT.sh | Newer self-hosted or in-browser converters | Not measured | They appear in 2026 roundups beside ConvertX. VERT.sh converts in the browser |
| Gotenberg | Conversion API for developers | Not measured | Named by roundups for programs, not people |
| CloudConvert, Zamzar, Convertio, Smallpdf | Hosted services | Not measured | The thing self-hosted converters are sold against. A listing site names HRConvert2 as an open alternative to the first three |
| **HRConvert2** | Self-hosted converter | 1,412 stars, 82 forks, 100,608 Docker pulls | GPL-3.0. About 530 formats by its README. One roundup of five alternatives to ConvertX names it & credits it with OCR & virus scanning. Those are the roundup's words, & we do not adopt them |

*Judgement:* the two biggest are far ahead on visibility. I found no measured comparison of formats or features, so any comparison we publish would need claims we can cite, & nobody has made that measurement.

### Personal cloud, for HRCloud3

A mature, crowded field. Roundups from 2026 name Nextcloud, Seafile, ownCloud, OpenCloud, Syncthing, FileBrowser & Cloudreve. One 2026 page puts Nextcloud at about 27,000 stars, but it is a blog's figure & I did not read it from GitHub. Another gives OpenCloud about 6,200. HRCloud3 has 10 stars & 29 visitors in 14 days, & the only referrer GitHub lists for it is github.com.

*Judgement:* there is no evidence of demand for another general file-sync server, & the audience for one is the homelab audience the big names already serve. Whether HRCloud3 has a different job is the Owner's call, & a question for its builders, not for Town_Crier.

### Scanning, HRProtect & HRProprietary

Not researched. ScanCore's one strong signal is Google. See the plan.

### The self-hosting community

The selfh.st 2025 survey drew 4,081 completed responses. [Linuxiac](https://linuxiac.com/self-hosters-confirm-it-again-linux-dominates-the-homelab-os-space/) & [It's FOSS](https://itsfoss.com/opinion/self-hosting-rising/) report that more than four in five run Linux & that Docker is the leading way to run services. The survey's own page gives no figure on who pays for projects, so I do not use one. It is a survey of the newsletter's readers, & readers of a self-hosting newsletter are more committed than most.

## What third parties say about us

- **Format counts differ.** Our README gives 530+ & the register carries it as CLM-0008. A roundup says 445. libhunt says 445. A listing site says 530+. **Our own Docker Hub short description says 490+.** Third-party pages copy numbers from one moment & keep them.
- **Wrong kind of software.** One directory describes HRConvert2 as open-source human resources software for small businesses. Almost certainly an automatic mistake from the first letters of the name. I did not check how many sites do it.
- **AlternativeTo.** HRConvert2's listing has 1 like & 3 comments, one of them the Owner's own.
- **Listings that bring readers.** opensourcealternatives.to & mariushosting.com each sent visitors in the last 14 days, & AlternativeTo holds a listing.

## What I do not know

1. **Who runs it at work.** Nothing here tells a school from a hobbyist.
2. **Why the stars peaked in 2023 & 2024**, & why they have slowed.
3. **Whether Docker pulls are many people or a few updating often.**
4. **Anything about ScanCore's, HRCloud3's, HRProtect's or HRProprietary's competitors beyond roundups.**
5. **Whether any of the Owner's own contacts match this picture.** Only he knows who writes to him.

## The plan

Town_Crier works only from what platforms already give. Each step costs the Owner nothing unless it says so.

1. **Keep a snapshot log, at least every 14 days.** GitHub forgets traffic after 14 days. I can read it only when this chat is open, so a gap longer than that loses the data. Each row of the log below is one reading, never overwritten.
2. **Research the scanning field.** What ScanCore & HRProtect are compared with, & who writes about them. Search, aggregate, no names.
3. **Read the 21 bug reports** for what people were trying to do when it broke. Titles & kinds only.
4. **Check the places people list self-hosted tools**, such as awesome lists & newsletters, to see whether we are in them & what they say about us.
5. **Ask users one public question, if the Owner agrees.** A draft is below. It collects nothing but the replies people choose to write.
6. **Write a short summary for the Owner** when steps 2 to 4 are done, with what it means for TC-RES-001's ranking.

## For the Owner

These are the Owner's to do or decide. None is urgent.

- **Fix the Docker Hub short description** if it should match the README. It says 490+ formats, & the README & our register say 530+.
- **Ask the directory that calls HRConvert2 HR software to correct it**, if you want to. I have not looked for others.
- **Say whether you want to ask users one question.** A draft, in your voice, for a post on the HRConvert2 discussions page:

  > Who uses HRConvert2, & for what? If you run it, tell me in a line what you convert & where you run it: home server, a NAS, a school, an office, a VPS. Share nothing private. I do not collect emails & I do not run a survey tool; your reply here is the whole record. I will use the answers to decide what to write about & what to fix.

  It claims nothing about the product, & it holds no tracking. Replies are public, so users decide what they say.
- **Tell me anything you know** about who has written to you about HRConvert2, HRCloud3 or ScanCore. A type of person is enough, with no names.

## Snapshot log

One row per reading, newest at the bottom. All GitHub API numbers; Docker Hub from its public API. Traffic columns cover the 14 days to the date.

| Date | HRConvert2 stars | Forks | Views | Visitors | Docker Hub pulls | Top referrer |
| :--- | :-: | :-: | :-: | :-: | :-: | :--- |
| 2026-12-30 | 1,412 | 82 | 318 | 186 | 100,608 | Google, 20 visitors |

## Sources

Read 2026-12-30 unless noted.

- GitHub API, `zelon88/*`: repository counts, traffic, referrers, paths, clones, stargazer dates, forks, issues, pull requests.
- Docker Hub public API, `zelon88/hrconvert2`: pull count & description.
- ConvertX: [AlternativeTo](https://alternativeto.net/software/convertx/about/), [Docker Hub](https://hub.docker.com/r/c4illin/convertx) & a stored copy of its GitHub page.
- Stirling-PDF: a stored copy of its GitHub page, & [a 2026 roundup](https://cococonvert.com/blog/open-source-file-converter-alternatives).
- Roundups: [sliplane, *5 Awesome ConvertX Alternatives*](https://sliplane.io/blog/5-awesome-convertx-alternatives); [SnapOtter's README](https://raw.githubusercontent.com/snapotter-hq/SnapOtter/main/README.md).
- Listings: [opensourcealternatives.to](https://www.opensourcealternatives.to/item/hrconvert2), [AlternativeTo](https://alternativeto.net/software/hrconvert2/about), [libhunt](https://www.libhunt.com/l/php/topic/file-converter), [sugggest.com](https://sugggest.com/software/hrconvert2).
- Personal cloud: [SSD Nodes](https://www.ssdnodes.com/blog/nextcloud-alternatives/), [xCloud](https://xcloud.host/nextcloud-alternatives/), [LumaDock](https://lumadock.com/tutorials/nextcloud-alternatives), [dev.to on Nextcloud](https://dev.to/royce_fabbd83cb268312e928/self-host-nextcloud-google-drive-alternative-2026-172k).
- Self-hosting survey: [selfh.st 2025 results](https://selfh.st/survey/2025-results/), [Linuxiac](https://linuxiac.com/self-hosters-confirm-it-again-linux-dominates-the-homelab-os-space/), [It's FOSS](https://itsfoss.com/opinion/self-hosting-rising/).

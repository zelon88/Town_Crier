# Funding & visibility checklist

**Status:** ACTIVE
**Owner:** Justin Grimes
**Drafted:** 2026-12-10

Eighteen small jobs that raise funding odds & visibility, ordered by effort. None needs product code. Tick them off as they are done.

## Today, under an hour each

- [ ] Apply for GitHub Sponsors at github.com/sponsors/zelon88. Pick three or four tiers & make one aimed at companies. Personal-account sponsors pay no fee.
- [ ] Replace the email link in the profile README's *Support the work* section with the Sponsors link. The README already has a note marking the spot.
- [ ] Give every product repository a `FUNDING.yml`, or create one `zelon88/.github` repository with the defaults, so each repository shows a Sponsor button.
- [x] Submit the [Secure Open Source Fund application](../FUNDING/GITHUB_SECURE_OPEN_SOURCE_FUND.md) once the eight items at the top of that document are settled.
- [ ] Set HRConvert2's repository topics: `self-hosted`, `file-converter`, `docker`, `php`, `sandbox`, `privacy`. Pin HRConvert2, ScanCore & Purple_Team on the profile.

## This week, one to three hours each

- [ ] Put a screenshot or a 20 second GIF at the top of the HRConvert2 README, with a one-line Docker command to run it above the fold.
- [ ] Add issue templates to HRConvert2: bug report, feature request & *I am using this*.
- [ ] Open Discussions on HRConvert2 only, with *Show your setup* & *Q&A* boards. Pin a post asking who is using it. Leave the other repositories for later, because moderating each one costs time.
- [ ] Label five issues `good first issue`. Start with translations: 26 language packs are a gentle way in for a new contributor.
- [ ] `GOVERNANCE.md` is written, as `.github/GOVERNANCE.md` in HRConvert2 pull request #186, & waits for the smoke test. Link it from the README once it merges. It was asked for as: the Owner, Orchestrator & Purple Team roles, how releases are approved, how security reports are handled. Link the Quality Manual. The fund requires it.
- [x] *Work with me*: the Owner's *Hire Me* section in his profile README serves as the page (decided 2026-12-18). The longer page in the [CAM-0001 post pack](../CAMPAIGNS/CAM-0001_POSTS.md) is optional.
- [ ] Settle the profile README lines that carry wording the Purple_Team records bar: *No third party connections*, *Nothing ever leaves it*, *every converter locked in a sandbox*, *runs on a Raspberry Pi*, *security-first*. Replace them with cleared or hedged wording, or record the decision in CAM-0001.
- [ ] Polish the Docker Hub overview: what it is, the run command, a screenshot, & links to Sponsors & the security policy.

## This month

- [ ] Publish how-to one on a site you own, such as free GitHub Pages: *Self-host a file converter with Docker*. Cross-post it to Medium & dev.to with the canonical link pointing back to your site.
- [ ] Publish how-to two for the security audience: *How HRConvert2 sandboxes untrusted files*. Keep anything still under coordinated disclosure out of it. Its sandbox claim is [CLM-0011](../CLAIMS/CLAIMS_REGISTER.md), cleared as CLR-0001: use that wording word for word, say nothing about network isolation & wait until NCR-0018 closes.
- [ ] Submit HRConvert2 to awesome-selfhosted, the selfh.st app directory, AlternativeTo, & the app stores for CasaOS or ZimaOS, Unraid & Portainer.
- [ ] Post on r/selfhosted & Show HN at the next HRConvert2 release. Lead with attacking your own converter in public & link Purple_Team. Stay at the keyboard for three hours after posting.
- [ ] Turn the replies to the *who is using it* post into an `ADOPTERS.md`, with permission. It is evidence for grants & sponsors.

## Every month

- [ ] Record stars, Docker pulls & sponsors, & refresh the [Claims Register](../CLAIMS/CLAIMS_REGISTER.md). Screenshot Insights, then Traffic, because GitHub keeps only 14 days. These are GitHub's own numbers, so the no analytics rule holds.

# Campaigns

One file per campaign, named `CAM-0001_SHORT_TITLE.md`, copied from [`TEMPLATE.md`](TEMPLATE.md). Numbers are never reused.

## Rules

- **Two at a time.** No more than two campaigns are `ACTIVE`. Everything else waits as `DRAFT`.
- **Budgeted in hours.** Each campaign names the Owner's hours it may take & a stop date, & keeps a log of what it has used. Running out of either closes it.
- **Owner approves.** A campaign becomes `ACTIVE` only when the Owner says so in the pull request that activates it.
- **Evidence first.** Every claim a campaign uses has a row in the [Claims Register](../CLAIMS/CLAIMS_REGISTER.md). A `PENDING` claim cannot be used.
- **Re-check on the day.** Before a campaign goes `ACTIVE`, re-check Purple_Team's open holds, the `CLR-` record behind every `CLEARED` claim & every number it uses. Re-check each number again if the campaign runs past 31 days.
- **Measured with what we already have.** Stars, pulls, issues, sponsors & replies, read from GitHub & Docker Hub. No tracking links to count clicks.
- **Closed means written up.** A closed campaign records what happened, including when nothing did.

## The five

Chosen from the [audience research](../RESEARCH/AUDIENCES.md). Three are for users & organisations, one is for security people & one is for developers.

| ID | Title | Audience | Hours | Stop | Status |
| :--- | :--- | :--- | :-: | :-: | :--- |
| [CAM-0001](CAM-0001_IT_PROVIDERS.md) | A converter you can install for a client | IT service providers & consultants | 8 | 2027-01-31 | **ACTIVE** since 2026-12-11 |
| [CAM-0002](CAM-0002_SCHOOLS.md) | A converter a school can run on its own server | School & district IT | 6 | 2027-03-31 | DRAFT |
| [CAM-0003](CAM-0003_MAKERS.md) | Convert 3D models on your own machine | Engineers & makers | 6 | 2027-02-15 | **ACTIVE** since 2026-12-10 |
| [CAM-0004](CAM-0004_WHERE_FILES_GO.md) | Where do your files go? | Privacy-minded people & small offices | 6 | 2027-03-15 | DRAFT |
| [CAM-0005](CAM-0005_UNTRUSTED_FILES.md) | Converting files you do not trust | Developers | 10 | 2027-03-31 | DRAFT |

## Next

1. **CAM-0003 & CAM-0001 are running.** CAM-0001's reply address, *Work with me* page & invoicing are settled. The Owner puts the page live on his profile README before the first post.
2. **CAM-0002 follows in January,** when school budgets are planned. It takes the place of whichever of the two running campaigns closes first.
3. **CAM-0004 & CAM-0005 are unblocked.** Purple_Team cleared CLM-0011 (CLR-0001) & CLM-0012 (CLR-0002) on 2026-12-10. Both campaigns use QC's wording word for word & say nothing about network isolation. Hold the sandbox paragraph until NCR-0018 closes, & open the `CLR-` records before each post.
4. **Run two at a time.** Close one before opening the next.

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
| [CAM-0001](CAM-0001_IT_PROVIDERS.md) | A converter you can install for a client | IT service providers & consultants | 8 | 2027-01-31 | CLOSED 2026-12-20 |
| [CAM-0002](CAM-0002_SCHOOLS.md) | A converter a school can run on its own server | School & district IT | 6 | 2027-03-31 | DRAFT |
| [CAM-0003](CAM-0003_MAKERS.md) | Convert 3D models on your own machine | Engineers & makers | 6 | 2027-02-15 | CLOSED 2026-12-20 |
| [CAM-0004](CAM-0004_WHERE_FILES_GO.md) | Where do your files go? | Privacy-minded people & small offices | 6 | 2027-03-15 | DRAFT |
| [CAM-0005](CAM-0005_UNTRUSTED_FILES.md) | Converting files you do not trust | Developers | 10 | 2027-03-31 | DRAFT |

## Added by the Owner

| ID | Title | Audience | Hours | Stop | Status |
| :--- | :--- | :--- | :-: | :-: | :--- |
| [CAM-0006](CAM-0006_FACEBOOK_WEEK.md) | Six projects, one a day | The HonestRepair Software page on Facebook | 3 | 2027-01-10 | CLOSED 2026-12-30, cancelled |
| [CAM-0007](CAM-0007_MODEL_CHANGE.md) | What we got wrong when we changed models | Users, record readers & funders | 2 | 2027-01-31 | DRAFT |

CAM-0006 is not from the audience research. It is the Owner's own plan: one post a day for the six flagship projects. The Owner cancelled it on 2026-12-30, before any post: see its result. CAM-0007 is the Owner's request of 2026-12-29: one post about what went wrong when the Quality Manager moved to a new model.

## Next

1. **No campaign is ACTIVE.** CAM-0006 was cancelled on 2026-12-30, & CAM-0001 & CAM-0003 closed on 2026-12-20. Town_Crier's work for now is [research on our users & the market](../RESEARCH/USERS_AND_MARKET.md), by the Owner's word of 2026-12-30.
2. **CAM-0007 waits as a draft.** It is the Owner's request of 2026-12-29, one post on what went wrong when the Quality Manager moved to a new model. He decides whether & when.
3. **CAM-0002, CAM-0004 & CAM-0005 wait as drafts.** CAM-0004 & CAM-0005 use CLR-0002 word for word & hold the sandbox paragraph, because CLR-0001 is suspended.
4. **A campaign starts only when the products are steady.** Before it is activated, Town_Crier asks the Owner whether his hours & the state of the products fit it.

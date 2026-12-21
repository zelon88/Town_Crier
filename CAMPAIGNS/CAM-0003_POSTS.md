# CAM-0003 post pack

**Campaign:** [CAM-0003](CAM-0003_MAKERS.md)
**Status:** CLOSED
**Closed:** 2026-12-20. The campaign is closed. This pack stays as a record & is not used.
**Owner:** Justin Grimes
**Drafted:** 2026-12-10

Drafts for the Owner to edit & post himself. Each venue gets its own text. Nothing here has been posted.

## Before each post

The Owner, in this order:

1. **Read the community's rules on its own page, today.** If they do not let a maintainer share his own project, skip it. I could not read most of them (see *Where*).
2. **Re-check the numbers.** Stars today against the text below. If they moved, change the text & the [register](../CLAIMS/CLAIMS_REGISTER.md) row CLM-0001.
3. **Check Purple_Team's `RECORDS/HOLDS`.** On 2026-12-18 HOLD-0001 to HOLD-0004 were all released & none was open. HOLD-0004 was on HRConvert2 v4.4.6; HOLD-0001 & HOLD-0002 are on HRProprietary & HOLD-0003 on HRCloud3.
4. **Run one conversion yourself on the current release,** such as an STL into a 3MF, with a sample you made. Say only what you saw.
5. **Post as yourself.** Say you are the maintainer. Use the plain GitHub link: no short links, no parameters.
6. **Answer every reply yourself.**

## Where

Pick up to three. I did not confirm any of these as open to a maintainer's own project, except where noted.

| Venue | What I could read | What I could not | Use it? |
| :--- | :--- | :--- | :--- |
| A 3D printing community on Reddit, such as r/3Dprinting | Nothing on the rules page. My tools cannot open Reddit. Third-party pages from 2020 & 2021 say some 3D printing communities limit self-promotion. They are old & unverified. | The current rules | Owner reads the sidebar & decides. Draft A. |
| FreeCAD forum, forum.freecad.org | Nothing. The rules page sits behind bot protection. | The forum rules & which section fits | Owner reads the rules & decides. Draft B. |
| OpenSCAD discussion mailing list | [openscad.org/community](https://openscad.org/community.html) lists it. Posts are plain text & you subscribe first. | Any posting rules | Optional. Draft C. |
| Lemmy CAD communities, such as !cad@lemmy.world | A [directory page](https://activitypub.space/category/3dprinting@lemmy.world) says they exist. | Their rules | Owner reads them & decides. Use Draft A or B, reworded. |
| A Raspberry Pi community, such as r/raspberry_pi | Nothing. My tools cannot open Reddit. | The current rules | Optional, & **held**. Owner reads the rules, runs it on a Pi himself & decides. Draft D. |
| Show HN | [The Show HN rules](https://news.ycombinator.com/showhn.html), read on 2026-12-10: the project must be something people can run, asking friends to upvote is not allowed, landing pages & fundraisers do not qualify, & minor version updates are usually not enough. | n/a | **Not for this campaign.** It is a one-shot & its audience is developers. Kept for CAM-0005. |
| r/selfhosted | A [third-party mirror of its rules](https://axebps-redlib.hf.space/r/selfhosted/wiki/rules), undated. Own-project posts need disclosure & real participation. Tools are allowed on Wednesdays with the right flair. | Whether the mirror is current | **Not for this campaign.** Its audience is self-hosters, not makers. |

## Draft A: a general maker or 3D printing community

**Title:** A free, open-source converter for 3D model files that you run yourself

> I'm the maintainer of HRConvert2, a GPL-3.0 file converter you run on your own machine. For 3D models it reads STL, OBJ, FBX, glTF & more, & writes those plus 3MF & DXF. That is one corner of the 530+ formats it handles. It installs from a Docker image or directly on Debian or Ubuntu.
>
> https://github.com/zelon88/HRConvert2 (1,407 stars on GitHub)
>
> If you try it on a model you need & it fails, tell me the format. [Owner decides whether to add: I will look at it.]

## Draft B: a CAD forum

**Title:** HRConvert2, a self-hosted 3D model converter (I'm the maintainer)

> Disclosure first: I maintain this. HRConvert2 is a web app under GPL-3.0 that you install yourself, from a Docker image or directly on Debian or Ubuntu. For 3D models it reads STL, OBJ, FBX, glTF & others & writes those plus 3MF & DXF. It handles 530+ formats in all.
>
> Source & issues: https://github.com/zelon88/HRConvert2
>
> I would like to know which formats fail for you. An issue with the format & a sample you are free to share is the most useful report.

## Draft C: the OpenSCAD discussion list (plain text email)

**Subject:** HRConvert2, a self-hosted converter for STL & other 3D formats (maintainer here)

> Hello, I maintain HRConvert2, a GPL-3.0 converter you install yourself. If you export STL from OpenSCAD & want 3MF, OBJ or DXF out, it writes those, & it handles 530+ formats in all. It runs from a Docker image or a Debian or Ubuntu install.
>
> https://github.com/zelon88/HRConvert2
>
> If it fails on a model, tell me the format.

## Draft D: a Raspberry Pi community

**HOLD.** Do not post until the Owner has run HRConvert2 on a real Pi himself. The README lists a Raspberry Pi Model B+ as the *minimum* hardware, nothing has tested it, & the Docker Hub page does not show which CPU architectures the image is built for. A reader with a newer Pi will try the Docker image first. Once the Owner has run it, he says in his own words which model he used & what he saw, & the CLM-0010 row is updated with that.

**Title:** HRConvert2, a self-hosted file converter: has anyone tried it on a Pi? (I'm the maintainer)

> I maintain HRConvert2, a GPL-3.0 file converter you run yourself. Its README lists a Raspberry Pi Model B+ as the minimum hardware. [Owner adds what he saw on his own Pi.] It handles 530+ formats. For 3D models it reads STL, OBJ, FBX, glTF & more, & writes those plus 3MF & DXF. You can run it from a Docker image or install it directly on Debian or Ubuntu.
>
> https://github.com/zelon88/HRConvert2 (1,407 stars on GitHub)
>
> If you try it on a Pi, tell me which model & how it went.

**Claims used, all drafts:** CLM-0001, CLM-0004, CLM-0008, CLM-0010, CLM-0015, CLM-0016.

## Do not say

- Anything about how 3D files are read, checked or hardened, about the libraries behind them, or about any report or patch sent to another project. Those are embargoed until the other project publishes.
- That it reads 3MF files. The README lists 3MF as a format it writes.
- Any format that is not in the README's table.
- A speed, accuracy or quality figure, or *lossless*.
- *Secure*, *safe* or *private*, anything about network isolation, & *your files never leave your server*. The Purple_Team records bar them.
- A count of people, & *thousands of users*.
- That it runs on a Raspberry Pi, or that the Docker image runs on ARM. Only the README's own wording is allowed, until the Owner has tested it.

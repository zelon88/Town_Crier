# CAM-0001 prep pack

**Campaign:** [CAM-0001](CAM-0001_IT_PROVIDERS.md)
**Status:** DRAFT
**Owner:** Justin Grimes
**Drafted:** 2026-12-11

What CAM-0001 needs before the Owner can approve it, & the drafts he sends himself once it is approved. Nothing here has been sent or posted. CAM-0001 stays `DRAFT` in this pull request: the campaign's own pushback says not to activate it until a reply has somewhere to land.

## Before it goes ACTIVE

The Owner settles all four. Each is his alone under the Charter, section 4.

1. **A reply address.** The email address that replies & enquiries go to.
2. **A *Work with me* page,** live where the Owner chooses: the profile README or a page on a site he owns. Not a product repository, which Town_Crier does not touch. Draft below.
3. **A way to invoice at small amounts.** GitHub's invoiced sponsorship starts at $5,000 an invoice, so it does not fit ([research](../RESEARCH/AUDIENCES.md)). Two routes that need no new tool from Town_Crier: an invoice the Owner writes & sends himself, or a payment service's invoicing, which charges a fee on each payment. Which one, & the prices, are the Owner's.
4. **Up to 10 names.** Providers or consultants the Owner already knows or has worked with. **Keep this list out of this repository.** It is public, & the Charter's honest-engagement rule names no one without their permission. The Owner keeps the list, & the dates he sent each email, privately.

Then, on the day it is activated:

- **Re-check the numbers** the email uses against the [register](../CLAIMS/CLAIMS_REGISTER.md): CLM-0004, CLM-0005, CLM-0008, CLM-0016 & CLM-0017. None moves often, but CLM-0017's page should still be up.
- **Check Purple_Team's `RECORDS/HOLDS`.** On 2026-12-11 no hold was open on HRConvert2.
- **No `CLEARED` claim is used,** so the clearances that lapse on 1 January do not touch this campaign.
- **Two at a time.** With CAM-0003 running, CAM-0001 is the second. Nothing else may be `ACTIVE` while both run.

## The email

From the campaign file, unchanged. The Owner sends each one himself, from his own address, a few days apart, & opens each with a line of his own for that person. No lists & no bulk sends.

**Subject:** A file converter you can install for a client

> Hi [name], I maintain HRConvert2, an open-source file converter you run on your own server. It comes as a Docker image or a direct install on Debian or Ubuntu, it converts 530+ formats & it is GPL-3.0. It has been developed in the open since February 2018. In March 2025 the FBI's Denver office warned that criminals use free online document converters to load malware.
>
> Would you try it on a test server & tell me what you find? [Owner decides whether to add: I also do setup & support.]
>
> Justin

If the Owner adds the setup & support line, it links the *Work with me* page with a plain link: no parameters & no short link.

## Draft: *Work with me* page

> ## Work with me
>
> I'm Justin Grimes. I maintain HRConvert2 & the other HonestRepair Software projects. The software is free under the GPLv3. If you would like help running it, I can do:
>
> - **Setup:** installing HRConvert2 on your server or a client's, from a Docker image or directly on Debian or Ubuntu.
> - **Support:** help when something breaks, & answers about how it works.
> - **Other licensing:** if the GPLv3 does not fit how you want to use it, ask. [Owner decides whether to offer this.]
>
> Email [reply address] with what you need, & I will reply with a quote.

**Claims used:** CLM-0004, CLM-0016. No price, client, customer count or response time: none is in the register, & prices & licensing are the Owner's.

## Draft: one post in a provider community

Optional, & only where the community's rules let a maintainer share his own project. A provider community on Reddit, such as r/msp, is one candidate. I could not read its rules: my tools cannot open Reddit. If the rules do not allow it, skip it.

**Title:** I maintain an open-source file converter you can run on a client's server

> Disclosure: I'm the maintainer. HRConvert2 is a file converter you run on your own server, instead of sending files to an online service. It's a Docker image or a direct install on Debian or Ubuntu, it converts 530+ formats, & it's GPL-3.0, in the open since 2018. In March 2025 the FBI's Denver office warned that criminals use free online document converters to load malware.
>
> https://github.com/zelon88/HRConvert2
>
> If you try it on a test server, I'd like to hear what you find.

**Claims used:** CLM-0004, CLM-0005, CLM-0008, CLM-0016, CLM-0017.

## Do not say

- A price, a client's name, a customer count or a response time.
- *Secure*, *safe*, *private*, *compliant* or *certified*, or that it makes a client compliant.
- That files never leave the server, or anything about network isolation. The Purple_Team records bar them.
- Anything about how files are read or checked, the libraries behind the converters, or any report or patch sent to another project. Those are embargoed until the other project publishes.

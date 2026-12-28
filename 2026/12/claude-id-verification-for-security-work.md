---
title: "Claude ID verification for security work: the full trade"
date: 2026-12-28
canonical: https://dev.to/readtheinference/claude-id-verification-for-security-work-the-full-trade-208f
sources:
  - https://www.comentr.com/aiml/01MAE52ZVHW781P059B8JC3B27
  - https://news.ycombinator.com/item?id=51002442
  - https://support.claude.com/en/articles/14604842-real-time-cyber-safeguards-
  - https://support.claude.com/en/articles/14328960-identity-verification-on-claude
  - https://news.ycombinator.com/item?id=51019938
---

# Claude ID verification for security work: the full trade

Claude ID verification comes up when its cyber safeguards block security work, like auditing your own site. Individuals on paid plans can get Defense Access by showing a physical government photo ID, maybe a live selfie held by Persona, and accepting required data retention. Both rules sit in Anthropic's help pages [Real-time cyber safeguards](https://support.claude.com/en/articles/14604842-real-time-cyber-safeguards-) and [Identity verification on Claude](https://support.claude.com/en/articles/14328960-identity-verification-on-claude).

## Why did Claude stop a paying user's own audit?

Claude most likely stopped because its cyber safeguards flagged the work, and one developer's claim that it would not finish a check of his own site until he showed ID now has 1,774 points and 530 comments on Hacker News. That many votes suggest plenty of paying users have hit the same wall. The thread is titled [Claude won't finish an XSS audit on my own website without Defense Access](https://news.ycombinator.com/item?id=51002442).

Ian gives his own account in a [post on Comentr](https://www.comentr.com/aiml/01MAE52ZVHW781P059B8JC3B27). He says Claude pushed back on a security audit of his own website, so he applied for higher access, completed a face scan and an ID check, and was accepted. Those steps are his account, and the refusal itself sits in screenshots we could not read.

One commenter in the thread reports the message they got: "This content was flagged for possible cybersecurity risk." That flag is the gate the rest of this piece is about.

## What is the Cyber Verification Program?

The Cyber Verification Program is Anthropic's route for people whose legitimate security work gets blocked by Claude's safeguards, with validating exploits and running authorized penetration tests given as examples. It has three tiers: Defense Access, Red Team Access and Specialized Access. Only Defense Access is open to individuals.

| Tier | What it covers | Who can apply | Plans | Extra controls |
|---|---|---|---|---|
| Defense Access | Security operations, incident response, malware analysis, vulnerability triage | Individuals and organizations | Pro, Max, Ultra, Team, Enterprise, API | MFA, API keys rotated at least every 7 days |
| Red Team Access | Authorized pen testing, red teaming, exploit development | Organizations only | Enterprise, API | Up to 75 approved users |
| Specialized Access | Authorized testing of critical infrastructure | Organizations only | Enterprise, API | Up to 25 approved users, reviewed with the US government |

A solo developer can only ever get Defense Access, whose listed scope names triage and defence but not exploit work or pen testing. In our view, that leaves independent researchers in an odd spot, since the program's own examples of blocked work are the kind its individual tier does not list. We expect more threads like Ian's until Anthropic says whether testing your own site counts as Defense Access work.

## How do you apply for Defense Access?

You apply for Defense Access through Anthropic's Verification Portal, in five steps. The help page lists them in this order:

1. Sign in to the Verification Portal with your Anthropic account and set up billing.
2. Choose "Cyber Verification Program", click Apply, complete the form and accept the terms.
3. Verify your identity with a physical government photo ID, and be ready for a live selfie if asked.
4. After approval, on most products an admin assigns the program to the right roles or workspaces.
5. Keep MFA on and rotate API keys at least every seven days.

The rules get stricter on 28 February 2027, when Defense Access starts requiring phishing-resistant MFA and stops allowing static or long-lived API keys. Approval also does not end every block, since Anthropic says approved users may still see some refusals and classifier blocks while it reduces false positives.

## What ID does Claude accept?

Claude accepts only original physical government photo IDs that are legible, undamaged, not expired and show your photo. The rules on Anthropic's identity verification page break down like this:

- Accepted: passports, driver's licences, state or provincial ID cards and national ID cards.
- Not accepted: photocopies, screenshots, scans, photos of a photo, digital or mobile IDs, non-government IDs and temporary paper IDs.

If a check fails, you get multiple attempts, and after that you can use the help form. Our read is that anyone who only carries a digital licence should find the physical card first.

## Who keeps your face scan?

Persona keeps your ID and selfie, not Anthropic, according to Anthropic's identity verification page. Anthropic says it does not copy or store those images itself, though it can reach the records through Persona's platform when needed, such as to review an appeal. It also says it is not using identity data to train its models.

The page gives no retention period for the images, and we will not guess one. In our view, this is the weakest part of the trade, because you hand a third party your face with no end date stated.

## Does enrolling mean your chats are kept?

Yes, data retention is required for everyone enrolled in the program. The program also sends automated safety flags to human review by default, and Anthropic says it may review, narrow or withdraw access at any time at its own discretion. Our 23 December story covers retention in more depth.

## Can Claude ask for ID outside security work?

Yes, Anthropic says verification can also be requested for certain capabilities or as part of routine platform integrity checks. In the [Tell HN: Claude is stopping my everything](https://news.ycombinator.com/item?id=51019938) thread, which has 1,649 points, one commenter says Claude asked him to upload his ID while he was researching lobbying. That is one user's claim, and we could not confirm it.

In short, you give Persona your ID and maybe your face, you let Anthropic keep your chats, and as an individual you get Defense Access and no higher tier. Our view is that many solo developers will accept that for their own sites, and that Anthropic should publish the image retention period before more of them do.

## Frequently asked questions

### Can I use a photo or scan of my ID for Claude verification?

No. Anthropic accepts only an original physical government photo ID and refuses photocopies, scans, digital IDs and temporary paper IDs.

### Does Anthropic store my selfie?

Anthropic says Persona collects and holds your ID and selfie, and that Anthropic does not copy or store the images. Its page publishes no retention period for them.

### Can an individual get Red Team Access to Claude?

No, individuals can only apply for Defense Access. Red Team Access and Specialized Access are for organizations on Enterprise or API plans.

### Is Claude Defense Access available on the Pro plan?

Yes. Defense Access is open on Pro, Max, Ultra, Team, Enterprise and API plans.

### Will Claude still refuse security requests after I am approved?

It can. Anthropic says approved users may still see some refusals and classifier blocks while it reduces false positives.

## Sources

- [Claude won't finish an XSS audit on my own website without Defense Access](https://news.ycombinator.com/item?id=51002442), Hacker News
- [Ian's post on Comentr](https://www.comentr.com/aiml/01MAE52ZVHW781P059B8JC3B27)
- [Real-time cyber safeguards](https://support.claude.com/en/articles/14604842-real-time-cyber-safeguards-), Claude Help Center
- [Identity verification on Claude](https://support.claude.com/en/articles/14328960-identity-verification-on-claude), Claude Help Center
- [Tell HN: Claude is stopping my everything](https://news.ycombinator.com/item?id=51019938), Hacker News

If a fact in this take is wrong, please open an issue and cite the source.

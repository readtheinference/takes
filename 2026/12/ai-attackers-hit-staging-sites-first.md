---
title: "AI Attackers Hit Staging Sites First: The One Check to Run"
date: 2026-12-24
canonical: https://dev.to/readtheinference/ai-attackers-hit-staging-sites-first-the-one-check-to-run-3d6c
sources:
  - https://blog.cloudflare.com/defending-against-ai-powered-cyber-attacks/
  - https://techcrunch.com/2026/12/23/cloudflare-reports-3000-jump-in-cyberattack-response-calls-in-december-as-ai-hacking-takes-off/
---

# AI Attackers Hit Staging Sites First: The One Check to Run

Yes. [Cloudflare says](https://blog.cloudflare.com/defending-against-ai-powered-cyber-attacks/) attackers using agentic AI tools are going after staging, development, test and QA sites, which often lack production-level monitoring, patching and access controls. To protect yours, list every domain and subdomain you own, then put a login in front of anything that is not production.

## Which of your subdomains are open without a login?

Any subdomain that loads in a private browser window without asking you to sign in is open, and with Cloudflare counting a 3,000% rise in incident response calls since December 1, that list is worth making today. Write down every subdomain, preview URL and default platform address you own, then open each one while logged out.

Anything that loads is the weak spot. The attacks Cloudflare describes start on exactly these forgotten hosts, so if you only do one thing after reading this, we think it should be that list.

## What did Cloudflare actually report?

Cloudflare reported that its REACT Incident Response Unit has seen a 3,000% increase in incident response calls since December 1. In [its blog post on defending against AI-powered cyber attacks](https://blog.cloudflare.com/defending-against-ai-powered-cyber-attacks/), it says multiple threat actors, including nation-states going after government targets, are using what it calls agentic offensive frameworks (AOFs) to speed up their campaigns. It says those attackers are focusing on staging, development, test and QA sites.

The number needs care. [TechCrunch notes](https://techcrunch.com/2026/12/23/cloudflare-reports-3000-jump-in-cyberattack-response-calls-in-december-as-ai-hacking-takes-off/) that the figure has no stated baseline and that Cloudflare did not respond to a request for more detailed data. REACT only launched in October 2025, and Cloudflare does not say how many customers use it.

Our view: this is a rise in calls to one vendor's young unit, from a company that sells the fix, so it does not measure all attacks. The targeting detail underneath is the part worth your time.

## Why do AI tools find test sites first?

AI tools find test sites first because guessing costs them very little and test sites are rarely watched. Cloudflare says agentic offensive frameworks turn routine error messages into detailed attack guides, adjusting their requests after each server error. In one case it describes, an attacker tried about 3,000 numbered pull-request preview URLs, and about 800 of them responded. In another, an unprotected default platform address was reachable while the custom domain sat behind the company's defenses.

Our read is that a person working by hand would give up long before 3,000 guesses, and an agent has no reason to. That makes the forgotten copy, the one nobody checks, the cheapest place to start.

## What is on a staging site worth stealing?

Often the same things as on the live site: Cloudflare says non-production sites frequently contain production code, credentials or cloned data. Its examples of exposed non-production hosts include UAT portals, public pull-request preview URLs, default routes and forgotten regional APIs.

Credentials are the part that scales. Cloudflare says agentic tools can quickly work through massive lists of credentials, and in one case it describes, a single read-only token exfiltrated more than 28 GB of data in about 10 hours. Our take: a copy of your site is often a copy of its secrets.

## Live site vs staging: where the gaps are

The gaps are in monitoring, patching, access controls and edge protection, plus whether anyone remembers the host exists. The table uses only the weaknesses Cloudflare names, with a general fix for each.

| Area | Typical live site | Staging, preview or default address | General fix |
|---|---|---|---|
| Monitoring | Production-level monitoring | Often below production level | Alert on it like production |
| Patching | Patched as part of normal work | Often left behind | Patch with production, or delete |
| Access controls (login) | Access controls in place | Often loads for anyone | Put a login in front of the host |
| Edge protection and WAF mode | Custom domain sits behind the company's defenses | A default address can be reachable outside them | Close or protect default addresses; set WAF rules to block |
| Does anyone remember it? | Yes, it is the product | Old previews and regional APIs get forgotten | Keep an inventory; remove unused hosts |

## How do I lock down a staging site?

You lock it down by finding every address it lives at and putting a login in front of each one. Steps 1 to 3 below follow [Cloudflare's advice](https://blog.cloudflare.com/defending-against-ai-powered-cyber-attacks/) without the product names. Steps 4 and 5 are common practice that follows from its findings, not part of Cloudflare's own list.

1. Inventory every domain, subdomain and API endpoint, including pull-request previews and default platform URLs.
2. Put a login in front of every non-production host, using a host-level password or an identity login.
3. If you use a WAF, switch its rules from log-only to blocking.
4. Change any real credentials that were ever on a test copy.
5. Delete previews and test hosts you no longer use.

One common mistake is treating robots.txt as protection. It only asks search engines not to index pages, so the site stays out of search results but still loads for anyone who guesses the URL.

## What we still do not know

We still do not know how big the rise really is or who is behind it. The 3,000% has no stated baseline, and Cloudflare does not name the nation-states it mentions. [TechCrunch](https://techcrunch.com/2026/12/23/cloudflare-reports-3000-jump-in-cyberattack-response-calls-in-december-as-ai-hacking-takes-off/) also cites a Reuters report about cyber firms turning away hack victims, which we have not checked ourselves.

What we would bet on is the targeting pattern, because cheap guessing favors whatever nobody is guarding. So run the one check: list your subdomains and open each in a private window. How many did your list turn up?

## FAQ

### Does a 3,000% rise mean AI attacks went up 3,000%?

No. It is a rise in incident response calls to Cloudflare's REACT unit since December 1, with no stated baseline, so it does not measure all attacks.

### What is an agentic offensive framework?

It is Cloudflare's term for AI agent tools that run attack steps on their own, such as guessing URLs and adjusting after each error. Cloudflare says attackers use them to speed up their campaigns.

### Is robots.txt enough to protect a staging site?

No. robots.txt only asks search engines not to index pages, so put a real login in front of the site instead.

### Are preview links from hosting platforms at risk?

They can be. Cloudflare describes an attacker guessing about 3,000 numbered pull-request preview URLs and getting responses from about 800.

### Do I need to buy a security product to fix this?

No. Listing every subdomain, adding a login to non-production hosts and removing unused ones work on any stack.

## Sources

- [Cloudflare blog: Defending against AI-powered cyber attacks](https://blog.cloudflare.com/defending-against-ai-powered-cyber-attacks/)
- [TechCrunch: Cloudflare reports 3,000% jump in cyberattack response calls in December as AI hacking takes off](https://techcrunch.com/2026/12/23/cloudflare-reports-3000-jump-in-cyberattack-response-calls-in-december-as-ai-hacking-takes-off/) (23 December 2026)

If you think a fact in this take is wrong, please open an issue and we will check it.

---
title: "FaceStealer: How to Spot a Fake Zoom Call Before You Click"
date: 2026-12-28
canonical: https://dev.to/readtheinference/facestealer-how-to-spot-a-fake-zoom-call-before-you-click-3fgp
sources:
  - https://techcrunch.com/2026/12/26/north-korean-crypto-hacks-are-reportedly-powered-by-ai-and-social-engineering/
  - https://thehackernews.com/2026/11/fbi-says-north-korean-hackers-stole.html
---

# FaceStealer: How to Spot a Fake Zoom Call Before You Click

The FaceStealer video call scam is a North Korean scheme that took over $400 million in crypto, per the FBI. A hijacked contact invites you to a Zoom or Teams call and plays a prerecorded video of someone you know. A fake error then says nobody can hear you, and [its fix is malware](https://thehackernews.com/2026/11/fbi-says-north-korean-hackers-stole.html). Never run it.

## What is the FaceStealer scam?

FaceStealer is the FBI's name for a North Korean fake-meeting operation that took more than $400 million in crypto over roughly 18 months. The FBI also seized the campaign's cloud infrastructure and more than 900 victim webcam recordings, [as The Hacker News reports](https://thehackernews.com/2026/11/fbi-says-north-korean-hackers-stole.html). It links the activity to [Sapphire Sleet, also called BlueNoroff and APT38](https://helpnetsecurity.com/2026/11/13/fbi-north-korean-fake-zoom-calls).

The reach may be wider than the FBI's count. [TechCrunch, summarizing a Wall Street Journal review of the group's server data](https://techcrunch.com/2026/12/26/north-korean-crypto-hacks-are-reportedly-powered-by-ai-and-social-engineering/), says that data includes information stolen from more than 1,400 victims.

Our view: the number developers should sit with is the 900 recordings. Each one is a real face that can be shown to someone else.

## Check the meeting link first

The meeting link is the first thing you can check yourself, and a few lines of Python do it. The sender's name proves nothing, since invites come from earlier victims' hijacked Telegram, LinkedIn, Slack and Discord accounts. The link arrives shortly before the call and points at a look-alike domain such as uu01webzoom[.]us, [Help Net Security reports](https://helpnetsecurity.com/2026/11/13/fbi-north-korean-fake-zoom-calls).

That is a typosquatted Zoom link. This standard-library script accepts only zoom.us, teams.microsoft.com or a real subdomain of either.

```python
import sys
from urllib.parse import urlparse

OFFICIAL = ("zoom.us", "teams.microsoft.com")

def check(url):
    host = (urlparse(url).hostname or "").lower().rstrip(".")
    for domain in OFFICIAL:
        if host == domain or host.endswith("." + domain):
            return f"OK       {host} belongs to {domain}"
    return f"WARNING  {host or 'no host'} is not zoom.us or teams.microsoft.com"

for link in sys.argv[1:]:
    print(check(link))
```

Save it as `check_link.py` and pass it the invite links. Here it is on a look-alike and on a link that hides its real host behind an `@`:

```text
$ python3 check_link.py "https://uu01webzoom.us/j/8823" "https://zoom.us@evil.example/j/1"
WARNING  uu01webzoom.us is not zoom.us or teams.microsoft.com
WARNING  evil.example is not zoom.us or teams.microsoft.com
```

The look-alike fails because it does not end in `.zoom.us`, and the second because `urlparse` treats the text before the `@` as a username. If a link you trust gets a warning, ask the sender by phone.

## How does the fake call play out?

The fake call runs in seven steps, and step 5 is the one that matters. This is the [FBI's sequence, per Help Net Security](https://helpnetsecurity.com/2026/11/13/fbi-north-korean-fake-zoom-calls):

1. A message arrives from the real, hijacked account of someone you know.
2. A Calendly invite sets the time.
3. The meeting link arrives shortly before the call.
4. A prerecorded webcam video of that contact plays.
5. A chat message says the others cannot hear you. This is the moment that matters.
6. You are walked through an update, a script or a command to paste into the terminal.
7. The fix installs a cookie harvester, keyloggers, a screen capturer and a backdoor.

Steps 1 to 4 only build trust. In our view step 5 is also the easiest to refuse, since a meeting app has no reason to need a terminal command from you.

## Why is a familiar face no longer proof?

A familiar face is no longer proof because the video is often real footage, recorded on an earlier call and replayed. The FBI says stolen footage of real victims makes up most of the scheme, and that deepfake quality "only needs to be good enough to pass as webcam video." [The Justice Department says](https://thehackernews.com/2026/11/fbi-says-north-korean-hackers-stole.html) the group also uses AI to make deepfake videos of well-known crypto and Web3 figures to play in meetings.

[TechCrunch describes one case](https://techcrunch.com/2026/12/26/north-korean-crypto-hacks-are-reportedly-powered-by-ai-and-social-engineering/). A crypto founder was tricked into a video meeting that compromised his computer and recorded his face. His contacts, believing they were on video calls with him, then had their computers compromised and their crypto stolen.

Our take: the video can be real and the person still absent. The reports don't say which AI tool made which video.

## Where do AI tools fit in?

AI tools show up at nearly every stage of the operation, according to the WSJ's review of server data [as reported by TechCrunch](https://techcrunch.com/2026/12/26/north-korean-crypto-hacks-are-reportedly-powered-by-ai-and-social-engineering/). The report names Google's Gemini, Anthropic's Claude, OpenAI's ChatGPT and xAI's Grok, but not which tool did which task. The products were misused. Nothing in our sources says any company knowingly helped, and the companies' responses are not in the reports.

Our read: AI mattered here for scale more than for any single trick. It likely let one crew work through data from more than 1,400 victims, while the attack stayed low-tech: a replayed face and a fake error.

## What should you do if a call asks you to run a fix?

Leave the call without running anything, then check with the person another way. Each row follows the [FBI's advice, per Help Net Security](https://helpnetsecurity.com/2026/11/13/fbi-north-korean-fake-zoom-calls).

| If you see this | Do this |
|---|---|
| The link changed or came at the last minute | Confirm through a second channel, such as a phone call |
| The page asks for an update, script or terminal command | Leave and rejoin through the official Zoom or Teams app with the invite code |
| You are asked to turn on your camera first | Keep the webcam off until you can see, hear and talk with them |
| You keep crypto on this machine | Hold small amounts in browser extension wallets, and no recovery phrases or keys on the device |
| You already ran the fix | Create a new wallet on a clean device and move your funds |

Developers are targets too. The group got the maintainer of a major open-source JavaScript library to run the fix and used his access to create malicious dependencies, which were caught quickly. The FBI has seen similar attempts against npm and Rust crate maintainers, so we think anyone who publishes packages should adopt a no-fixes-during-calls rule.

## Is FaceStealer behind the Binance hack?

No source we read ties FaceStealer to the Binance hack. The FBI said the group behind FaceStealer is distinct from the North Korea-linked entity behind the Binance theft, [BleepingComputer reports](https://bleepingcomputer.com/news/security/us-disrupts-north-korean-campaign-behind-400-million-crypto-theft).

[TechCrunch reports](https://techcrunch.com/2026/12/26/north-korean-crypto-hacks-are-reportedly-powered-by-ai-and-social-engineering/) that before Binance's $6.3 billion breach, North Korean hackers had compromised the computers of at least five Binance workers. Binance told the WSJ it was aware and had addressed those breaches.

## Frequently Asked Questions

### Does Zoom or Teams ask you to run a script to fix audio?

Treat any request to paste a command or install an update during a call as an attack. The FBI advises never running scripts or pasting code to fix a meeting app.

### Were the faces on these calls deepfakes?

Mostly no. The FBI says most of the footage is real webcam video stolen from earlier victims, though AI deepfakes of well-known crypto figures are used too.

### Did OpenAI, Anthropic, Google or xAI help the hackers?

Reports say their tools were misused at nearly every stage. They do not say which tool did what, or that any company knowingly helped.

### How do I check if a meeting invite is real?

Confirm it through a different channel, such as a phone call. Then join through the official app with the meeting code instead of the link you were sent.

### What should I do if I already ran the fix?

Assume the machine is compromised. As the FBI advises, create a new wallet on a clean device and move your funds into it.

## Sources

- [TechCrunch: North Korean crypto hacks are reportedly powered by AI and social engineering (26 December 2026)](https://techcrunch.com/2026/12/26/north-korean-crypto-hacks-are-reportedly-powered-by-ai-and-social-engineering/)
- [The Hacker News on the FBI's FaceStealer alert (November 2026)](https://thehackernews.com/2026/11/fbi-says-north-korean-hackers-stole.html)
- [Help Net Security on the FBI's fake Zoom call warning (13 November 2026)](https://helpnetsecurity.com/2026/11/13/fbi-north-korean-fake-zoom-calls)
- [BleepingComputer: US disrupts North Korean campaign behind $400 million crypto theft](https://bleepingcomputer.com/news/security/us-disrupts-north-korean-campaign-behind-400-million-crypto-theft)

If a fact here is wrong, please open an issue and we will check it against the sources.

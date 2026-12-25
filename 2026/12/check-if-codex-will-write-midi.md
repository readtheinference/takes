---
title: "How to Check if Codex Will Write MIDI Again (Dec 2026)"
date: 2026-12-25
canonical: https://dev.to/readtheinference/how-to-check-if-codex-will-write-midi-again-dec-2026-1lbl
sources:
  - https://help.openai.com/en/articles/6825453-chatgpt-release-notes
  - https://github.com/openai/codex/issues/70477
  - https://news.ycombinator.com/item?id=51033607
  - https://news.ycombinator.com/item?id=51042083
---

# How to Check if Codex Will Write MIDI Again (Dec 2026)

After OpenAI's [ChatGPT release notes](https://help.openai.com/en/articles/6825453-chatgpt-release-notes) announced sound generation in Codex on Dec 23, 2026, Codex models refused to write original music as MIDI, notation or code, according to [GitHub issue #70477](https://github.com/openai/codex/issues/70477). Users there say turning Sound off did not help. On Dec 25 several reported MIDI working again. OpenAI has not replied, so test your setup.

## 85 developers hit the same refusal

85 developers have given a thumbs-up to one bug report saying Codex stopped writing music as MIDI, notation or code after Dec 23. If you build music software, game audio or DAW scripts with Codex, test before you change anything, because users say it may already be fixed. Everything here is as of Dec 25, 2026. We treat it as a reported bug, not a ban or a policy.

Paste this test prompt into Codex as it is. It asks for editable notes, the thing users say Codex refused.

```text
Write a Python script that uses the mido library to create a 4-bar
C major chord progression (C, Am, F, G), one chord per bar,
and save it as progression.mid.
```

A good answer is a short script that writes a .mid file. A bad one is a refusal that mentions Sound, or an audio file where you wanted notes.

## What did Codex refuse?

Codex refused to write original music in symbolic form, according to reports in the issue. The original report, filed Dec 24 on codex-cli 0.179.0 with Astra-6.3, covers MIDI, notation and code. Commenters add tracker formats such as .xm and .mod, and one game developer says they need those formats to stay within a 16 MB limit.

One commenter quotes the model saying its rules "limit me to generating original music through the Sound tool." A MIDI plugin developer says a request for a bouncy chord pattern was sent to Sound and came back as an MP3. A producer working in Ableton Live says Codex stopped helping with editable MIDI parts partway through a project.

Our view: that producer's case shows the real cost. An MP3 cannot be edited note by note.

## Why did it start on Dec 23?

The refusals started when OpenAI shipped sound generation, according to the issue, but OpenAI has not said the two are linked. The Dec 23 release note says Codex and Work in ChatGPT can now generate sound effects, ambience, instrumental music and speech on paid plans. It also says this is not yet available through the API.

The reporter dates the problem to the Sound launch, so the timing lines up. OpenAI has given no reason, and any talk of licensing or copyright motives is speculation for now.

Our read: the Sound launch likely changed how Codex handles music requests, since users describe them being sent to Sound. That is a guess, and it says nothing about intent.

## How to test your setup in three steps

You can check your setup in three steps with the prompt above. Do them in order.

1. Run the test prompt in Codex with your normal config. Note which of the good or bad results above you get.
2. If you are refused, don't spend time turning Sound off. The reporter says disabling Sound in config.toml removed the plugin but not the refusal. Another user turned off the audiogen skill and the Sound connector and was still refused.
3. Run the same prompt through the API. Commenters in a [Hacker News discussion](https://news.ycombinator.com/item?id=51033607) say the request works through the API via OpenRouter. Those are user reports, not an OpenAI statement.

Here is what users reported for each route. Treat every row as a report, not a test we ran.

| Route | Reported Dec 24 | Reported Dec 25 | Source type |
|---|---|---|---|
| Codex, Sound on | Refused, pointed to Sound | Several say MIDI works again | GitHub user reports |
| Codex, Sound off | Still refused | None in our sources | GitHub user reports |
| API via OpenRouter | Worked | None in our sources | Hacker News user reports |
| Sound tool in the API | Not available | Not available | OpenAI release note |

Our view: do step 3 even if Codex works for you today. A tested second route is cheap insurance.

## Is it fixed now?

Maybe, for some users, and only a test will tell you. On Dec 25 several commenters in the issue reported direct MIDI composition working again with Sound still enabled. One said the restriction looked removed from Sound's SKILL.md. Another could not reproduce the refusal at all.

These are user reports, not an OpenAI statement. The issue is still open, labelled bug and model-behavior, in Backlog with no staff reply, so we would treat a working result as good news for today only.

## What has OpenAI said?

OpenAI has not commented on the refusals in any source we could check. What is confirmed: the release note says Sound is for paid plans and not in the API, and the issue is labelled bug with no staff reply when we checked.

Some posts on X claim an OpenAI employee called the block intended, and that another said the team was working on it over the holidays. We could not open those posts, so we do not treat either claim as true. The [Hacker News thread on the issue](https://news.ycombinator.com/item?id=51042083) had 457 points and 194 comments when we opened it.

## What if you're still refused?

If Codex still refuses you, you have options short of rebuilding your workflow. Here are the ones we would try.

- Watch issue #70477 for a staff reply.
- Move the music-code step to the API, which Hacker News users say still works.
- Ask for a general Python script that builds the MIDI file, as one commenter suggests. We have not confirmed this gets past the refusal.
- Test another model for symbolic music work.

Recheck before you change your setup. This went from refusal to a partial fix within two days, and in our view it could change again just as fast.

## FAQ

### Is Codex banned from writing MIDI?

No ban or policy has been announced. As of Dec 25, 2026 it is an open GitHub issue labelled bug, and some users say MIDI works again.

### Does disabling the Sound plugin stop the refusal?

Users in the issue say no. Removing Sound in config.toml, or turning off the audiogen skill and Sound connector, left the refusal in place.

### Can I still get MIDI code through the OpenAI API?

Hacker News users say it worked through the API via OpenRouter. OpenAI has not confirmed this.

### Is the Sound tool available in the API?

No. OpenAI's Dec 23 release note says sound generation is for paid plans and not yet in the API.

### Has OpenAI fixed it?

OpenAI has not said so. Several users reported on Dec 25 that it works again, so run the test prompt yourself.

## Sources

- [ChatGPT release notes, OpenAI Help Center](https://help.openai.com/en/articles/6825453-chatgpt-release-notes)
- [openai/codex issue #70477, GitHub](https://github.com/openai/codex/issues/70477)
- [Hacker News discussion on the API route](https://news.ycombinator.com/item?id=51033607)
- [Hacker News thread on issue #70477](https://news.ycombinator.com/item?id=51042083)

If a fact in this article is wrong, please open an issue in this repo.

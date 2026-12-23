---
title: "Is Anthropic's Rattle New? The 5.8% Claim, Fact-Checked"
date: 2026-12-24
canonical: https://dev.to/readtheinference/is-anthropics-rattle-new-the-58-claim-fact-checked-290p
sources:
  - https://github.com/anthropics/rattle
  - https://news.ycombinator.com/item?id=51010508
  - https://dev.to/rumendimov/rattle-vs-rust-i-spent-4h-43m-compiling-anthropics-new-ai-programming-language-7fd
  - https://dev.to/zdgsd/rattle-is-two-days-old-the-readme-says-not-maintained-i-took-that-as-an-invitation-5839
  - https://xenospectrum.com/en/anthropic-rattle-verified-zlib/
---

# Is Anthropic's Rattle New? The 5.8% Claim, Fact-Checked

Anthropic's Rattle is a new language built mostly from borrowed code. A blog audit [discussed on Hacker News](https://news.ycombinator.com/item?id=51010508) counts 13.28 million lines, 5.8% of them net-new. One commenter says much of the rest is a translated copy of Lean's Mathlib that the repo credits. The new part, per [the README](https://github.com/anthropics/rattle), is a proof chain down to the executable's bytes.

## Is Rattle new or copied?

Rattle is a new language, but by one audit's count only 5.8% of its 13.28 million lines are new. We could not open the audit page itself because the site timed out twice, so every figure from it here is the author's claim as reported in the [Hacker News thread on the audit](https://news.ycombinator.com/item?id=51010508). Our view is that a line count is the wrong way to judge this project.

## What did Anthropic release on 17 December?

Anthropic released Rattle, a programming language that its [README](https://github.com/anthropics/rattle) says verifies programs end to end, down to the executable's bytes. A developer who [built a package manager for Rattle](https://dev.to/zdgsd/rattle-is-two-days-old-the-readme-says-not-maintained-i-took-that-as-an-invitation-5839) says it shipped on 17 December and passed 17,000 stars in two days. The repo page now shows about 32.1k stars. It is labelled a research preview, unmaintained and closed to contributions, under the Apache 2.0 license.

## Where do the 13.28 million lines come from?

Most of the 13.28 million lines come from existing open source and proof libraries, by the audit's own count. As relayed on [Hacker News](https://news.ycombinator.com/item?id=51010508), the audit puts 70.3% down to open source and Coq/Lean material. One commenter in that thread says about 5.9 million lines are a translation of Lean's Mathlib, which the README presents as a demo. Others point to the repo's NOTICE and RELATED_WORK.md files, which credit the outside work.

The [README](https://github.com/anthropics/rattle) itself lists nearly all of Lean's Mathlib as an AnTT library, with over 230,000 theorems translated and checked. In our view, a translated theorem library that the repo credits is closer to a bundled dataset than to hidden copying. Counting its lines against the project mostly measures the size of Mathlib and says little about the verification work. We make no legal judgement here.

## What do Rattle's proofs actually cover?

Rattle's proofs cover the path from its intermediate language, MIR, to machine code, under conditions the [README](https://github.com/anthropics/rattle) spells out. Here is what it says:

1. MIR has formal semantics, and each verified backend must prove that it preserves them.
2. The frontend that compiles Rattle source to MIR is trusted, because the surface language has no defined semantics yet.
3. Proofs end at a model of x86 and Linux whose match with real hardware is "tested, not proved".
4. Rattle has not had a security audit, and the README admits it has known holes.
5. Programs built without proofs get no guarantees, and a C call's declared contract is taken as an axiom.
6. Timing and side-channel properties cannot be proved, and verification currently covers a single userspace Linux process.

Our read is that this is a serious verification chain with clearly stated edges. Anyone repeating that AI-written code is now proven correct is skipping items 2, 3 and 5.

## Is Rattle's zlib faster than libdeflate?

Rattle's zlib is faster in Anthropic's whole-file benchmark and slower in one independent large-file test. The [README](https://github.com/anthropics/rattle) puts its verified zlib at about 1.5x the speed of libdeflate in a preliminary benchmark. [Xenospectrum's report on the verified zlib](https://xenospectrum.com/en/anthropic-rattle-verified-zlib/) adds Anthropic's small-input numbers, and [one developer's test on DEV](https://dev.to/rumendimov/rattle-vs-rust-i-spent-4h-43m-compiling-anthropics-new-ai-programming-language-7fd) adds an outside view.

| Test | Who ran it | Hardware | Result |
|---|---|---|---|
| Whole files, 42-file test set | Anthropic, preliminary | AMD EPYC 9R45 | 1.56x libdeflate 1.26 |
| 32 KiB input, fresh process | Anthropic | AMD EPYC 9R45 | 0.78x libdeflate |
| 4 KiB input, fresh process | Anthropic | AMD EPYC 9R45 | 0.36x libdeflate |
| 50 MB decompression | One developer | 12-vCPU Xeon | Rust libdeflate 35.8 ms, Rattle 83.7 ms |
| 100 runs on 4 KB files | Same developer | 12-vCPU Xeon | Rattle 3.19x faster |

The independent numbers come from one person on one machine, set against Anthropic's preliminary figures. That author attributes the 4 KB result mostly to process startup rather than decoding speed. We are not calling a winner. Our read is that the large-file result is the real disagreement, because Anthropic reports a win on whole files and the 50 MB run went the other way.

## Checked, disputed or Anthropic-only?

Most of the headline numbers fall into the disputed or Anthropic-only groups once you sort them. We marked a claim as checked only when we opened the source ourselves. We left out the audit page and a pull request we could not open.

| Claim | Group | Basis |
|---|---|---|
| Research preview, unmaintained, closed to contributions | Checked | Stated in the README |
| Apache 2.0 license | Checked | Stated in the repo |
| About 32.1k stars | Checked | Shown on the repo page |
| Trusted frontend, tested hardware model, no security audit | Checked | Stated in the README |
| 5.8% net-new | Disputed | Audit figure via HN; commenters cite the credited Mathlib translation |
| Faster than libdeflate | Disputed | Held in Anthropic's whole-file test, not in one developer's 50 MB test |
| Verification down to the executable's bytes | Anthropic-only | Only the README states it |
| The 1.5x figure | Anthropic-only | Only Anthropic's preliminary benchmark produces it |
| Mathlib translation, over 230,000 theorems | Anthropic-only | Only the README states it |

## Should developers try Rattle now?

Try Rattle if you want to study a verification chain, and wait if you need something to ship. The cost of a look is real, since the [independent bootstrap](https://dev.to/rumendimov/rattle-vs-rust-i-spent-4h-43m-compiling-anthropics-new-ai-programming-language-7fd) took 4h 43m on a 12-vCPU Xeon. The [README](https://github.com/anthropics/rattle) says not to use Rattle in production, and the project takes no contributions.

Our view is that the proof chain deserves study whatever the line count says. So which is it for you: a new language, or repackaged proof libraries?

## FAQ

### How much of Rattle is new code?

One blog audit, as reported on Hacker News, puts it at 5.8%, about 773,000 of 13.28 million lines. Commenters say much of the rest is a translation of Lean's Mathlib that the repo credits.

### Does Rattle prove AI-written code is correct?

Only for programs built with proofs, and only down to a model of x86 and Linux. The README says the frontend is trusted and that the model's match with real hardware is tested, not proved.

### Is Rattle faster than libdeflate?

Anthropic's preliminary benchmark shows about 1.5x on whole files. One developer's 50 MB test found Rattle slower, at 83.7 ms against 35.8 ms.

### Can I use Rattle in production?

No, the README calls it an unmaintained research preview with known holes and no security audit. It asks people not to use it in production.

### What license is Rattle under?

The repository lists Apache 2.0. The README also says the project is not maintained and takes no contributions.

## Sources

- [anthropics/rattle on GitHub (README)](https://github.com/anthropics/rattle)
- [Hacker News: discussion of the Rattle lineage audit](https://news.ycombinator.com/item?id=51010508)
- [Rattle vs Rust: 4h 43m compiling Anthropic's new language (DEV)](https://dev.to/rumendimov/rattle-vs-rust-i-spent-4h-43m-compiling-anthropics-new-ai-programming-language-7fd)
- [Rattle is two days old (DEV)](https://dev.to/zdgsd/rattle-is-two-days-old-the-readme-says-not-maintained-i-took-that-as-an-invitation-5839)
- [Xenospectrum: Anthropic's Rattle and its verified zlib](https://xenospectrum.com/en/anthropic-rattle-verified-zlib/)

If a fact in this take is wrong, please open an issue.

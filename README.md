# Swap Test

**Is your insight about this company, or about every company in its category?**

Swap a competitor's name into a strategic insight. If it still sounds true, it is not really an insight. This tool runs that test for you, scores the evidence behind the claim, and checks whether an AI would have said the same thing with no research at all.

**[Try the live tool](https://claude.ai/artifact/CVatq8dKsPbUrn5kG365Dv)** · **[Watch the walkthrough](https://www.loom.com/share/26b62163aafc40aa8e4e1aaee8d4962a)**

![Swap Test result for an HP insight: Partly specific, with three reasons and a next step](docs/screenshot-result.png)

*A real run on the built-in HP example, with web search on. The evidence is specific, but the wording would still read true for Dell.*

---

## Why I built it

The idea comes from a post by Kam Michlewski on the swap test. If a finding still holds when you swap in a rival's name, it is category commentary, not strategy.

AI makes this problem worse. Models trained on the same internet tend to give the same safe answers, so AI-assisted research can produce insights that sound sharp but could belong to anyone. I wanted a quick way to catch that before it reaches a client slide.

## What it does

You enter a company, up to three competitors, the insight, and the evidence behind it. The tool then runs three steps.

![The Swap Test input form filled in for HP against Dell and Lenovo](docs/screenshot-input.png)

1. **Asks an AI blind.** A separate AI is given only the company, the rivals and a neutral topic label, never your insight. It writes the five findings a general assistant would give. The tool then measures how much of your insight was already in that answer.
2. **Runs the swap.** It rewrites your insight for a competitor, highlights the phrases only your company could claim, and flags the phrases any rival could claim.
3. **Checks the proof (optional).** With web search on, it looks for public sources that support or push back on the insight, and checks each rival's equivalent products with source links.

## What you get back

- **A verdict:** Specific, Partly specific, Generic, or Unproven if no evidence is given
- **Three reasons:** one each for the wording, the evidence and the logic chain
- **One next step:** the evidence to gather or the missing link to fix
- **The swap side by side:** your company next to the rival, with the key phrases highlighted
- **A data to decision chain:** Data signal, Customer moment, Benefit, Portfolio gap, Competitive play, each marked present, partial or missing

## How it scores

| Part | Weight | Question it answers |
|---|---|---|
| Wording | 30% | Could a rival say the same sentence? |
| Evidence | 70% | Could a rival produce the same kind of evidence? |

Evidence carries more weight on purpose. A product name or a precise number does not make an insight specific. Evidence that compares the company against named rivals, or comes from its own customers, does. With no evidence given, the verdict is Unproven.

## How I tested it

I went through four versions and tested each one on insights across six sectors, including technology hardware and luxury retail. The built-in examples show the range, from a generic customer experience claim that fails the test to an evidence-backed finding that passes.

## Limits

- **It judges specificity, not truth.** A specific insight can still be wrong. The tool cannot verify your evidence, only whether a rival could cite the same kind.
- **The verdict is a judgement.** Scores can move a little between runs.
- **It runs on Claude.** The AI calls use Claude's artifact runtime, so the live version works on claude.ai. The code here can be read anywhere, but the analysis only runs inside Claude.

## Built with

- Claude, as my coding partner and as the model behind every step
- Plain HTML, CSS and JavaScript in a single file, with no framework
- A prompt design that keeps each step separate, so the blind AI never sees the insight it is being compared against

I designed the test logic, the scoring rules and the prompts, and tested every version myself.

## Files

```
index.html          The full tool in one file
docs/method.md      The method in more detail
docs/*.png          Screenshots from a real run
```

---

Built by Ankit Kumar · MSc Management, Warwick Business School

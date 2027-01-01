# Method

## The core question

If a finding would still be roughly true with a competitor's name swapped in, it is category commentary, not strategic insight.

The tool never asks whether an insight is true. It asks whether it belongs to one company.

## Step 1: the AI default

1. A quick model turns the insight into a neutral topic label of three to six words, with no conclusion, numbers or company names.
2. A second model is asked: "What are the key strategic insights about [company] versus [rivals] on [topic]?" It answers from general knowledge only, with five findings.
3. The main step later scores how much of the user's insight each of those findings already covers.

This matters because the blind model never sees the insight. If the insight overlaps heavily with what it wrote anyway, the research added little.

## Step 2: the swap

The main model:

- splits the insight into two to four claims, each scored 0 to 100 on how credibly a rival could say it
- scores the evidence 0 to 100 on how easily a rival could cite the same kind of evidence
- marks five links from data to decision as present, partial or missing
- rewrites the insight for the first competitor
- copies out the exact phrases that tie the insight to the company, and the phrases any rival could claim

Rules it follows:

- judge specificity, never truth
- a product name or a precise number is not specificity on its own
- never invent facts or numbers

## Step 3: the proof check

With web search on, a separate search looks for public sources that support or contradict the insight. It returns one of four states:

| State | Meaning |
|---|---|
| Not public yet | Nothing public backs or contradicts it. If your evidence is real, the insight is yours alone |
| Partly public | Some of it is public, the rest must come from your own research |
| Already public | Credible, but rivals can find it too |
| Contested | Credible sources push back on it |

Only sources found in that search are shown. Any claim without a link is marked as unsourced.

## The score

```
score = wording x 30% + evidence x 70%
```

| Score | Verdict |
|---|---|
| No evidence | Unproven |
| 70 or more | Generic |
| 40 to 69 | Partly specific |
| Under 40 | Specific |

## The chain

A strong insight runs all the way from data to a decision:

1. **Data signal:** what was seen
2. **Customer moment:** where it happens
3. **Benefit:** what the buyer gains or loses
4. **Portfolio gap:** what it exposes
5. **Competitive play:** what to do about rivals

A missing link is usually the fastest thing to fix.

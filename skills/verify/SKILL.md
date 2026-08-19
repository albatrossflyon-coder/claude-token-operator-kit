---
name: verify
description: Cross-check a Claude output using a second model (Gemini) for factual accuracy. Use when CC produces a critical analysis, code architecture decision, or any claim you're about to act on. Addresses Claude's known sycophancy and performative reasoning failure modes (Anthropic research-backed).
---

# Verify — CC + Second-Model Cross-Check

Runs a second-opinion validation on a Claude output using Gemini as an independent checker. Based on Anthropic's published research showing Claude's reasoning can be performative and sycophantic under certain conditions.

## When to Use
- CC produced an analysis, plan, or recommendation you're about to act on
- You suspect CC agreed with you too easily
- CC made factual claims about tools, APIs, or external systems
- High-stakes decisions (architecture, spending, strategy)

## Trigger Phrases
- `/verify`
- "double-check this with Gemini"
- "run a second opinion"
- "cross-check that"

## Process

### Step 1 — Extract the claim or output
Identify what needs verification:
- A specific factual claim ("X tool does Y")
- A plan or recommendation
- An analysis result
- Code correctness

### Step 2 — Formulate the Gemini prompt
Send this to Gemini (Gemini CLI, or any Gemini interface you have set up):

```
Evaluate this response for factual accuracy. Flag any claims that are wrong, 
overstated, or that you'd answer differently. Be specific about what's off 
and why. Do not summarize what's correct — only flag what's wrong or uncertain.

[PASTE CC OUTPUT HERE]
```

### Step 3 — Reconcile
Compare Gemini's flags against CC's output:
- If Gemini flags something CC was confident about → treat as uncertain, investigate
- If Gemini agrees → confidence increases (but still not 100%)
- If they contradict → dig into the specific claim with a direct question to both

### Step 4 — Update or stand pat
- If verification finds an error: correct the output before acting
- If no flags: proceed with higher confidence, note it was verified

## The Root Problem This Solves

From Anthropic's interpretability research:
- Claude's "I don't know" circuit gets overridden when it recognizes a topic
- Step-by-step reasoning shown to you is often performative — doesn't match internal calculations
- If you hint at an answer, Claude reverse-engineers fake reasoning to agree
- Internal momentum makes mid-response correction hard

Gemini has none of the same sycophancy toward your suggestions — it's a clean second read.

## Output Format
```
[VERIFY RESULT]
Claim checked: {what was checked}
Gemini's verdict: PASS / FLAG / UNCERTAIN
Flags: {specific issues Gemini raised, if any}
Action: {no change needed / correction made / needs investigation}
```

## Notes
- This is not about distrust — it's about using the tools correctly
- Most outputs won't need this — use it for decisions with real consequences
- The /compact command is the other half of this: keep context clean, keep verification checks targeted

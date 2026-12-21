---
title: "Personal Wiki — A Local AI That Cites My Own Notes"
description: "A command-line assistant that answers questions from my own project notes, runs entirely on a laptop with the Wi-Fi off, and says so when the notes don't have the answer."
summary: "I wanted to ask \"what did I actually do on that project?\" and get an answer I could check. This tool turns 26 documents, nearly all my own write-ups, into a linked wiki and answers from it with a small open model on my laptop. Answers cite the passages they came from."
role: "Individual project · MBA 290T — Fundamentals of Agentic AI"
period: "Sep 2026"
depth: "project"
org: "UC Berkeley"
badges: ["Local LLM", "RAG"]
live: false
tags: ["ai", "eng"]
metrics:
  - n: "Offline"
    l: "answers with the Wi-Fi off"
  - n: "26"
    l: "source documents, kept unchanged"
  - n: "19 s"
    l: "median time per cited answer"
  - n: "5.8 GB"
    l: "peak memory, on a 16 GB laptop"
links:
  code: "https://github.com/easonhanyc/mba290t-personal-wiki"
featured: false
order: 7.3
---

> **The 30-second version.** The model is the least interesting part. A small one can answer well if it is handed the right passage, and it will miss the point if it isn't. Most of the work was in the code around the model: finding the right evidence, checking the citations, and refusing to answer when the evidence isn't there.


## 1. Three ways to ask

The sources are my portfolio write-ups, my reports on three course projects, and the course syllabus. Gemma 4 E4B, an open model small enough for a MacBook Air, wrote 25 linked notes from them, which open in Obsidian. The tool then works in three modes:

- **Search** returns the original passages. No model is involved.
- **Ask** gives a short answer with a citation after every claim, or says "Insufficient evidence".
- **Chat** is a conversational assistant that remembers the discussion and looks things up only when it needs to.

Keeping them apart was a product decision. A chat assistant can be warm and make suggestions. A research answer should be neutral, and nothing said earlier in a chat should be able to leak into it.

## 2. What happens to a question

<figure class="dg">
<div class="dgscroll">
<svg viewBox="0 0 700 190" role="img" aria-labelledby="pw-t" xmlns="http://www.w3.org/2000/svg">
<title id="pw-t">A question goes through two searches, by keyword and by meaning, which are merged into a few passages; the model answers from those passages only, and code then checks every citation before the answer is shown</title>
<g font-family="var(--mono)" font-size="10" text-anchor="middle">
<rect x="10" y="50" width="104" height="60" rx="4" fill="var(--surface)" stroke="var(--border-strong)"/>
<text x="62" y="84" fill="var(--ink)" font-weight="600">QUESTION</text>
<rect x="146" y="14" width="124" height="54" rx="4" fill="var(--surface)" stroke="var(--border-strong)"/>
<text x="208" y="37" fill="var(--ink)" font-weight="600">KEYWORDS</text><text x="208" y="54" fill="var(--ink-2)">BM25</text>
<rect x="146" y="92" width="124" height="54" rx="4" fill="var(--surface)" stroke="var(--border-strong)"/>
<text x="208" y="115" fill="var(--ink)" font-weight="600">MEANING</text><text x="208" y="132" fill="var(--ink-2)">embeddings</text>
<rect x="302" y="50" width="112" height="60" rx="4" fill="var(--surface)" stroke="var(--border-strong)"/>
<text x="358" y="77" fill="var(--ink)" font-weight="600">6 TO 8</text><text x="358" y="94" fill="var(--ink-2)">passages</text>
<rect x="446" y="50" width="104" height="60" rx="4" fill="var(--surface)" stroke="var(--gold)" stroke-width="1.6"/>
<text x="498" y="77" fill="var(--ink)" font-weight="600">ANSWER</text><text x="498" y="94" fill="var(--ink-2)">model</text>
<rect x="582" y="50" width="108" height="60" rx="4" fill="var(--accent)"/>
<text x="636" y="77" fill="var(--accent-ink)" font-weight="600">CHECK</text><text x="636" y="94" fill="var(--accent-ink)">citations</text>
<path d="M114 80 H130 V41 H146 M130 80 V119 H146 M270 41 H286 V80 H302 M270 119 H286 V80 M414 80 H446 M550 80 H582" stroke="var(--border-strong)" stroke-width="1.4" fill="none"/>
<text x="350" y="176" fill="var(--gold)" font-size="10.5">Outlined in violet: the only step where a model writes anything</text>
</g>
</svg>
</div>
<figcaption>Everything here runs on the laptop. The model sees a handful of passages, never the whole wiki.</figcaption>
</figure>

Neither search was enough alone. On my test questions, search by meaning missed a job title that keywords found, and keywords ranked a differently worded passage lower than meaning did. Merging the two rankings kept both.

After the model answers, code confirms that every cited passage exists, flags sentences with no citation, and flags numbers that don't appear in the passage they cite.

## 3. The miss that taught me the most

I wrote four test questions and their expected evidence before building retrieval. One was deliberately worded unlike the source: *"In the app I built to track people I meet, what stops one user from seeing someone else's list?"* The passage with the full answer never came back. It ranked 80th by keyword and 19th by meaning.

My first idea, searching only the sources behind the best-matching notes, left it around 30th. A bigger model wasn't the fix either: a hosted version of Gemma, given the same passages, left out the same facts.

The cause was structural. The search had found the *end* of the right section, and the answer was in that section's *opening*. So the tool now adds a section's opening passage whenever it retrieves a later part of it. The missing passage now arrives third, and the evidence for the other questions didn't change.

> When an answer is incomplete, look at what the model was given before blaming the model.

## 4. Proving it works offline

"Runs locally" is easy to claim, so I tested it with the Wi-Fi off and confirmed there was no connection before and after. In that state the tool took in a new document in 50 seconds, answered all four test questions and held a live chat. Three of the four came back complete, including one about a grade my notes never mention, which correctly got "Insufficient evidence". The reworded question was right but incomplete.

## 5. Known limits

- **The reworded question is still only partly answered.** All the evidence now reaches the model, but it leaves out two of the three safeguards the passages list.
- **Generated links needed the most correction.** The model kept most facts straight but invented relationships between notes, such as a Formula 1 project using a neural network it never used. Those were removed after checking each note against its sources.
- **Four questions is a small test.** It shows the pipeline works and where it breaks. It isn't a measure of accuracy.

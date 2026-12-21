---
title: "Custom LLM — Trained From Scratch on a Laptop"
description: "A tiny language model whose test score rose from 20 to 34 out of 48 when only its training text changed, and the audits that caught my own material giving answers away."
summary: "How much of a language model's skill comes from what it reads? I trained small models from scratch on a laptop, changed only the training text, and measured the difference on a fixed 48-question test. Then I checked whether I had taught the skill or leaked the answers."
role: "Individual project · MBA 290T — Fundamentals of Agentic AI"
period: "Sep 2026"
depth: "project"
org: "UC Berkeley"
badges: ["Model training", "Evaluation"]
live: false
tags: ["ai", "research"]
metrics:
  - n: "20 → 34"
    l: "correct out of 48, from new training text alone"
  - n: "40 / 48"
    l: "final model, after tuning"
  - n: "12 / 16"
    l: "on questions written later and never tuned on"
  - n: "5"
    l: "separate audits for leaked answers"
links:
  code: "https://github.com/easonhanyc/mba290t-custom-llm"
featured: false
order: 7.6
---

> **The 30-second version.** The model is deliberately tiny: about 136,000 parameters, trained in seconds on a laptop with no GPU. That makes it a good place to study something that also matters at full size. A test score can go up because the model learned a skill, or because the training text contained the answers, and the score alone can't tell you which.


## 1. Change one thing

The course supplied the model code (Karpathy's nanoGPT), a starter set of sentences and a fixed 48-question test. My part was the new training text, the experiments and the checks.

I wrote 5,005 short passages covering four skills: grammar, opposites, negation and spatial relations. Everything else stayed the same, so any difference had to come from the text.

<figure class="dg">
<div class="dgscroll">
<svg viewBox="0 0 700 236" role="img" aria-labelledby="cl-t" xmlns="http://www.w3.org/2000/svg">
<title id="cl-t">Correct answers out of 48: the starter text scored 20, adding text for four skills scored 34, adding three more skills scored 36, and tuning the learning rate scored 40</title>
<g font-family="var(--mono)" font-size="10.5">
<text x="0" y="12" fill="var(--ink-3)" letter-spacing="1.2">CORRECT OUT OF 48, AFTER TRAINING</text>
<rect x="190" y="28" width="200" height="30" rx="3" fill="var(--ink)" opacity="0.16"/>
<text x="0" y="47" fill="var(--ink)">STARTER TEXT</text><text x="400" y="47" fill="var(--ink-2)">20</text>
<rect x="190" y="70" width="340" height="30" rx="3" fill="var(--accent)"/>
<text x="0" y="89" fill="var(--ink)">+ TEXT FOR 4 SKILLS</text><text x="540" y="89" fill="var(--ink-2)">34</text>
<rect x="190" y="112" width="360" height="30" rx="3" fill="var(--ink)" opacity="0.16"/>
<text x="0" y="131" fill="var(--ink)">+ 3 MORE SKILLS</text><text x="560" y="131" fill="var(--ink-2)">36</text>
<rect x="190" y="154" width="400" height="30" rx="3" fill="var(--ink)" opacity="0.16"/>
<text x="0" y="173" fill="var(--ink)">+ TUNED LEARNING RATE</text><text x="600" y="173" fill="var(--ink-2)">40</text>
<text x="0" y="220" fill="var(--ink-2)">Between the first two bars, only the training text changed.</text>
</g>
</svg>
</div>
<figcaption>One training run each. Over five repeat runs, the final setup averaged 37.4.</figcaption>
</figure>

Much of that first jump is vocabulary. The starter model didn't know the words in half the questions, so it could not attempt them. New text made more questions *readable*, and training made them *answerable*: with the larger vocabulary but no training, the model got 7 right.

## 2. My own material was giving answers away

An early version scored 3 out of 3 on spatial relations. I didn't trust it, so I searched the training text for anything resembling the test.

The supplied check only looks for a whole test question copied word for word, and it passed. A stricter one found that some of my passages repeated the last eight words of a test question, followed every time by the right answer. The model only had to ignore one noun. That perfect score was recall.

I ended up with five audits, and four of them caught real problems in my own text: a test question reworded, a sentence listing three of the four answer choices, and a question rebuilt in order with a word slipped into the middle. Each was fixed and the models were retrained.

> The later leaks had barely moved the overall score. They still had to go: a result I couldn't defend wasn't worth keeping.

## 3. A second test, written afterwards

The 48 questions are public, and I had used them to decide what to teach. That makes 40 out of 48 a development score, not proof that the model generalises.

So I wrote 16 new questions once the training text was first settled, and never used them to choose anything. The final model got **12 of 16**, up from 5 before training and the best of the five models I trained.

They also exposed something the public test had hidden. The model scored 3 out of 3 on public questions about categories and 0 out of 2 on my new ones. Given "a pear is a fruit, an onion is a…", it answered "fruit". It was repeating the category it had just seen.

## 4. A prediction I got wrong

The model confused *left* and *right*, and I had a theory: the two words always appeared together in my text, so it couldn't tell them apart. I wrote down a prediction, added sentences using one without the other, and retrained.

Spatial scores got worse, from an average of 2.0 to 1.4 out of 3. Later versions of the original setup stopped making the mistake even though the model still represented the two words as near-twins. The theory was tidy and wrong, and writing the prediction down first is what made that obvious.

## 5. Known limits

- **It completes sentences. It doesn't answer questions.** It knows about 500 words, and anything outside them is a blank.
- **I wrote both the training text and the second test,** so I can't rule out favouring skills I had already covered. Sixteen questions is also a small sample.
- **It never learned to put events in order.** Those questions need the model to copy a word it hasn't seen in that position, and it scored 0 out of 3 in every repeat run.

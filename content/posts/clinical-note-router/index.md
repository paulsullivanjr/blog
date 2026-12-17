---
title: "Routing Clinical Notes to the Right Specialty"
date: 2026-12-16
draft: false
tags: ["machine-learning", "nlp", "elixir", "phoenix", "healthcare"]
summary: "Fine-tuning Bio_ClinicalBERT to route medical transcription notes to 9 specialties, serving it from Phoenix, and what the errors taught me."
---

A clinical note comes in. Which specialty should see it?

Routing notes to the right team is a common problem in healthcare. For a side project I wanted to see how far I could get answering it automatically: read a medical transcription note, predict which of 9 specialties it belongs to, then put the model behind a small web app.

Everything here uses the public [MTSamples dataset](https://www.kaggle.com/datasets/tboyle10/medicaltranscriptions) (CC0). No real patient data was involved.

The model ended up at a macro F1 of 0.90. Macro F1 is a score from 0 to 1 that measures how well the model does on each specialty, then averages them equally. A small specialty counts just as much as a large one, so the model can't score well by only getting the common specialties right.

But the parts I learned the most from weren't the model itself. They were the data, the errors, and what happens when the model sees input that doesn't look like its training data.

## Step 1: Cleaning the data

The raw dataset has 4,999 notes across 40 "specialties". Looking closer, a lot of that wasn't what it seemed.

**Some categories aren't specialties.** Discharge Summary, SOAP / Chart / Progress Notes, Letters, Office Notes and Emergency Room Reports describe *what kind of document* a note is, not *which team* it belongs to. Surgery is similar: it's a type of procedure that overlaps nearly every specialty. I dropped all of these.

**Many notes were filed more than once.** 2,148 transcriptions appeared under more than one specialty. A knee surgery note might be filed under both Surgery and Orthopedic. That's a problem for two reasons:
- The same note can end up in both the training set and the test set, so the model gets tested on notes it has already seen. That makes the score look better than it is (leakage).
- The same text has two different correct answers.

The order of the steps mattered. I dropped the document-type categories **first**, so a note filed under both "Discharge Summary" and "Neurology" kept its real specialty. Then I dropped notes that still had conflicting labels, then exact duplicates. Finally I kept specialties with at least 50 notes.

That left **1,304 notes across 9 specialties**.

One more trap: the dataset has `keywords` and `description` columns, and the keywords often start with the specialty name. Using them would be giving the model the answer. I only used the note text.

![Cleaning funnel](cleaning-funnel.png)

## Step 2: Baselines

Before training anything fancy, I wanted to know what "good" looks like.

I split the notes 80/20, stratified so every specialty kept its share in both parts: 1,043 for training and 261 for testing.

**A dumb baseline.** A model that always predicts the most common specialty gets 19.9% accuracy and a **macro F1 of 0.037**. That's the floor.

**Why macro F1 and not accuracy?** The specialties are imbalanced. That baseline's accuracy is about 20%, but its macro F1 is close to zero, because it gets 8 of the 9 specialties completely wrong.

**TF-IDF + logistic regression.** This counts which words appear in a note, weighting rarer words more, and learns which words point to which specialty. It got **86.6% accuracy and a macro F1 of 0.856**. That's a strong baseline for something that trains in seconds.

The errors were the interesting part:
- **General Medicine was a catch-all.** 20 of the model's 35 errors involved General Medicine. When the model wasn't sure, it guessed General Medicine.
- **Neurology recall was only 0.50.** It missed half the neurology notes. Some used rare terms like "meningioma". One was about a memory check and contained almost no medical vocabulary at all.

A word-counting model can't connect different words that mean related things. That's what a pretrained language model should help with.

## Step 3: Fine-tuning Bio_ClinicalBERT

[Bio_ClinicalBERT](https://huggingface.co/emilyalsentzer/Bio_ClinicalBERT) is a BERT model that was pretrained on clinical text, so it already "knows" a lot of medical language. Fine-tuning means taking that model, adding a small classification layer for my 9 specialties, and training the whole thing a little more on my notes.

A few details:
- **About 108 million parameters.** I fine-tuned it on my MacBook's GPU (M2 Max) for 5 epochs. It took about 5 minutes.
- **A 512-token limit.** BERT reads at most 512 tokens (pieces of words). 66% of the notes are longer than that (the median note is 691 tokens), so I truncated them and the model only reads the beginning. It worked anyway, likely because the start of a note (chief complaint, diagnoses) carries most of the signal.
- **A validation split.** I set aside 15% of the training notes to check progress after each epoch and to choose the best version of the model. The test set stayed untouched until the very end.

The result: **macro F1 0.902** (accuracy 89.3%), up from 0.856. Errors dropped from 35 to 28, and **Neurology recall went from 0.50 to 0.86**. The memory-check note that TF-IDF missed? The transformer got it right at 89% confidence.

![TF-IDF vs transformer](tfidf-vs-transformer.png)

## Step 4: Reading the errors

The most common error was notes labeled **General Medicine** that the model routed to **Gastroenterology**: 8 of the 28 test errors.

When I read them, they were about abdominal pain, gallbladder disease and epigastric pain. The content really was GI.

My explanation: General Medicine is a *who* label. It describes the kind of doctor who wrote the note. The other specialties are *what* labels: they describe the part of the body the note is about. The model routes by *what*, because that's what the text contains.

Of the 10 errors where the model was most confident, 5 were General Medicine notes routed to GI, and from a first look, several others also read more like label disagreements than model mistakes. The TF-IDF model pushed uncertain notes *into* General Medicine; the transformer pulls General Medicine notes *out* to the specialty their content matches. In a real routing system, some of those "errors" would arguably be better routing.

The lesson: label quality puts a ceiling on how well you can score, and the error count doesn't tell you what kind of errors you have. You have to read them.

## Step 5: When the model meets real input

After saving the model, I tested it with a short note I made up: two sentences about a patient with memory problems. It came back with almost flat scores: Gastroenterology 22%, General Medicine 17%, Neurology 15%.

The model was fine. On a real Neurology note from the test set, it said Neurology at 89%. The problem was my input. Every training note is a long, structured transcription with sections like CHIEF COMPLAINT and HISTORY OF PRESENT ILLNESS. Two plain sentences don't look like anything the model has seen. The technical term is *out of distribution*.

I ran a small test on the same story:
- 2 plain sentences: Neurology 15%
- the same 2 sentences in transcription format: Neurology 53%
- a full paragraph: Neurology 88–90%

Length mattered most, and the format helped with short notes. (The longer versions also add more neurology detail, so this isn't a perfectly controlled test.)

A 90% score on a test set means 90% on notes *like the test set*. It doesn't tell you what happens when someone types something different.

## Step 6: Serving it from Phoenix

I wanted the demo in Elixir, the stack I know best, without running Python in production.

[Bumblebee](https://github.com/elixir-nx/bumblebee) loads Hugging Face models directly, so I pointed it at the folder the training notebook saved. No conversion step. Before building any UI, I ran a quick check: the Elixir scores matched Python's **to 4 decimal places**. It takes about 150 ms per note on a laptop CPU.

The app is a single Phoenix LiveView page:
- paste a note and see scores for all 9 specialties
- a dropdown of sample notes from the test set, including one the model disagrees with
- a "Use template" button that fills in transcription section headings, because notes in that format get better results
- a "needs human review" flag when the model isn't confident (more on that below)

Since people might paste anything, I kept privacy simple:
- **There's no database.** The note exists only in memory while the page is open.
- **The note text is filtered out of the logs.**
- **The page says not to paste real patient information.**

The simplest way to avoid storing sensitive data is having nowhere to store it.

![Demo: a note filed as General Medicine, routed to GI](demo-sample.png)

## Step 7: Confidence as a feature

Besides its answer, the model gives a score for how sure it is. On the test set, the median top score was 0.966 when the model was right and 0.816 when it was wrong. It's not perfect, but low confidence does point to likely mistakes.

So the app uses it: when the model isn't sure enough, the note gets flagged for a person to check instead of being routed on a guess.

The hard part is choosing what "not sure enough" means:
- **A higher cutoff** catches more mistakes, but more notes go to a person, including many the model got right.
- **A lower cutoff** means less checking, but more mistakes slip through.

I based the rule on review capacity rather than on the numbers: choose the highest cutoff that sends at most 20% of notes to review, roughly what a triage team could handle. I applied it on the validation split, keeping the test set for a final check.

On the validation split, my rule picked a 0.90 cutoff. That means:
- 1 note in 5 goes to a person
- 11 of the 17 mistakes get caught
- the notes that are routed automatically go to the right specialty about 95% of the time

What surprised me: this isn't really a model decision. It's about how many notes a team has time to check. In a healthcare setting a misrouted note delays care, while a review costs someone a few seconds, so I'd lean toward catching more errors.

## What I learned

- **Data cleaning mattered more than any model choice.** Duplicate notes, leakage and categories that weren't specialties would have quietly inflated every score.
- **Start with a dumb baseline and the right metric.** A macro F1 of 0.037 for the dumb baseline made 0.856 and 0.902 meaningful, and macro F1 kept the small specialties from being ignored.
- **Read the errors.** Many of the model's "mistakes" were label problems, not model problems.
- **A test score doesn't cover what users will type.** Two made-up sentences broke a 90% model.
- **Confidence is a product feature.** Where to draw the "needs review" line is an operations decision as much as a technical one.
- **Train in Python, serve in Elixir.** Bumblebee made moving the model over almost trivial, with identical scores.

## What's next

- **Short notes:** a minimum-length guard, a test set of short notes, and a comparison with an LLM that hasn't been trained on this data (zero-shot).
- **Long notes:** score several 512-token chunks instead of only reading the beginning.
- **Maybe deploying the demo** so others can try it.

The code is on GitHub: [mtsamples-routing](https://github.com/paulsullivanjr/mtsamples-routing) for the cleaning, baselines and fine-tuning, and [routing_demo](https://github.com/paulsullivanjr/routing_demo) for the Phoenix app. The fine-tuned model is on the Hugging Face Hub: [paulSC70/bioclinicalbert-mtsamples-routing](https://huggingface.co/paulSC70/bioclinicalbert-mtsamples-routing).

# DADA2 — Agentic RAG over SEC filings

**Fill in both sections at the bottom before you submit.** Keep the deployed
app line exactly in this form; it is how your app gets found and graded.

## Getting started

There is no separate spec. The instructions are in the notebooks, and
`DADA2_00_Start_Here.ipynb` is the one to open first: it explains the
assignment, the setup, the grading, and what each of the four notebooks after
it asks for. Work through them in order.

Get the files the same way as every class day: pull, then work in a copy:

```bash
cd lecture-files
git pull
cd ..
cp -r lecture-files/DADA2 DADA2     # work in the copy, not in lecture-files/
cd DADA2
cp example.env .env                  # then fill in your keys
```

Then open `DADA2_00_Start_Here.ipynb` from your `DADA2` copy and run its
setup check.

Deploying is `DEPLOY.md`.

---

## Submission

```
Deployed app: https://sec-filings-agent-8qkr.onrender.com
```

ADD YOUR NAME TO YOUR RENDER PROJECT SO THE LINK CAN BE PERSONALIZED.

PLEASE ENSURE YOUR URL WORKS BY TESTING IT IN INCOGNITO MODE.

### Write-up

Paste the write-up from notebook 04 (TODO 4.3) here, under the same five
headings.

**Conditions :** I used Gemini 3.5 Flash-Lite, Clef-Flash as the decision model, Qwen3 embeddings, and Cohere Rerank. I split the documents into 1,200-character chunks with 150 overlap and stored them in Pinecone, k = 5, and a rerank pool of 10.  I tested the routers on 24 questions and the agents on 14.

**The routers :** The decision model was slightly more accurate (20/24 vs. 19/24) and much faster (0.34s vs. 3.55s). It also doesn't use the Gemini daily quota and gives a probability for each option, which lets the agent switch to a safer search when it isn't sure

**The agents :** The ladder scored 0.86 but used 5.1 chat calls and took 26.5s per question. Mine scored 0.79, but only used 2.4 calls and took 19.6s since the decision model handles routing and grading.The biggest difference was “What target markets does NVIDIA include in its business for fiscal year 2024?”, where my agent said the corpus doesn’t cover it even though it does, so the search missed and the result was that it was absent.

**What did not help :** Adding the reranker actually decreased the performance, dropping MRR from 1.000 to 0.889. Filtering and RRF already found the right filing, so the reranker could actually move a less relevant passage above it.

**What I would ship :** I'd ship the diagnosis agent. It is slightly less accurate, but uses almost around half the chat calls and is faster but first, I would want to know how often users generally ask questions about changes over time, since that is its main weakness

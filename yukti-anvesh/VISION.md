# Every corpus deserves its own search

**Our vision: a dedicated research team for every customer's data, working around the clock, so each corpus gets a search system built for it and that keeps improving.**

[Back to Yukti Anvesh](README.md) · [The harness](HARNESS.md) · [Published runs](../README.md)

Each section below states the **Vision** and then the **Proof so far**. Where there is no proof yet, we say so.

---

## 1. Search should be built for each corpus, not shared across all of them

**Vision.** Today almost every search product ships one configuration for everyone: a model, a pipeline and settings tuned on public benchmarks and averaged across the world's data. Real collections are not average. Scanned financial tables, indirect web clues and workplace chat are three different problems. We believe every corpus should get a search system fitted to it.

**Proof so far.**
- On the same fiscal collection, the same engine and the same index ranked the right document first **41.1%** of the time with logic built for that collection, and **12.2%** with generic logic.
- Across three very different collections, the per-collection systems matched our GPU system on 660 questions (57.6% against 58.5% hit@10). See the [results](README.md#results-at-a-glance).

## 2. An automatic research team for every customer

**Vision.** Fitting search to a corpus is research: study the data, form hypotheses, build candidates, test them honestly, repeat. No vendor can staff a researcher per customer, so every vendor ships the compromise. Our proprietary harness, working with our accumulated search knowledge, does that work automatically. It is like having full-time researchers assigned to every customer, except they work around the clock and do not cost a salary each.

**Proof so far.**
- The harness produced Yukti Anvesh in about **one day** for about **$1 of cloud spend** (index builds only), on three very different collections, with no GPU. See [HARNESS.md](HARNESS.md).
- We are sharing what it produced, not how it works.

## 3. A search that keeps improving, on your data

**Vision.** A generic product improves when its vendor ships a release. A system built around your corpus can keep improving against your data, measured on your questions. This is the part of the vision we think matters most.

**Proof so far.**
- The research process behind Yukti Anvesh was still finding gains when we stopped. We had not reached diminishing returns.
- **Not yet proven:** continuous improvement running on a customer's own collection. That is what the design-partner program is for. We will publish results on each partner's questions when we have them.

## 4. The advantage compounds

**Vision.** Every customer's corpus adds to the proprietary knowledge behind the harness, so every new customer starts further ahead than the last. A competitor can copy a model. They cannot copy accumulated research on how different collections behave, or the automated process that applies it.

```mermaid
flowchart LR
    A["A new customer's corpus"] --> B["A search built for it"]
    B --> C["Measured results<br/>and lessons"]
    C --> D["Proprietary knowledge grows"]
    D --> E["The next customer is<br/>fitted faster and better"]
    E --> A
```

**Proof so far.**
- The harness builds on our earlier search research, including what did not work, and Yukti Anvesh was produced in a day because of it.
- **Not yet proven:** that each additional customer measurably improves the next. We will show it as the number of collections grows.

## 5. Specialized search is also cheaper to run

**Vision.** The systems the harness builds run on CPUs with small indexes. A better product that is also cheaper to run leaves room for both margin and price, and it makes a dedicated search practical for customers who could never justify a research project.

**Proof so far.**
- Index on the Enterprise RAG corpus: **under 4 GB** against **over 100 GB** for our GPU system (more than 25x smaller).
- Median latency about 190 ms against 300-500 ms, measured on different hardware.
- Serving cost about **15x lower** at equal load (range 8-30x). This is modelled from AWS on-demand prices. We are re-running both systems on matching cloud hardware to confirm it.

## 6. Results anyone can check

**Vision.** Trust comes from public evidence. We publish our benchmark runs openly, with the grader's hash, the answers and a statement of what is and is not a clean test.

**Proof so far.**
- This repository publishes a run on **OfficeQA Pro V2: 68/90 (75.6%)** ([results](../officeqa-pro-v2/v0.1/)), against 66/90 reported by the previous best, Navi by Parsewise. It was one run with one seed per question, scored by the official grader (hash published), blind to the gold answers.
- That run's README states plainly that **this is not a clean holdout**: the skill rules behind that run were derived using the same 90 questions. We would rather say so than let someone else find it.

## The vision

```mermaid
flowchart LR
    subgraph today["Today: one size for everyone"]
        G["One generic search"] --> C1["Customer A"]
        G --> C2["Customer B"]
        G --> C3["Customer C"]
    end
    subgraph next["Yukti: one search per corpus"]
        H["Automatic research harness"] --> S1["Search built for A"]
        H --> S2["Search built for B"]
        H --> S3["Search built for C"]
    end
```

## Where this stands

| Claim | Status |
|---|---|
| Per-collection logic beats generic logic on the same engine | Proven: 41.1% against 12.2% hit@1 |
| The harness fits very different collections quickly and cheaply | Proven on three collections: about one day, about $1, no GPU |
| The result matches a strong GPU system | Proven on 660 questions from three hard benchmarks |
| Footprint and serving cost advantage | Measured for index size; serving cost is modelled and being validated |
| Public, checkable evidence | Started: OfficeQA Pro V2 published, with its limits stated |
| The same process works on customer collections | **Vision.** Design partners are how we prove it |
| Continuous per-customer improvement beats generic search over time | **Vision.** We expect the gap to widen, and we intend to show it |
| Each customer makes the next one better | **Vision.** To be shown as the number of collections grows |

We would rather show you what is measured and what is a bet than overclaim. The measured part is already unusual. The bet is where the company is.

## Where we are going

- **Now:** a few design partners run the harness on their own corpora.
- **Next:** continuous improvement per customer, reported on each customer's own questions.
- **Then:** a growing body of knowledge about how different collections behave, so a new corpus starts from a better place every time.

## Join us

We are looking for design partners with collections that are hard to search, and for investors who want to back a different way to build search.

**Contact:** open an issue on this repository, or message [@VaarunSinha](https://github.com/VaarunSinha) on GitHub.

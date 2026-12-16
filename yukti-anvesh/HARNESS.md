# The Yukti research harness

**The most interesting part of this project is not the search system. It is the harness that built it, in about one day and for about $1 of cloud spend.**

[Back to Yukti Anvesh](README.md)

---

## What it is

Yukti Anvesh, our CPU search system, matched our GPU system on 660 questions from three of the hardest retrieval benchmarks. That result is the output. The input was our **proprietary automatic research harness**, which, together with our accumulated search knowledge, does the work a search-research team normally does by hand.

We are not publishing how it works. We are publishing what it produced.

## What it produced

| | Yukti Anvesh |
|---|---|
| Time | about one day |
| Cloud spend | about $1 for the index builds* |
| GPUs used | none |
| Collections | three, very different: scanned financial tables, indirect web clues, workplace chat and email |
| Scale | about 613,000 documents, about a billion tokens |
| Accuracy | within one point of our GPU system on 660 questions, at 57.6% against 58.5% hit@10 |
| Index | 7.85 GB, against over 100 GB for the GPU system on one of the collections |
| Serving cost | about 15x lower than the GPU system at equal load (range 8-30x) |
| Latency | about 190 ms median, against 300-500 ms |

*Cloud spend for index builds only. It does not include the model usage of the agents that ran the harness.

```mermaid
xychart-beta
    title "hit@10 (%): first bar Yukti Anvesh (CPU), second bar our GPU system"
    x-axis ["Enterprise RAG Bench", "OfficeQA Pro v2", "BrowseComp-Plus"]
    y-axis "hit@10 (%)" 0 --> 100
    bar [64.5, 60.0, 23.0]
    bar [65.1, 62.2, 24.0]
```

```mermaid
xychart-beta
    title "Index size on the Enterprise RAG corpus (GB)"
    x-axis ["Yukti Anvesh", "GPU system (vectors alone)"]
    y-axis "GB" 0 --> 110
    bar [3.75, 100.3]
```

```mermaid
xychart-beta
    title "Serving cost per million queries (USD)"
    x-axis ["Yukti Anvesh", "GPU system"]
    y-axis "USD per million queries" 0 --> 250
    bar [14, 231]
```

## Why this matters

A search system that matches a GPU system at a fraction of the storage and cost is useful. A process that produces one in a day, on three very different collections, is worth more. The same process can be pointed at the next collection, and it is still improving.

## It carries across collections

The three collections have almost nothing in common, and the harness fitted each one inside the same request budget with no neural model in the serving path.

```mermaid
flowchart TB
    H["The harness"] --> F["Fiscal collection<br/>OfficeQA Pro v2"]
    H --> W["Web collection<br/>BrowseComp-Plus"]
    H --> T["Technical collection<br/>Enterprise RAG Bench"]
    H -.-> N["Your collection<br/>design partners"]
```

We have shown this on three collections, not on every kind of data. The design-partner program is how we test the rest.

## Proprietary knowledge compounds

The harness builds on what we have learned across our earlier search research, including what did not work. Each run starts from further along than the last. We are not publishing that knowledge.

## Design partners

We are rolling out access to a few design partners to run the harness on their corpora. If you have a collection that is hard to search, bring it.

**Contact:** open an issue on this repository, or message [@VaarunSinha](https://github.com/VaarunSinha) on GitHub.

# Yukti Anvesh

**Our CPU-only search system. It matched our GPU system on 660 questions from three hard retrieval benchmarks, with a 25x smaller index and about 15x lower serving cost.**

It has no neural models at query time.

> **The most interesting part is not the search system. It is the harness that built it.**
> A proprietary automatic research harness, working with our accumulated search knowledge, produced Yukti Anvesh in about one day and for about $1 of cloud spend.
> **[Read about the harness](HARNESS.md)** · **[Read the vision: a search built for every corpus](VISION.md)**

We are rolling out access to a few design partners.

---

## Results at a glance

660 questions from three benchmarks, scored against gold source documents. The search worker was sealed before it was run on these questions, and was not tuned on them.

| Benchmark | Collection | Questions | Documents |
|---|---|---:|---:|
| OfficeQA Pro v2 | Decades of U.S. Treasury reports: scanned tables, repeated accounts | 90 | 1,435 |
| BrowseComp-Plus | Open web, indirect clue-based questions | 100 | 100,195 |
| Enterprise RAG Bench | Technical workspace: chat, email, tickets, docs | 470 | 511,962 |

Together that is about 613,000 documents and a billion tokens.

| | Yukti Anvesh (CPU) | Our GPU system |
|---|---:|---:|
| hit@1 | 27.9% | 28.2% |
| **hit@10** | **57.6%** | **58.5%** |
| recall@10 | 47.2% | 48.1% |
| MRR | 0.373 | 0.379 |

```mermaid
xychart-beta
    title "hit@10 by benchmark (%): first bar Yukti Anvesh, second bar GPU system"
    x-axis ["Enterprise RAG Bench", "OfficeQA Pro v2", "BrowseComp-Plus"]
    y-axis "hit@10 (%)" 0 --> 100
    bar [64.5, 60.0, 23.0]
    bar [65.1, 62.2, 24.0]
```

| Benchmark | Yukti Anvesh | GPU system |
|---|---:|---:|
| Enterprise RAG Bench | 64.5% | 65.1% |
| OfficeQA Pro v2 | 60.0% | 62.2% |
| BrowseComp-Plus | 23.0% | 24.0% |

*hit@k: a question scores if at least one gold source document appears in the top k. recall@k: the share of all gold documents found in the top k. Many questions need several documents, so recall is lower than hit rate.*

Accuracy is within a point of the GPU system overall. BrowseComp-Plus is the weak spot for both, because its questions are written to be indirect.

## Storage, speed and cost

| | Yukti Anvesh | Our GPU system |
|---|---:|---:|
| Index, Enterprise RAG corpus (~512k docs) | **under 4 GB** | **over 100 GB** (token vectors alone) |
| Index, all three collections | **7.85 GB** | n/a |
| Hardware | CPU | 24 GB GPU, 128 GiB RAM |
| Median latency | 34 ms fiscal, 133 ms web, 228 ms technical (about 187 ms weighted) | 300-500 ms |
| Neural models at query time | none | yes |
| Cost at equal load and availability | **about 15x lower** (range 8-30x) | baseline |

```mermaid
xychart-beta
    title "Index size on the Enterprise RAG corpus (GB): Yukti Anvesh vs GPU system"
    x-axis ["Yukti Anvesh", "GPU system (vectors alone)"]
    y-axis "GB" 0 --> 110
    bar [3.75, 100.3]
```

```mermaid
xychart-beta
    title "Serving cost per million queries (USD): Yukti Anvesh vs GPU system"
    x-axis ["Yukti Anvesh", "GPU system"]
    y-axis "USD per million queries" 0 --> 250
    bar [14, 231]
```

- **Storage:** more than 25x smaller on the same corpus.
- **Cost:** about $14 per million queries against about $231 (AWS on-demand, 60% utilization, one spare box). The CPU figure is the mid case; its range is $7-$28.
- **Latency:** the two systems were measured on different hardware (an Apple M3 Pro and a GPU instance), so read it as "faster on the same questions", not as a controlled benchmark.

<details>
<summary>How the cost comparison was built</summary>

- GPU system: g5.8xlarge (24 GB GPU, 32 vCPU, 128 GiB) at $2.448/hour. It needs the RAM for a 100 GB vector index. Throughput is 4.9 queries/second per box (measured at 4 concurrent requests), which is the best measured figure, so the comparison does not favor us.
- CPU system: m7g.xlarge (4 vCPU Graviton3, 16 GiB) at $0.1632/hour. Throughput is 2.7, 5.3 or 10.7 queries/second per box (cautious, mid, measured-speed). The cautious case assumes cloud CPUs run at half the speed of the Apple M3 Pro we measured on.
- Both fleets are planned at 60% utilization plus one spare box.
- Ratios hold between 8x and 32x from 1 to 200 queries/second, centred near 15x. At low traffic it is simply the instance price ratio.
- Prices: AWS Price List, us-east-1, on-demand Linux, published 2026-12-14. Storage is $0.08/GB-month (gp3).
- Not included: data transfer, operations, reserved or spot pricing.

| Peak load | GPU system | CPU system (mid) | Ratio |
|---:|---:|---:|---:|
| 1 QPS | 2 boxes, $3,574/mo | 2 boxes, $238/mo | 15x |
| 10 QPS | 5 boxes, $8,935/mo | 5 boxes, $596/mo | 15x |
| 50 QPS | 19 boxes, $33,954/mo | 17 boxes, $2,025/mo | 17x |
| 200 QPS | 70 boxes, $125,093/mo | 64 boxes, $7,625/mo | 16x |
</details>

## Why it is logical, not just lexical

Keyword search counts matching words, but a question has structure: which periods it covers, which subject it is about, what kind of record it needs. Yukti Anvesh reads that structure, together with the structure of the collection, before it scores a single word, and searches accordingly. The details are proprietary.

The effect is measurable. On the fiscal collection, the same engine and the same index ranked the right document first **41.1%** of the time with the fiscal logic, against **12.2%** with generic logic.

```mermaid
xychart-beta
    title "Fiscal collection, hit@1 (%): same engine, same index"
    x-axis ["Fiscal logic", "Generic logic"]
    y-axis "hit@1 (%)" 0 --> 50
    bar [41.1, 12.2]
```

## Why it should generalize

We have shown this on three collections, not on every kind of data. We expect it to carry over because:

1. **Nothing is trained.** Everything comes from the corpus's own vocabulary, structure and statistics, so there is no model to retrain when data changes.
2. **One engine, small per-collection logic.** Adapting to a new corpus means changing a small, inspectable piece.
3. **Three very different structures.** Scanned financial tables, indirect web clues and workplace chat have little in common, and parity held on all three.
4. **Frozen before testing.** The worker was sealed before the replay.
5. **Reproducible builds.** Rebuilding from the same inputs produces a byte-identical index.
6. **A harness that finds the fit.** The per-collection logic came from our proprietary [research harness](HARNESS.md), not from hand-building.

```mermaid
flowchart TB
    E["One shared engine"] --> F["Fiscal logic<br/>OfficeQA Pro v2"]
    E --> W["Web logic<br/>BrowseComp-Plus"]
    E --> T["Technical logic<br/>Enterprise RAG Bench"]
    E -.-> N["Your collection<br/>design partners"]
```

## Limitations

- **BrowseComp-Plus is weak,** at about 23% hit@10 for both systems.
- **No abstention.** It returns a ranking and cannot say the answer is absent.
- **No multi-hop planning.** It does not chain lookups across documents.
- **Offline rebuilds.** Indexes are immutable snapshots, with no online updates.
- **Moderate absolute accuracy.** About four in ten questions miss every gold document in the top 10. This is parity, not perfection.
- **Cloud numbers are modelled.** CPU latency was measured on an Apple M3 Pro. We are re-running both systems on matching cloud hardware to tighten the cost range.

## FAQ

**Is this keyword search?**
No. Classical indexes are the substrate, but a logic layer fitted to each collection decides how to search before anything is scored. See the 41.1% against 12.2% result above.

**Why no neural models?**
We wanted to see how far corpus structure alone could go. On these benchmarks it reached the GPU system's accuracy with a far smaller index and no GPU.

**What is the harness?**
Our proprietary automatic research harness, which produced this system in about one day for about $1 of cloud spend. It is the main story, and we are sharing what it produced, not how it works. See [HARNESS.md](HARNESS.md).

**Are the questions really unseen?**
The search worker was frozen before the replay and was not tuned on these questions. The benchmarks are public, so the questions exist online. For transparency: our published OfficeQA Pro V2 answering run is a different system, and its rules were derived using the same 90 questions, as its [README](../officeqa-pro-v2/v0.1/README.md) states.

**How much smaller and cheaper is it?**
Under 4 GB against over 100 GB on the Enterprise RAG corpus (more than 25x), and about 15x lower serving cost at equal load, within a range of 8-30x.

**Is it faster?**
Median latency was about 190 ms against 300-500 ms, measured on different hardware. We read that as faster, not as a controlled comparison.

**Will it work on my data?**
We expect it to carry over to collections with similar structure, because nothing is trained and each collection gets its own small logic mode. The design-partner program is how we test that.

**Can I get access to the code or index?**
Not publicly yet. Design partners can request access.

## Design partners

We are rolling out access to a few design partners to optimize on their corpora. If you run search over reports, tickets, wikis, chat or the open web, bring a collection that is hard to search.

**Contact:** open an issue on this repository, or message [@VaarunSinha](https://github.com/VaarunSinha) on GitHub.

## Published evidence

Other public runs and their grader hashes are in the [repository root](../README.md). See [OfficeQA Pro V2 v0.1](../officeqa-pro-v2/v0.1/).

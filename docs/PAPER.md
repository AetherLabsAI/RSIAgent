# Paper and README sources

The README describes **RSIAgent: Autonomous Exploration for Recursive
Self-improvement in New Environments**, by Sibo Zhu, Shicheng Fan, Xinyue Wang,
Wenyi Wu, Kun Zhou, and Biwei Huang.

Read the [paper on arXiv](https://arxiv.org/pdf/2609.15364), or download the
[author-supplied PDF mirror](RSIAgent.pdf). For citations, use the
[arXiv preprint, arXiv:2609.15364](https://arxiv.org/abs/2609.15364).

The 50-page PDF mirror was supplied by the authors on September 15, 2026, and is
distributed byte-for-byte as received. It preserves the original pdfTeX output;
no recompilation or formatting changes were made for GitHub.

The method text was read from a clean local checkout at
revision `6e36cb432ddda99f8cc60a8af74d72b1a9b693d5` on September 13, 2026.
The main results and reporting scope were updated from local manuscript revision
`8c8d6006e6da2b0670bcd8f45d6428d047102afc` on September 14, 2026.

## Method sources

The title, author list, and overview follow `main.tex`, especially the abstract,
Introduction, Multi-Agent Harness Framework, and Multi-stage Autonomous
Exploration for RSI sections. The runtime mapping follows the Implementation and
Agent Interfaces appendix:

| Paper terminology | Runtime |
| --- | --- |
| Broad Recursive Self-exploration (BRS) | Phase 1: parallel experience acquisition, followed by ordered memory consolidation |
| Deep Recursive Self-exploration (DRS) | Phase 2: sequential target attempts and practice selected by the Curriculum Agent |
| Test-time memory reuse | Phase 3: the Actor Agent and Verifier Agent use the shared framework with frozen memory and sealed evaluation |

The failure-analysis summary follows the manuscript's Insufficiently Targeted
Exploration, Incomplete Verification, and Unreliable Memory Consolidation sections.

## Figure provenance

[The README framework image](assets/framework.png) is Figure 2 of the revised
manuscript (`fig:rsi-framework`), rendered from
`assets/exrsi-framework-evolving-memory.pdf`. The FreeCAD example shows how
memory evolves across exploration rounds and is frozen for downstream use.

Source PDF SHA-256:

```text
d53e8cd155dbd55ad912de107e335437a8334950a9df2afedf1a534a336d3326
```

The single-page PDF was rendered on a white background with pypdfium2 5.7.0
at 2,400 × 1,575 pixels. The README links to the full-resolution PNG.

## Reported results and scope

The README's partial-credit values are transcribed from `tab:main-results` in
`main.tex`. They are percentages, as are the corresponding full-credit rates:

| Benchmark | Partial w/o RSI | Partial with RSI | Full credit w/o RSI | Full credit with RSI |
| --- | ---: | ---: | ---: | ---: |
| OSWorld 2.0, 0808 offline | 71.97 | 78.98 | 37.80 | 42.68 |
| Agents' Last Exam, Near-term | 83.75 | 84.82 | 49.25 | 50.75 |

The RSI Task Selection and Reporting and Main-Table Reporting Details appendices
define how these figures were aggregated:

- **OSWorld:** 82 tasks, including a zero for T082's setup failure. The RSI row
  uses 41 reported non-diagnostic RSI scores, including regressions and recorded
  retries. The remaining 41 tasks retain their baseline scores.
- **ALE:** all 67 Near-term tasks. The RSI row uses 19 reported RSI-column
  entries and retains 48 baseline scores. The three GPU baseline results are
  included in both aggregates under the baseline-retention rule. Full credit is
  achieved on 33/67 tasks without RSI and 34/67 tasks in the RSI aggregate.
  Entries include local corrected grades, ECG results qualified by public-label
  transfer, and a no-BRS Tax Form variant.
- **Comparison scope:** retained baselines are not new RSI evaluations.
  Selected runs, checkpoints, budgets, and evaluation scopes are not fully
  matched. These tables are manuscript-reported results, not a new result-file
  audit or a matched-protocol leaderboard submission by this release.

## Stage ablations and the public runner

The four-task stage comparison uses an exploratory cohort selected for recorded
improvements: T080, T085, T089, and T106. `appendix/ablation_protocol.tex` describes
the historical baselines, single-stage scores, and two historical evaluation
draws averaged for each full-RSI result.

The broad-only condition evaluates preserved BRS memory directly. The deep-only
condition starts with empty memory and allows **at most two practice projects
selected by the Curriculum Agent**; target attempts and memory updates are additional.
The Actor Agent retains memory access, while the Curriculum Agent does not
directly read its memory in those comparisons.

Those ablations used separate experiment controls. The released default instead
uses `curriculum_review` and a read-only memory view for the Curriculum Agent, with no
two-project cap. See [Architecture](ARCHITECTURE.md) and [Operations](OPERATIONS.md)
for the supported runner interfaces.

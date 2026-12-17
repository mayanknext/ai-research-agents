# AI Research Agents

**Multi-agent workflows that do the first 80% of product and market research — so researchers spend their time on judgement, not gathering.**

Each agent owns one source of evidence. A synthesis agent merges their outputs into a structured brief with sources, confidence and open questions for human follow-up. Designed to run self-hosted (n8n on a VPS) with any LLM provider.

> Author: **Mayank Tiwari** — AI × UX Research × Design leader

---

## Architecture

```mermaid
flowchart TB
  Q[Research question] --> M[Market agent]
  Q --> C[Company agent]
  Q --> W[Website agent]
  Q --> R[Reviews agent]
  Q --> S[Social media agent]
  M --> X[Synthesis agent]
  C --> X
  W --> X
  R --> X
  S --> X
  X --> B[Research brief<br/>findings · sources · confidence · open questions]
  B --> H{Human review}
```

| Agent | Looks at | Returns |
|---|---|---|
| Market | Market size, trends, regulation | Macro signals with sources |
| Company | Competitor positioning, pricing, funding | Competitor profiles |
| Website | Product pages, messaging, flows | Value-prop and UX teardown |
| Reviews | App stores, G2, Capterra, forums | Pain points and praise, clustered |
| Social | LinkedIn, X, Reddit, YouTube | Sentiment and emerging themes |
| Synthesis | All of the above | Brief with evidence ledger |

## Design choices

- **One agent, one source** — easier to debug, evaluate and swap.
- **Evidence-first output** — every claim links to where it came from.
- **Human gate at the end** — the brief is a starting point for researchers, not a verdict.

## Roadmap

- [ ] `workflows/` — exportable n8n workflows
- [ ] `prompts/` — agent system prompts and output schemas
- [ ] `briefs/` — sample output brief
- [ ] `eval/` — coverage and source-accuracy checks

## Related

[signal-intelligence-framework](https://github.com/mayanknext/signal-intelligence-framework) · [synthetic-to-validated](https://github.com/mayanknext/synthetic-to-validated) · [mayanktiwari.space](https://mayanktiwari.space)

## License

MIT

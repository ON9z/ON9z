# Jiadong Lin (林嘉栋)

Independent researcher. I work on LLM agents and evaluation methodology for financial and retrieval tasks, and I publish what I ran — including negative results — as frozen, versioned packages with a manifest and a verifier.

## Research releases — frozen at v0.2.0 (2026-12-31)

| Repository | What it is | Status |
|---|---|---|
| [FinAgent](https://github.com/ON9z/finagent-paper-release) | Paper-trading research prototype for Chinese markets + a 28-claim conclusions ledger | frozen v0.2.0 |
| [RAG Evaluation](https://github.com/ON9z/rag-evaluation-release) | Coverage is not answer correctness: a small exploratory RAG evaluation | frozen v0.2.0 |
| [Factor Falsification](https://github.com/ON9z/factor-falsification-release) | Ten-gate validation of 42 prespecified A-share factor cells: 0 survivors | frozen v0.2.0 |
| [PandaAI Mining](https://github.com/ON9z/pandaai-mining-release) | PandaAI factor-mining exploration: five-factor pool, no alpha claim | frozen v0.2.0 |

**Frozen** means no further updates are planned except errata. The four repositories are independent releases from one research programme; their counts are not pooled across them.

## Agent engineering — active

| Repository | What it is | Status |
|---|---|---|
| [agent-lessons](https://github.com/ON9z/hoh-lun-ong-gow) | Failure modes and mechanism-building in long-horizon AI agent collaboration: 32 engineering guidelines, an installer, and a commit hook | active, v1.5.4 |

## Archived

| Repository | What it is | Status |
|---|---|---|
| [factor-falsification (legacy snapshot)](https://github.com/ON9z/factor-falsification) | The 2026-09-05 snapshot of Factor Falsification, kept as a pointer only | archived; superseded by the `-release` repository |

## Conventions

- The `-release` suffix marks sanitized, versioned public releases of the research programme.
- Each research release ships `MANIFEST.json` and `verify.py`. A passing check means the package is intact — not that the numbers have been independently replicated.
- Corrections and questions: please open an issue in the relevant repository.

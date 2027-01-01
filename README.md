# Jiadong Lin (林嘉栋)

Independent researcher. I work on LLM agents and evaluation methodology for financial and retrieval tasks. I publish what I ran, including negative results, as versioned packages with a manifest and a verifier.

## Research releases (2027-01-01)

| Repository | What it is | Status |
|---|---|---|
| [FinAgent](https://github.com/ON9z/finagent-paper-release) | Paper-trading research prototype for Chinese markets and a 28-claim conclusions ledger | v0.2.6, errata only |
| [RAG Evaluation](https://github.com/ON9z/rag-evaluation-release) | A small RAG evaluation: retrieval coverage does not guarantee a correct answer | v0.2.5, errata only |
| [Factor Falsification](https://github.com/ON9z/factor-falsification-release) | Ten-gate validation of 42 pre-specified A-share factor cells: 0 survivors | v0.2.5, errata only |
| [PandaAI Mining](https://github.com/ON9z/pandaai-mining-release) | PandaAI factor-mining notes: five-factor pool, no alpha claim | v0.2.5, errata only |

The four repositories are independent releases from one research programme; their counts are not pooled.

## Agent engineering (active)

| Repository | What it is | Status |
|---|---|---|
| [hoh-lun-ong-gow (agent-lessons)](https://github.com/ON9z/hoh-lun-ong-gow) | Failure modes and engineering practices for long-horizon AI agent collaboration: 32 guidelines, an installer, and a commit hook | active, v1.8.1 |

## Archived

| Repository | What it is | Status |
|---|---|---|
| [factor-falsification-legacy](https://github.com/ON9z/factor-falsification-legacy) | 2026-09-05 snapshot of Factor Falsification, kept as a pointer | archived; superseded by the `-release` repository |

## Notes

- The `-release` suffix marks sanitized, versioned public releases.
- Each research release ships `MANIFEST.json` and `verify.py`. A passing check means the package is intact; it is not an independent replication.
- For corrections, open an issue in the relevant repository, or contact: 3577656929@qq.com.

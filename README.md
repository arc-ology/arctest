# arctest

`arctest` is a dense 1-second research and evaluation engine for strategy work that must hand off cleanly to Arcology4. The core rule is that a validated strategy should already be an Arcology4-loadable Python strategy module: no strategy-specific adapter harness, no alternate live implementation, and no evaluator-only output translator.

The current implementation covers the queue-backed backtest, sweep, evaluator, regime, reference-card, and Arcology4 handoff slices from `arctest spec.md`:

- package code lives under `src/arctest/`
- the `arctest` CLI owns queue/status commands and thin job submitters
- the queue is SQLite-backed at `artifacts/queue/arctest_queue.sqlite` with WAL, leases, heartbeats, lifecycle events, and stale-lease recovery
- public strategy/data contracts are in `src/arctest/contracts/`
- the canonical strategy template is `src/arctest/strategies/templates/arcology4_strategy_template.py`
- `arctest strategy new` writes new Arcology4-loadable strategy files from that canonical template
- queue workers can execute Phase 1 generated-fixture backtest jobs and write compact artifacts
- `--artifact-policy full` is a queued backtest/sweep override for dense debug table artifacts
- `--require-parquet` is an opt-in production gate that fails if table artifacts would use JSONL fallback
- `arctest data ingest-ohlcv` normalizes OHLCV rows or Databento DBN files into raw-price lake partitions with exact or root-prefix symbol mapping, quarterly front-month filtering, duplicate/spread filtering, and an ingest manifest
- `arctest data covariate-registry` prints the versioned covariate feature registry used by materialization manifests
- `arctest data materialize-covariates` builds deterministic one-step covariate lake partitions from normalized raw-price rows
- `arctest data materialize-catalog` builds a DuckDB `v_strategy_features` catalog from normalized raw-price rows and writes an ingest manifest
- `arctest sweep` expands deterministic grids, writes planned configs, and submits one queued backtest job per cell
- queued `arctest eval` jobs classify backtest manifests and write compact evaluation packets, ledgers, family packets, and Arcology4 handoff records for admissible candidates
- Arcology4 handoff records are schema-validated compact admission packets; unresolved handoff assumptions become blockers instead of hidden caveats
- backtests can consume validated precomputed or computed regime frames through `StrategyContext.regime_frame` with dependency enforcement and manifest provenance
- optional regime dependencies with `block_signal` or `flatten_signal` zero affected strategy signals before execution and record fallback counts in the manifest
- `arctest data construct-continuous` selects front-contract rows, records roll transitions, and writes adjusted continuous raw-price partitions from normalized raw rows
- optional strategy live hooks are replayed against dense batch output and recorded as `absent`, `present_unproven`, or `parity_proven`
- `vectorbt_stats.json` uses `vectorbt.Portfolio.from_signals` when VectorBT is installed and records an explicit unavailable status otherwise
- the repo-owned futures kernel writes explicit order/trade economics, exposure metrics, costs, and MAE/MFE-style trade excursion fields alongside VectorBT stats
- `arctest refs` retrieves up to five compact formula cards from the reviewed quant idea corpus with opt-in source expansion
- `arctest refs materialize-corpus` writes first-class `references/cards` and `references/sources` files from the reviewed corpus
- `arctest.mcp.references` exposes package-owned MCP tools for compact reference-card search and single-card retrieval
- existing quant idea-card MCP code remains under `mcp/quant_ideas/`
- `arctest codex run` wraps `codex exec --json` and writes exact usage ledgers for long-running agents

## Operator Path

The intended operator path is a repo-local virtual environment:

```bash
python3 -m venv .venv
.venv/bin/python -m pip install -e ".[test]"
.venv/bin/arctest queue status
.venv/bin/python -m pytest
```

This environment may not already have the heavy research dependencies installed. Core tests avoid importing pandas, DuckDB, PyArrow, Databento, or VectorBT so queue and contract work can still be validated before the full stack is installed.

## Useful Commands

```bash
python3 -m arctest.cli queue status
python3 -m arctest.cli status
python3 -m arctest.cli strategy new --output /tmp/generated_strategy.py --strategy-id generated_strategy
python3 -m arctest.cli data ingest-ohlcv --input historical_data/sample_ohlcv.jsonl historical_data/sample.dbn.zst --map ESH6=ES_CONT_1S --output-root data_lake/raw_price
python3 -m arctest.cli data ingest-ohlcv --input historical_data/sample_ohlcv.jsonl --map ESH6=ES_CONT_1S --output-root data_lake/raw_price --require-parquet
python3 -m arctest.cli data construct-continuous --input data_lake/raw_price/sample.jsonl --output-root data_lake/raw_price_continuous
python3 -m arctest.cli data covariate-registry --covariate-version covariates_v1
python3 -m arctest.cli data materialize-covariates --input data_lake/raw_price/sample.jsonl --output-root data_lake/covariates
python3 -m arctest.cli data materialize-catalog --input data_lake/raw_price/sample.jsonl --catalog artifacts/catalog/arctest.duckdb
python3 -m arctest.cli backtest --config configs/backtest.yaml
python3 -m arctest.cli backtest --config configs/backtest.yaml --artifact-policy full
python3 -m arctest.cli backtest --config configs/backtest.yaml --require-parquet
python3 -m arctest.cli backtest --config configs/backtest.yaml --set strategy.params.size=2.0
python3 -m arctest.cli backtest --config configs/backtest.yaml --local-debug --force
python3 -m arctest.cli backtest --config configs/generated/<strategy_id>_2025_full.yaml --force --write-strategy-index
python3 -m arctest.cli sweep --config configs/sweep.example.yaml --dry-run --disable-regime
python3 -m arctest.cli sweep --config configs/sweep.example.yaml --disable-regime
python3 -m arctest.cli sweep --config configs/sweep.example.yaml --artifact-policy full --disable-regime
python3 -m arctest.cli eval --manifest artifacts/backtests/<run_id>/backtest_manifest.json --output-root artifacts --force
python3 -m arctest.cli eval --manifest artifacts/backtests/<run_id>/backtest_manifest.json --output-root artifacts --force --cleanup-parquet
python3 -m arctest.cli eval --manifest artifacts/backtests/<run_id>/backtest_manifest.json --output-root artifacts --force --write-strategy-index
python3 -m arctest.cli refs search --query "ES/NQ lead lag regime formulas" --topic lead_lag --limit 5
python3 -m arctest.cli refs materialize-corpus --output-root references
python3 -m arctest.cli codex run --agent-id genstrat-001 --workflow genstrat --quiet --prompt 'use $genstrat and create one new strategy'
python3 -m arctest.cli codex report --workflow genstrat
python3 -m arctest.mcp.references --validate
arctest-references-mcp --validate
python3 -m arctest.cli queue worker --once
```

`backtest` submits one queued job by default. `backtest --set PATH=VALUE` applies typed dotted config overrides before hashing and records them in the resolved config. `backtest --local-debug` is the explicit debug exception: it runs the same backtest runner directly, writes the normal artifacts, prints compact JSON with the manifest path, and does not touch the queue. `backtest --write-strategy-index` makes the worker run eval and update the strategy index after that backtest completes. `sweep --dry-run` writes planned configs and compact sweep status without queue jobs. `sweep` submits one queued backtest job per expanded cell. `eval` submits one queued evaluator job for one or more manifests. `eval --write-strategy-index` is opt-in and updates `artifacts/strategy_index.csv` plus `artifacts/strategy_index_events.jsonl`. `refs search` returns compact formula cards without raw source material. `--cleanup-parquet` is opt-in and removes only manifest-referenced parquet table outputs. `queue worker` executes generated-fixture backtests, evaluator jobs, and status artifact updates; `--sweep-id`, `--source-id`, `--max-jobs`, and `--quiet` support isolated, bounded worker pools.
`codex run` captures raw Codex JSONL off-screen and appends central usage rows to `artifacts/codex_usage/usage_events.jsonl` and `artifacts/codex_usage/usage.csv`; `codex report` summarizes exact usage and burn rate from those rows.

## Contract Docs

- `contracts/strategy_contract.md`
- `contracts/data_contract.md`
- `contracts/queue_contract.md`
- `contracts/regime_consumption_contract.md`
- `contracts/eval_packet_schema.md`
- `contracts/arc4_handoff_contract.md`
- `contracts/reference_card_schema.md`
- `docs/progress.md`
- `docs/sweeps.md`
- `docs/evaluator.md`
- `docs/codex_usage.md`
- `docs/regime_bridge.md`
- `docs/references.md`

These are intentionally short. Machine-readable schemas, manifests, compact packets, and tests should enforce behavior as the implementation grows.
# arctest

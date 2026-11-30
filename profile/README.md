<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/logo-light.svg">
    <img src="assets/logo-light.svg" alt="Ormaos" width="64" height="64">
  </picture>
</p>

# Ormaos

Ormaos records and shows what happened inside your Python execution — the runtime context for your agent and for you.

## What it records

- **Calls**, with the shape of the arguments and of the result.
- **Exceptions**, also the swallowed ones: where raised, where handled.
- **I/O** by line of code: sqlite3, files, subprocesses, HTTP.
- **Logs**, also the records the level dropped.
- **DataFrames and tensors**: rows and columns, shape, dtype, nulls, NaN and inf.

Shapes, never values. Values are recorded only in a run started with `--values`.

## Quick start

```bash
git clone https://github.com/ormaos/ormaos-examples && cd ormaos-examples/order-sync
python3 -m venv .venv && .venv/bin/pip install git+https://github.com/ormaos/ormaos-python
./reset.sh && .venv/bin/ormaos run -- .venv/bin/python job.py
```

## Benchmark

It measures the share of questions about what happened inside 9 Python executions that a Claude agent answered right: with nothing but the folder the execution left (none), with a raw VizTracer trace of it (raw), with an Ormaos recording of it (ormaos), or with an Ormaos recording that also has values (ormaos-values).

The run of 2026-11-28, in a controlled environment (a new container per run, network limited to the model's host): N = 108 runs (9 tasks x 4 arms x 3 runs), Claude Code 2.1.322, model claude-opus-5-5. Mean score, with its 95% bootstrap interval: none 0.68 (0.54 to 0.82), raw 0.87 (0.79 to 0.95), ormaos 0.95 (0.90 to 0.99), ormaos-values 0.95 (0.90 to 0.99). [ormaos.com/benchmarks](https://ormaos.com/benchmarks/)

Of the 213 answers of each arm, right, null and wrong (null: the task told every agent to "give null for an answer you cannot find out"): none 147, 66, 0; raw 186, 27, 0; ormaos 202, 10, 1; ormaos-values 202, 11, 0. The report, with its limits: [`report.md`](https://github.com/ormaos/ormaos-examples/blob/main/agent-bench/harness/results/knows2/claude-code-claude-opus-5-5/20261128-122641/report.md).

claude-sonnet-5-5 with an Ormaos recording (`ormaos`), claude-opus-5-5 with static context (`none`) — right answers: 202 of 213, against 147 of 213; mean score: 0.95 (0.90 to 0.99), against 0.68 (0.54 to 0.82), the two 95% intervals do not overlap; cost of the 27 runs: $1.76, against $2.59 for 27 ([ormaos.com/benchmarks](https://ormaos.com/benchmarks/)).

## Repositories

| Repository | What it is |
|---|---|
| [ormaos-python](https://github.com/ormaos/ormaos-python) | the recorder and the `ormaos` command line, for Python 3.12 or newer |
| [ormaos-examples](https://github.com/ormaos/ormaos-examples) | example programs, the demo page and the agent benchmark |
| [docs](https://github.com/ormaos/docs) | the documentation at docs.ormaos.com |

## Links

- [ormaos.com](https://ormaos.com)
- [docs.ormaos.com](https://docs.ormaos.com)
- [ormaos.com/benchmarks](https://ormaos.com/benchmarks/)
- [ormaos.com/demo](https://ormaos.com/demo/)
- [x.com/ormaoshq](https://x.com/ormaoshq)

## Not yet

- A package on PyPI. Install from GitHub.
- A stable recording format. Today's is `provisional-0`.
- Windows: not tested. Tested on Linux and macOS, in CI.

## License

Apache 2.0.

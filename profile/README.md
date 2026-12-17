# Capsoryn

### Intelligence without a fixed runtime.

Capsoryn is open-source infrastructure for persistent, portable, model-independent AI agents.

An agent lives in an **Agent Capsule**: its task, its conversation in a provider-neutral form, its files and a tamper-evident log of everything it did. Because the capsule holds the whole state, the agent can stop and resume, survive a crash, branch into parallel attempts on different models, and move to another machine without losing its work.

## Repositories

| Repo | What it is |
|---|---|
| [capsoryn](https://github.com/capsoryn/capsoryn) | The runtime and the `capsoryn` CLI (Python) |
| [capsule-spec](https://github.com/capsoryn/capsule-spec) | The open Agent Capsule specification, schemas and conformance checker |

## Principles

- **Open specification.** The capsule format is vendor-neutral, so any runtime can implement it.
- **User-owned state.** Capsules are plain files you can read, copy and keep.
- **Provider-independent.** Use any model through one gateway and switch mid-task.
- **Verifiable.** Every action goes into a hash-chained log, and a checker detects any edit made later.
- **Honest limits.** Switching models carries over application state, not a model's hidden state. A verified log proves the record wasn't altered. It doesn't prove the output is correct.

Status: pre-alpha, under active development. Licensed under Apache-2.0.

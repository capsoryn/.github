# Capsoryn

### Intelligence without a fixed runtime.

Capsoryn is an open-source runtime for AI agents that keep their work.

Each agent lives in an **Agent Capsule**: its task, its conversation, its files and a tamper-evident log of everything it did. Because the capsule holds the whole working state, an agent can:

- **Stop and resume**, or recover after a crash, from its last saved step
- **Switch models** halfway through a task
- **Branch** into several attempts, so you can keep the best one
- **Move** to another machine as a single file
- **Prove its record** hasn't been changed, with optional receipts on Robinhood Chain

**[Website](https://capsoryn.xyz)** · **[Try it in your browser](https://app.capsoryn.xyz)** · **[Quickstart](https://capsoryn.xyz/docs/quickstart/)** · **[中文](https://capsoryn.xyz/zh/)**

## Repositories

| Repository | What it is |
|---|---|
| [capsoryn](https://github.com/capsoryn/capsoryn) | The runtime, the `capsoryn` command and the API (Python) |
| [capsule-spec](https://github.com/capsoryn/capsule-spec) | The open Agent Capsule specification, schemas and conformance checker |
| [capsoryn-web](https://github.com/capsoryn/capsoryn-web) | The web app |
| [capsoryn-contracts](https://github.com/capsoryn/capsoryn-contracts) | The on-chain receipt registry |
| [capsoryn-site](https://github.com/capsoryn/capsoryn-site) | The website and docs |

## What we don't claim

Switching models carries over the conversation, files and state, not a model's hidden reasoning. A verified log proves the record wasn't altered, not that the work is correct. The full list is in [Honest limits](https://capsoryn.xyz/docs/limits/).

Status: release candidate for 0.1.0, still under active development. Licensed under Apache-2.0.

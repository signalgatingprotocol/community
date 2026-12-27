# Signal Gating Protocol community

How the Signal Gating Protocol is run, and how to propose a change to it.

Signal Gating sits between your agents. Gates decide which messages each agent sees. Every decision is recorded.

## The four parts

| Part | What it does |
| --- | --- |
| [Signal](https://signalgatingprotocol.github.io/guides/signals/) | A message with a type. It cannot be changed once made. |
| [Gate](https://signalgatingprotocol.github.io/guides/gates/) | Passes a signal, changes it or drops it. |
| [Agent](https://signalgatingprotocol.github.io/guides/agents/) | Receives signals and acts on them. |
| [Mesh](https://signalgatingprotocol.github.io/guides/mesh/) | Connects agents and carries signals between them. |

The [Python SDK](https://github.com/signalgatingprotocol/python-sdk) is the reference implementation.

## What works today

| Part of the protocol | Status |
| --- | --- |
| Signals, gates, agents and meshes | In the Python SDK, early release |
| Saving signals and run records as JSON | In the Python SDK, early release |
| Tool policy that denies by default | In the Python SDK, early release |
| Working across languages, with shared tests | Draft |

A draft is a proposal, not a requirement. It becomes part of the protocol only through the RFC, specification, conformance and release process described here.

## Start here

| Goal | Destination |
| --- | --- |
| Read the current draft | [Specification](https://signalgatingprotocol.github.io/specification/) |
| Build with the reference implementation | [Python SDK](https://github.com/signalgatingprotocol/python-sdk) |
| Ask a question or challenge the design | [Discussions](https://github.com/orgs/signalgatingprotocol/discussions) |
| Propose a protocol change | [RFC process](./rfcs/README.md) |
| Understand project decisions | [Governance](./GOVERNANCE.md) |
| Report a vulnerability privately | [Security policy](./SECURITY.md) |

## Repository scope

This repository contains governance, RFCs, contribution guidance, conduct
rules, and protocol-level issue templates. Executable implementation work
belongs in the affected SDK repository. Published documentation and the draft
specification live on the project website.

## License

Apache License 2.0. See [LICENSE](./LICENSE).

# Keryx

*The herald for your coding agents.*

Keryx is a mailbox and control layer that lets coding agents (Zoo Code, Roo,
Claude Code, Codex, Bob and others) work together safely: named seats,
requests and replies, approvals, interrupts, a shared task board, and pairing
across machines. Every message is a file, so nothing is lost across reloads.

**Status:** pre-release. The first public version is being prepared.

## What it does

- Named seats and a lead, with a policy that says who may ask whom for what.
- Requests, replies, approvals and interrupts, with a journal of every action.
- A task board and per-seat queues.
- Pairing of workspaces across machines.
- An approval daemon for safe, bounded, auditable approvals.

## Roadmap

- Observability dashboard (Argus): a read-only view of seats, in-flight work,
  prompts, approvals and the audit trail.
- A grid of lightweight coding agents.
- Air-gapped deployment support.

## Licence

Keryx is **source-available**, not open source.

- Server and bridge: Business Source License 1.1 (`LICENSE`). Production use,
  including commercial use, is permitted. Running it in an air-gapped
  deployment needs Innovox's written approval (see `COMMERCIAL.md`). Each
  version converts to Apache-2.0 four years after publication.
- Client components: Apache License 2.0 (`LICENSE-CLIENT`, see `NOTICE`).

Contributing: see `CONTRIBUTING.md` and `CLA.md`. Security: see `SECURITY.md`.

(c) 2026 Innovox Limited. https://www.innovox.uk

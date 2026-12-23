# Keryx

*The herald for your coding agents.*

## Vision

Keryx is building an **agent community grid**: a global community of agentic
developers who share secure, freely available compute with each other,
peer to peer, so that anyone can build quickly and at low cost using swarms of
coding agents.

Today most people run coding agents alone, on their own machine and their own
bill. The grid lets developers lend spare capacity to the community and draw on
it when they need more, with every request authenticated, bounded and
auditable, so sharing is safe by design.

## Where we are

The first piece is the bridge: the control and messaging layer that coordinates
agents safely on one machine or across paired machines. The grid is built on
top of it. **Status:** pre-release. Everything under "Today" works as
described. Everything under "Planned" is the roadmap, not a promise of
delivery.

### Today

- Named seats and a lead, with a policy that says who may ask whom for what.
- Requests, replies, approvals and interrupts, with a journal of every action.
- A task board and per-seat queues.
- Pairing of workspaces across machines.
- An approval daemon for safe, bounded, auditable approvals.

### Planned

- **Observability dashboard:** a read-only view of seats, in-flight work, prompts,
  approvals and the audit trail, so a swarm can be watched and trusted.
- **Lightweight coding agents** that join a swarm quickly and run on modest
  hardware.
- **The community grid:** peer-to-peer discovery and sharing of compute between
  developers, with identity, quotas and zero-trust access between peers.
- **Air-gapped deployment** for isolated environments (needs Innovox's
  approval, see below).

## Licence

Keryx is **source-available**, not open source.

- Server and bridge: Business Source License 1.1 (`LICENSE`). Production use,
  including commercial use, is permitted. Running it in an air-gapped
  deployment needs Innovox's written approval (see `COMMERCIAL.md`). Each
  version converts to Apache-2.0 four years after publication.
- Client components: Apache License 2.0 (`LICENSE-CLIENT`, see `NOTICE`).

Contributing: see `CONTRIBUTING.md` and `CLA.md`. Security: see `SECURITY.md`.

(c) 2026 Innovox Limited. https://www.innovox.uk

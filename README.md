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

## Lightweight workers, work split between them

The agents on the grid are **lightweight**: each worker uses only a small
amount of CPU, memory and bandwidth, so it can run on a spare laptop, an idle
desktop or a quiet server without getting in the way. Instead of one large
agent doing everything, a coding job is **split into small tasks shared
between many workers**, worked in parallel, and brought back together for
review. That is what makes swarms fast and cheap.

## Trust model: zero trust and quantum safe

A shared grid only works if you can trust code you did not write. Keryx is
designed around two principles:

- **Zero trust.** No peer, agent or message is trusted because of where it
  comes from. Every request is authenticated, authorised for one purpose, and
  checked against policy, and every action is recorded. Work runs with the
  least privilege it needs.
- **Quantum safe.** Identity, signing and key exchange are designed to use
  post-quantum cryptography, so that signed work and recorded history stay
  trustworthy as quantum computing matures.

Together these aim to prevent **code poisoning** (tampered or malicious code
entering a swarm's work), **prompt and command injection**, and
impersonation of agents or peers. Signed, attributable work and bounded
approvals are the mechanism, not an afterthought.

## For departments and teams

The same grid lets an organisation put its **unused machines and server
capacity** to work, so that its teams can build apps and services faster
without buying new infrastructure, while staying inside its own security
boundary.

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

- **Observability (Argus):** a read-only view of seats, in-flight work, prompts,
  approvals and the audit trail, so a swarm can be watched and trusted.
- **Lightweight coding workers** that join a swarm quickly, run on modest
  hardware with a small resource footprint, and take a share of a coding job
  that has been split into tasks.
- **The community grid:** peer-to-peer discovery and sharing of compute between
  developers, with identity, quotas and zero-trust access between peers.
- **Zero-trust, post-quantum security:** signed and attributable work, bounded
  approvals, and defences against code poisoning and injection. None of this
  is shipped yet beyond the existing approval and audit controls.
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

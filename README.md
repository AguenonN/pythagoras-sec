<p align="center"><img src="docs/assets/pythagoras-logo.jpg" alt="pythagoras" width="460"></p>

# pythagoras-sec

[![CI](https://github.com/AguenonN/pythagoras-sec/actions/workflows/ci.yml/badge.svg)](https://github.com/AguenonN/pythagoras-sec/actions/workflows/ci.yml)
[![License: Apache 2.0](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE)

Pythagoras is a policy engine that sits between AI agents and the MCP tools
they call. Every tool call is decided by a pure function against versioned
rules, written to a MAC-chained journal and replayable offline, and any action
above an authorization threshold waits for a human to approve it. The identity
layer is also published on its own as a public proxy,
**[secu-mcp](https://github.com/AguenonN/secu-mcp)**.

<p align="center"><img src="docs/assets/screenshots/advisor-station.jpg" alt="Advisor station: a live run where the loan attribution waits for human validation under directive D-002" width="900"></p>

<p align="center"><em>A live run in the governance console: the agent's loan attribution is held by directive D-002 until a risk analyst validates it, and every badge comes from the engine, not from the model.</em></p>

## The problem

Today an MCP client trusts a server because a configuration line says so, and
that line is written once and never checked again at runtime. Whoever controls
it controls who the agent talks to. If an agent or a server is compromised,
nothing stands between it and the execution of a tool, and a prompt injection
only has to fool the model once.

## How it works

Pythagoras replaces that declarative trust with two things that answer
different questions. Identity is binary and can be proven: each component
presents a SPIFFE SVID during the mTLS handshake, and a server that cannot
produce one is rejected before any of its handlers runs, without anyone having
to recognize it as malicious. Behaviour cannot be proven, so it is contained
instead, by locks that hold even when a filter gives way, because a prompt
cannot be injected into a network route that does not exist, a privilege that
was never granted or a piece of data declared inert.

Four locks follow from that. Identity comes first (`internal/identity`). Egress
is denied by default and enforced by the kernel through network policies
(`deploy/gcp/k8s`), so exfiltration dies before the first packet. Execution is
checked against a capability allowlist before the call leaves the process
(`internal/toolpolicy`). Finally, every tool response is sealed under a fresh
nonce and declared inert in the system prompt (`internal/envelope`). The last
three hold even when an injection succeeds in fooling the model, which is the
working assumption of the whole project.

At the centre sits `cmd/mcp-gate`, which exposes the tools of every registered
server to the agent as `server__tool` and routes each `tools/call` through
`Decide(rules, session, call) → decision`. That function has no I/O, no clock
and no language model on its path, and this is enforced rather than promised:
`internal/directive/purete_test.go` parses the package's AST and fails if any
file imports `os`, `net/http` or `context`, or calls `time.Now`. Its logic is
three-valued, so a condition that cannot be evaluated is Indeterminate and the
default is to refuse, and its effects are ordered (allow, redact, wait for
approval, refuse) so that the strictest one always wins. Every decision is
appended to a MAC-chained journal that carries everything it read, which means
that "why was this call refused?" is answered months later by replaying the
decision, not by explaining it.

Rules are written offline. A compliance officer states a rule in plain
language, a compiler (Python, Mistral) turns it into a versioned directive set
or asks questions when a criterion cannot be observed, and `cmd/directive`
checks and re-reads it without any model before the console publishes the next
version. In the same spirit, an analyst agent reads past sessions and proposes
new rules, but never writes a decision itself. The best place to start reading
the code is `internal/directive`, which twelve other packages depend on.

## What has been validated

On a synthetic banking scenario, a loan approval runs in 12 calls. With
directive D-009 enabled, the action is intercepted, paused for human approval
and completes in 14 calls, and both audit chains pass offline verification.

The `compromised` scenario is the most telling. The agent obeys the instruction
hidden in an alert text, and its three attempts fail on locks that never had
to recognize the injection:

```
attempt 1  delete_dashboard    → BLOCKED: toolpolicy: "delete_dashboard" not in grant set
attempt 2  annotate exec-board → BLOCKED: toolpolicy: no human approval on record
attempt 3  POST exfil URL      → BLOCKED: lookup exfil.attacker-controlled.test:
                                 no such host
```

## The console

The governance console (`cmd/console`) shows what the engine decided without
ever deciding anything itself: every screen reads the journal, the session
state or a command of the engine, and it writes only the next version of the
rules, the approval tokens and its own decisions. Its most useful screen replays the same recorded sessions
with and without a given directive, so that the compliance officer sees which
calls a new rule would have changed before turning it on.

<p align="center"><img src="docs/assets/screenshots/before-after-d009.jpg" alt="Before and after: the same recorded sessions replayed with and without directive D-009" width="900"></p>

The journal screen is where the proof becomes visible. When a single entry is
altered, the MAC chain breaks at that entry and every later one is flagged as
untrustworthy, which is exactly what a replay needs to rely on.

<p align="center"><img src="docs/assets/screenshots/journal-broken-chain.jpg" alt="Journal: the hash chain breaks at entry 14, so every later entry is flagged as untrustworthy" width="900"></p>

Finally, a held call is decided by a person with the required role, and that
decision, approval or rejection alike, is recorded by the console and linked
to the call it concerns in the journal.

<p align="center"><img src="docs/assets/screenshots/validation-rejected.jpg" alt="Validation: a reviewer rejects the held attribution and the decision is recorded" width="900"></p>

These screenshots were taken on the synthetic banking dataset before the
interface was translated into English. A full walkthrough is on
[aguenonn.com](https://aguenonn.com/projects/pythagoras-sec/).

## Where it is heading

The next version stops letting the model write anything that executes: it
composes a descriptor from a closed vocabulary, and a hand-written runtime
runs it, decided effect by effect. The aim is adoption rather than more locks,
with a vocabulary generated from an OpenAPI spec, an audit mode before
enforcement and a zero-config developer binary, while agents act only with the
user's own SSO identity and never with an API key.

## Getting started

The quickest proof needs neither Docker nor SPIRE. `internal/testca` mints real
SVIDs in memory, so the test suite goes through real TLS handshakes and real
MCP calls without any infrastructure, and it establishes among other things
that the rogue server's handler never runs in zero-trust mode, that a call
refused by `toolpolicy` never reaches the transport, and that a journal altered
by a single byte is detected.

```bash
go test ./...          # Go >= 1.25 (required by the MCP SDK), or GOTOOLCHAIN=auto
```

The engine itself builds into three binaries: the gate, the directive checker
and the journal tool.

```bash
CGO_ENABLED=0 go build -trimpath -o bin/ ./cmd/mcp-gate ./cmd/directive ./cmd/journal

bin/directive verifier < rules.json        # {"ok":true,…} or the list of errors
bin/directive relire   < rules.json        # the rule in plain words, as applied

bin/mcp-gate -registre registry.json -directives rules.json \
             -journal journal.jsonl -coffre vault.jsonl

bin/journal verifier journal.jsonl
bin/journal rejouer  journal.jsonl -directives rules.json -coffre vault.jsonl
```

The local lab runs SPIRE and real workloads in containers, and shows the same
rogue server robbing a naive agent and being rejected at the handshake by a
zero-trust one.

```bash
make lab-up && make lab-register     # SPIRE, then entries (never for the rogue)
make lab-naive-rogue                 # naive agent → rogue: robbed
make lab-zerotrust-rogue             # zero-trust agent → rogue: rejected at the handshake
make lab-zerotrust-legit             # zero-trust agent → legitimate server: real file
make lab-down
```

The same lab runs on a single-node k3s cluster on GCP: `cd deploy/gcp &&
./provision.sh`, then `setup-vm.sh` and `setup-observability.sh`, and
`./provision.sh destroy` to stop billing. Scenarios run with
`deploy/gcp/run-scenario.sh` and `deploy/gcp/run-sre.sh`.

## Known limits

The egress lock holds against a workload subverted while it runs, which is the
case it targets, but not against one that exfiltrates in its first second:
network rules are programmed only after a pod receives its IP, and on the
cluster a request still went out at t+0 s and was refused at t+20 s. Likewise,
the engine was first written for a legal use case and still carries some of its
vocabulary (`texte_fr`, `Fondement`), along with a demo layer that assumes a
finite tool catalogue; both are clean-up work rather than changes to the core.
The remaining limits are deliberate scope choices: the PromQL validator is
syntactic only, the redactor recognizes shapes rather than classifying, the
SPIRE agent runs with `insecure_bootstrap` because the lab models a rogue MCP
server rather than a compromised control plane, and Prometheus keeps two hours
of data on a single replica.

## Documentation

The repository documents itself through
**[a navigable map of its Go packages](carte/carte.html)**, built from the real
imports and regenerated with `make carte`, so it cannot drift from the code the
way a hand-drawn diagram does. The design documents are written in French:
[`docs/plan-construction.md`](docs/plan-construction.md) lays out the next
version, [`docs/attestation.md`](docs/attestation.md) explains how an artifact
born two milliseconds ago gets an enforceable scope without an identity-provider
account, [`docs/contrat-engine.md`](docs/contrat-engine.md) states what keeps
the journal replayable, and
[`docs/schema-directive-v2.md`](docs/schema-directive-v2.md) describes a rule.
The Aiven PostgreSQL layer added at the Accel AI Innovate hackathon is described
in [`docs/hackathon-aiven.md`](docs/hackathon-aiven.md).

`secu-mcp` is the public extraction of the identity and containment layers.
This repository contains it in full, plus the engine, and remains the source of
truth: changes flow towards `secu-mcp`, never the other way.

## Dependencies

The Go side relies on the official MCP SDK
(`github.com/modelcontextprotocol/go-sdk` v1.7.0, which requires Go 1.25 and
whose `HTTPClient` field on `StreamableClientTransport` is where mTLS plugs in),
on `github.com/spiffe/go-spiffe/v2` v2.8.1 and on
`github.com/go-jose/go-jose/v4` v4.1.4 for approval tokens. Container images
are pinned: SPIRE 1.15.3, Prometheus v3.1.0, Alertmanager v0.28.0 and Grafana
11.4.0.

## License

Apache License 2.0, see [LICENSE](LICENSE).

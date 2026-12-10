<img src="brand/mark-192.png" alt="Lattice117" width="96" align="right">

# lattice117-verify

**Deterministic time-window feasibility verification.** Checks whether a
schedule is actually feasible — and when it isn't, names the exact stop that
breaks, when the vehicle arrives, when the window shut, and by how much it was
missed.

It does not build schedules. It checks one somebody else built.

> **Can you reproduce our numbers?** One command, thirty seconds, no account:
> `npx lattice117-verify reproduce`. Every digest we publish was produced by
> us, which is a gap only someone else can close — see
> **[REPRODUCE.md](REPRODUCE.md)**. A non-match is the more useful result and we
> want to hear it.

```
  FAIL  0 of 1 routes feasible · 1 violation(s)

  ▸ VAN-01 — stop Bravo-Eng
      arrives           25.0000 minutes   (Q16.16 1638400)
      window shuts      20.0000 minutes   (Q16.16 1310720)
      late by            5.0000 minutes   (Q16.16 327680)

  verdict digest  611eef21de58485fe4727b74f54f4f6a06e1e1bf9567384c989a1e75b5cac085
  re-run this file and the digest is identical, or determinism is broken
```

## Why verification rather than optimisation

Route *construction* is hard and every solver has known limits. Route
*verification* does not: checking a given order against its time windows is an
exact dynamic program.

That distinction is the whole design. This tool is useful regardless of which
planner produced the schedule — OR-Tools, jsprit, VROOM, SAP, or a spreadsheet
— because it never has to be better than them at building. It only has to be
right about whether what they built holds.

**Zero switching cost.** You replace nothing. You check the incumbent's
homework.

## Determinism

No floating point in the evaluation path. Every value is Q16.16 fixed-point
`i32`, so the same input produces a bit-identical result on any machine, on
every run.

The CLI prints a SHA-256 digest over the input and the verdict. Run it twice
and compare: identical, or determinism is broken. You are not asked to trust
the claim — you can check it.

## Air-gapped

The binary opens no sockets. Files in, verdict out. No telemetry, no licence
check, no network of any kind. It runs in an export-controlled or otherwise
disconnected environment because there is nothing in it that wants to phone
home.

## Install

```sh
cargo install lattice117-audit
```

Or build from source:

```sh
git clone https://github.com/KABCTTRHC/lattice117-verify
cd lattice117-verify
cargo build --release
```

## Use

```sh
lattice117-audit --input schedule.json          # human-readable
lattice117-audit --input schedule.json --json   # machine-readable
cat schedule.json | lattice117-audit            # stdin
lattice117-audit --input schedule.json --allow-open-route   # see "Route origin"
```

**Exit codes** — `0` feasible, `1` infeasible, `2` bad input (including a
route that does not start at the depot). Distinct so it
works as a CI gate: check your planner's output on every commit rather than in
a meeting afterwards.

### Input

```json
{
  "schema": "lattice117.audit.v1",
  "time_unit": "minutes",
  "nodes": [
    {"id": "depot",     "ready": 0, "due": 480},
    {"id": "ACME-Ltd",  "ready": 0, "due": 100},
    {"id": "Bravo-Eng", "ready": 0, "due": 100}
  ],
  "distance_matrix": [[0, 10, 20], [10, 0, 15], [20, 15, 0]],
  "routes": [
    {"vehicle": "VAN-01", "stops": ["depot", "ACME-Ltd", "Bravo-Eng", "depot"]}
  ]
}
```

Travel times and time windows share one unit. The tool never assumes what that
unit is — it echoes your `time_unit` label back and reports in it.

### Route origin

Node 0 is the depot, and **every route must start there**. Each route is timed
from its first stop at t = 0, so a route written `["A","B","C"]` instead of
`["depot","A","B","C","depot"]` drops the depot-to-A leg: every arrival comes
out early by that leg and a late schedule can pass. Versions before 28 Sep 2026
did exactly that. Such a route is now a bad-input error (exit `2`) naming the
route and the depot. For a vehicle genuinely already in the field, pass
`--allow-open-route`; the report then says `"route_origin": "open"` and the flag
is folded into the digest, so an open-route verdict never matches a
depot-origin one. Digests of depot-origin schedules are unchanged.

Values outside the Q16.16 representable range (−32,768 to 32,767) are a hard
input error naming the offending field, not a silent wrap. A wrapped value
would produce a confident verdict about a schedule that was never checked.

## Library

```rust
use lattice117_verify::{evaluate_order, Q16_ONE};

match evaluate_order(&route, &distances_q16, node_count, &windows) {
    Ok(final_arrival) => { /* feasible */ }
    Err(v) => println!(
        "stop {} arrives {} but its window shut at {} — late by {}",
        v.node_id, v.arrival_time_q16, v.window_close_q16, v.deficit_q16
    ),
}
```

## For AI agents: lattice117-mcp

`npx -p lattice117-verify lattice117-mcp` (from 0.3.0) is a Model Context
Protocol server over stdio. It gives an agent five read-only tools:
`verify_fleet`, `verify_rota`, `resequence_round`, `optimize_toolpath` and
`self_test`. A plan that does not hold comes back refused with the first stop
or shift that breaks and the exact deficit; the agent repairs it and verifies
again, and a plan counts as certified only when the referee says it holds. It
opens no socket. See `npm/README.md` and `tests/mcp.test.mjs`.
`tests/mcp-cycle/run.sh` checks it as an agent meets it: the packed tarball,
installed into an empty project and driven by the official MCP SDK client
(24 checks, run twice, the second time with the server in a namespace that has
no network), then a raw stdio session. CI runs it on every push; GitHub's
runners do not allow `unshare`, so there the no-network pass is skipped and says
so (the in-process suite still fails any tool that reaches for the network).

`skills/schedule-feasibility-check/` is an agent skill built on the server:
a `SKILL.md` that tells an agent when to call the referee and how to report
what it finds, with set-up lines for each agent and five worked examples.
`tests/skill.test.mjs` keeps it in step with the server, and
`python3 tools/build_skill_zip.py skills/schedule-feasibility-check` packs it
for a skills marketplace. The skill is listed free on Agensi:
**[agensi.io/skills/schedule-feasibility-check](https://agensi.io/skills/schedule-feasibility-check)**.

## Provenance

This verification core is extracted from the Lattice117 engine. **This
repository ships 87 Rust tests and 585 JavaScript checks** — `cargo test --all`
and the twelve `node tests/*.test.mjs` suites, all passing as of 16 October 2026
(the "4 tests" this line used to say was long out of date). 79 of the JavaScript
checks are `lattice117-mcp`'s (`tests/mcp.test.mjs`). The parent engine's
test figure is not something this repository lets you check; read it as our
claim. What this repository does let you check is the
digest: CI pins the verdict digest for `examples/infeasible.json` and fails if
Linux, macOS and Windows disagree.

In the parent engine the extracted core is covered by that suite and has
been validated against the **published
SINTEF Solomon C101 benchmark instance and its published Rochat & Taillard
solution** — third-party data, independently checkable.

Running that real published solution through the checker is what caught the
most useful bug this code has had — **in the checker, not in the benchmark.**
An earlier version conflated legitimate accumulated waiting time with a
due-date violation in the same cost field, so any route with more than about
152 time-units of honest waiting was reported infeasible. The published C101
solution is feasible, and a checker that says otherwise is wrong. That is now
the bar the test enforces: not "the tests pass," but "the known-feasible real
solution validates as feasible."

A false *infeasible* is the failure mode a verification tool is most likely to
have and least likely to notice, because nothing about it looks like a bug —
it looks like diligence. Running real published data against a real published
answer is the only thing that catches it.

Scale figures to 13,509 nodes are recorded in the parent engine's
`testing_results.md` with their verdict digests. Those datasets are not
distributed, so treat them as our measurements rather than something you can
re-run; the C101 fixtures, by contrast, ship with the parent repository.

## Quantum hardware, graded the same way

The parent engine's integer referee also grades answers from quantum
processors. On 9 and 10 December 2026 it graded 37 result files from three
runs on two IBM Heron r2 processors, ibm_marrakesh and ibm_kingston, on the
IBM Quantum Open Plan. For each file it recomputed every energy from the problem's integer
coefficients, checked the optimum by exhaustive search and sealed the verdict
with SHA-256. The seals were identical on Windows and Linux, and an
independent Python checker agreed with every report. The rule is the one this
repository applies to schedules: a quantum chip is one more untrusted
proposer, and the referee decides.

No quantum advantage is claimed: the classical engine solves each of those
problems exactly. IBM did not review or endorse these results. The result
files and that referee live in the parent engine and are not distributed
here, so treat them as our measurements.

## Licence

Dual-licensed: **AGPL-3.0-or-later** (see [LICENSE](LICENSE)) or a
**commercial licence** (see [LICENSE-COMMERCIAL.md](LICENSE-COMMERCIAL.md)) for
organisations that cannot release their source.

Built in Nottingham.

## Project records

| Record | What it holds |
|---|---|
| [`docs/OVERVIEW.md`](docs/OVERVIEW.md) | What this repository is, what is in it, and how it relates to the others |
| [`docs/TRACKING.md`](docs/TRACKING.md) | What has landed, what is in progress and what is next, dated |
| [`docs/TRL-ROADMAP.md`](docs/TRL-ROADMAP.md) | Where each part stands on the TRL scale, and the gate to the next level |
| [`docs/OPEN-ISSUES.md`](docs/OPEN-ISSUES.md) | Known problems and open decisions |

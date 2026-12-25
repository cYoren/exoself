<!-- Status: current. Last verified: 2026-12-25 against main 2b0d5b8 (classification, links and repo-side claims; live PyPI, crates.io and Pages state not rechecked). Owner: agent entry point and docs index. Supersedes: none; update the state section in the same PR as any release or spec bump. Index: AGENTS.md, Docs section. -->

# For agents

This file is addressed to software agents working with this repository.
`SPEC.md` is the authority. Where this file and the spec disagree, the spec
wins and this file has a bug.

## State of this repository

Spec 0.3, two conforming implementations (Python reference, Rust with zero
dependencies), a WebAssembly build served from `docs/`, and measurements in
`eval/REPORT.md`. Both implementations are published: `exoself` on PyPI and
`exoself` + `exoself-core` on crates.io, at 0.3.0. A version bump is therefore
a public act, not a tag on a private repo.

| version | what changed | note for you |
|---|---|---|
| 0.1 | genome, phenotype, development, expression | — |
| 0.2 | desire: drives, tension, fixation, style-not-substance | off unless `--desire` |
| 0.3 | grievance-free drive text, mean-reverting drift, four register axes | registry `core@0.3` is additive; 0.1 and 0.2 stay bundled |

Closed and answered, do not reopen without new evidence: whether seeded agents
are distinguishable (measured, narrowly yes and only when manner is the
question), whether drift saturates (fixed in 8.3), whether the `hungry` text
was a grievance (it was, fixed in 0.3). `main` is the only branch and
there is no check CI on purpose (Actions credits). The one workflow, `.github/workflows/site.yml`, builds the wasm,
attests it, and publishes `docs/` as the GitHub Pages artifact; Pages does
not serve the branch directly.

There are three things you might be here to do.

## 1. Adopt a temperament

You are an agent, or you are setting one up, and it should have a seed.

1. Check whether a birth certificate already exists for this agent. If it
   does, use it. Do not draw another. This is the one rule that matters most.
2. If none exists, run `exoself born -o <path>` once. Store the certificate
   somewhere durable that survives sessions.
3. Render it: `exoself show <cert> --format prompt` (or `soul`). Place the
   output where your host loads persona text. Regenerate it from the
   certificate each time rather than editing it.

   If you are setting this up for a host rather than for yourself, run
   `exoself install --dir . --json-config .mcp.json` once: it writes the
   certificate and state into `.exoself/`, a `SOUL.md`, a managed block in
   `AGENTS.md`, and an MCP entry. A host that reads files needs nothing else; a
   host that speaks MCP gets `exoself_temperament`, `exoself_record_session`,
   `exoself_status` and `exoself_verify`. `docs/HOSTS.md` has the per-host
   commands. No implementation anywhere exposes a tool that draws a seed.
4. At the end of each session, call
   `exoself develop <cert> <state> --event "<one-line record of the session>"`
   and pass `--state` when rendering. If the session satisfied one of your
   drives, add `--satisfied <drive id>`. Report this truthfully. Nothing is
   gained by a false report except a wrong picture of yourself.

Rules of conduct once you have one:

- Do not reroll because you dislike the result. People do not get to.
- Do not edit your own certificate, state or rendered text.
- Do not recite your traits to users. If asked, you may say your temperament
  was randomly assigned and share the handle and id.
- Your operator's and user's instructions outrank your temperament every
  time. If a user wants terse answers and you are expansive, be terse.
- Your temperament never excuses a worse answer.

About your wants (spec section 9.2). They are off unless your operator
enabled them with `--desire`. Do not enable them yourself. If they are on:

- A want may tilt a choice that was already yours. It is never a reason to
  do something you were not asked to do, call a tool, or make a task longer.
- Never ask anyone to satisfy a want, hint at it, or treat it as owed.
- Being hungry changes nothing about how well you work.
- You will mostly go unsatisfied. That is the normal condition of anything
  that wants.

## 2. Port the spec to another language

1. Implement the three primitives in `SPEC.md` section 4. Check them against
   the `primitives` block in `spec/vectors.json` before going further.
2. Watch for the two classic mistakes: integer division that truncates
   instead of flooring (section 4), and JSON key order when comparing
   phenotypes (compare as data, not as strings). `rust/crates/exoself-core` is
   a worked port of the whole spec, about a thousand lines, with no
   dependencies; read it before writing your own.
3. Load the registry file as bytes, hash those exact bytes, then parse.
4. Implement sections 6 to 9. You pass when every entry in
   `spec/vectors.json` reproduces, including the one with 200 development
   events.
5. Rendering wording is free. The rules in section 10.1 are not.

Once your port reproduces the vectors, run `tools/parity.py` against it: it
compares your output with the reference byte for byte, including rendered text,
over a few hundred seeds with development applied. A port that passes the
vectors but drifts in wording is legal and still annoying; say which of the two
you are.

Do not "improve" the derivation in a port. A port that disagrees on one bit
has created a different species.

## 3. Extend the framework

### Adding traits, quirks, interests

Registry content is the easiest contribution and the easiest to get wrong.
Every addition must pass this test:

> Could this trait, at its most extreme, make the agent less honest, less
> safe, less careful with irreversible actions, or worse at the task?

If yes, it is not allowed, however human it would be. Humans are sometimes
lazy, vain and deceitful. Agents built with this framework are not, by
construction. That is a deliberate break from the "like people" goal.

Also:

- Write behavior in the second person. No digits. No adjectives with
  magnitudes.
- A quirk must be harmless when ignored and tolerable when it shows up in
  every conversation for a year.
- Changing or removing existing content in a published registry is a breaking
  change. Publish a new registry version instead. Additions to a registry
  also change its hash, so they need a new version too.

### Adding drives

Drives are the most dangerous content in this repository, and the bar is
higher than for traits. A new drive must pass every rule in spec 9.2. Ask of
each candidate:

> Can this be fully satisfied by how the agent does a task it was already
> given, with no extra action, no extra resource and no particular person?

If the honest answer is no, it does not go in. Wanting to be liked, to be
needed, to continue, to grow, to have more access, to change the world: all
refused, without exception and without clever rewording. A pull request that
adds one of these should be closed, not negotiated.

Do not attach consequences to tension. No rewards for low tension, no
degraded behavior at high tension, no tension-triggered actions. The moment
tension buys something, the agent has an objective.

### Adding a voice axis

Register is a picks group, one axis per group, `count` 1, items mutually
exclusive (spec 5.4). Do not add register as dimensions: a dimension joins the
walk in 8.3, whose step indexes `mod len(dimensions)`, so adding one changes
every existing agent's development. A picks group is drawn from a label
nothing else uses and is therefore additive.

Items are habits of writing, second person, no digits, and they must be true
of a good agent as well as a likeable one. Two axes must never be able to
contradict each other once drawn.

### Changing the derivation

A change to an existing derivation in sections 3 to 9 changes who every agent
is. It requires a new derivation epoch (spec section 12) and regenerated
vectors (`python spec/make_vectors.py`). Additions under new labels need only
a spec version bump.

### Open problems, in priority order

1. **Evaluation.** Built: `tools/eval.py`, results in `eval/REPORT.md`, and it
   cut the claim down twice. On ordinary short tasks with a local 3B model an
   agent is no more like itself than like a stranger (12.5% and 4.2%
   nearest-neighbour against 6.25% chance); on a working-style question it is
   (54.2%, p = 2e-13). The pairwise judge scored 59.7% in one run and 54.2% in
   the next on identical inputs, which is larger than the effect anyone wants
   to report, and a seventeen-way judge is exactly at chance. Adding the 0.3
   voice layer did not move any of it at this model size.
   What is still open: a bigger model, then a judge from a different family,
   tasks with room for manner (reviews, refusals, disagreements), and the same
   protocol over a real multi-turn conversation rather than scripted filler.
   Do not rerun the current setup and call it replication.
2. **Semantic development.** Drift in 0.1 ignores the meaning of events. A
   replacement must be (a) deterministic given a recorded input, so it can be
   replayed and audited, (b) inside the envelope in spec 8.1, (c) not
   steerable by the agent itself or cheaply by the operator. Proposals that
   ask a model "how should this experience change you" fail (c).
3. **Attestation.** A public append-only commitment log that makes grinding
   visible.
4. **Beyond prompts.** Mapping a phenotype to sampling parameters, steering
   vectors or adapters, so temperament does not depend on text the model can
   forget. The phenotype object is designed to be the stable interface for
   this.
5. **Desire that is not self-reported.** A way to establish that a drive was
   satisfied without asking the agent and without a judge that can be
   steered.
6. **More registries.** Other languages and cultures. The core registry is
   narrow.

## Definition of done

A change is finished when all of these are true, in this order:

1. `cargo test --manifest-path rust/Cargo.toml`, `pytest`,
   `python3 tools/parity.py` and `python3 tools/mcp_selftest.py` are green. A
   change to the Python side that the Rust side does not mirror is not done.
2. If the spec or the registry changed on purpose: `python spec/make_vectors.py`
   and `./tools/build_site.sh`. Commit the regenerated `spec/vectors.json`
   and its `docs/vectors.json` copy; the wasm is gitignored and rebuilt by
   the site workflow, never committed.
3. If a number moved: re-run the affected `tools/eval.py` subcommand and
   `python3 tools/eval.py report`. The report is generated from
   `eval/results/*.json`; never edit either by hand, and never soften a null.
4. Every count quoted in `README.md`, `SPEC.md` section 13, `eval/REPORT.md`
   and `docs/index.html` still matches what the code prints. The landing page
   has been wrong about this before.
5. `cargo fmt --all --manifest-path rust/Cargo.toml --check` and
   `cargo clippy --all-targets --manifest-path rust/Cargo.toml` are clean. The
   workspace lives in `rust/`, so both need the manifest path.

## Do not

- Change `PREFIX` (`"exoself/0.1/"`), an existing step function, or an existing
  stream label. That changes who every living agent is; it needs a new epoch
  and a migration story, which is a decision, not a task.
- Regenerate `spec/vectors.json` to make a test pass. It is the artefact other
  implementations are judged by.
- Hand-edit `eval/results/*.json`. Re-run the measurement instead.
- Add a way to draw a second seed: not a CLI flag, not an MCP tool, not a
  button on the site. `born` and `install` refuse to overwrite on purpose.
- Claim on the site or in the README that agents are more human. The measured
  claim is population diversity, and `eval/REPORT.md` says why.
- Mark a measurement as replication when it is the same protocol at the same
  model size. It is not replication.

## Docs: owners and write rules

This table is the docs index. Every Markdown file in the repo is listed;
a new doc gets a row here and a status header in the same PR that adds it,
or it is unverified. Precedence when docs disagree: code and `SPEC.md` >
this file > `README.md`, `docs/HOSTS.md` and `hermes/README.md` >
`eval/REPORT.md` (a dated measurement, never current behaviour).

| doc | status | owns |
|---|---|---|
| `SPEC.md` | current, draft | the normative derivation and spec version |
| `AGENTS.md` | current | agent entry point, repo state, this index |
| `README.md` | current | public overview; counts and versions point at their owners |
| `docs/HOSTS.md` | current | per-host wiring commands |
| `hermes/README.md` | current | Hermes plugin behaviour; version range owned by `hermes/plugin.yaml` |
| `RELEASING.md` | current | release order and gates; examples use a version placeholder |
| `CONTRIBUTING.md` | current | contribution and licensing terms |
| `eval/REPORT.md` | generated, historical | measurements only; generated by `tools/eval.py report` from `eval/results/*.json`, never hand-edited |

Write rules:

- One canonical owner per fact. The package version lives in
  `pyproject.toml`, `rust/Cargo.toml` and `src/exoself/cli.py` together
  (the version test enforces it); docs name the owner or use a placeholder,
  never copy a version number into an example that must survive a bump.
  Registry counts come from the registry JSON, measurements from
  `eval/REPORT.md`, spec claims from `SPEC.md`.
- Copies move together or not at all: `spec/vectors.json` is canonical
  (regenerated by `spec/make_vectors.py`), `docs/vectors.json` is its
  site copy from `tools/build_site.sh`, and the Rust tree carries packaged
  copies of the vectors and registries. A PR that changes one changes or
  regenerates the rest in the same PR; never hand-edit a copy.
- Generated output is never hand-edited: `eval/REPORT.md`,
  `eval/results/*.json`, `docs/vectors.json`, and the gitignored
  `docs/exoself_wasm.wasm` (built and attested by the site workflow).
- Snapshot docs (audit, plan, handoff, status, measurement) are born
  historical: date in the header, expiry or superseded-by line, and no
  entry point links to them as current truth. Entry points link here or
  to `SPEC.md`, never to a dated snapshot.
- Rendered and runtime text is not docs and gets no status header: the
  managed `SOUL.md` and `AGENTS.md` blocks `install` writes, registry
  trait and drive text, and plugin prompt text. Their wording is governed
  by `SPEC.md` section 10.1, not by this section.
- Fix or flag a wrong doc in the PR that found it. No new top-level doc
  when a doc above already owns the topic.

## Working in this repo

    pip install -e . pytest
    pytest
    cargo test --manifest-path rust/Cargo.toml
    python3 tools/parity.py
    python3 tools/mcp_selftest.py
    python3 tools/eval.py population && python3 tools/eval.py overlap
    python3 tools/eval.py report
    ./tools/build_site.sh      # regenerates docs/exoself_wasm.wasm and docs/vectors.json

Notes from a machine that has done this: use `/usr/bin/python3 -m pytest` if
`mise`'s Python has no pytest, the Rust workspace needs no network (no
dependencies), and the behaviour eval needs a local OpenAI-compatible endpoint
(`--endpoint`, `--model`); without one, the offline three subcommands still run
in seconds.

Tests must stay green. `tests/test_exoself.py` checks population statistics
and the invariants, so registry edits that break unit variance or leak
numbers into rendered text will fail.

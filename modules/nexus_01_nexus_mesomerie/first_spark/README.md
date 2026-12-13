# Nexus 0.1 — First Spark

**First Spark** is the original small playable seed of **Nexus 01 — Nexus-Mesomerie**.

It began as the first independently playable Nexus experiment: a compact local terminal experience built to test whether a Nexus could be explored, privately activated, safely shared, and completed without unnecessary data collection.

That small seed remains intact.

Today, First Spark is also the opening Chamber of the larger Nexus 01 experience.

Its original name, **Nexus 0.1 — First Spark**, remains part of that history.

## Where First Spark fits today

First Spark can appear in several contexts.

These are not competing versions of the same thing. Each serves a different purpose.

### 1. As part of a prepared Nexus 01

For most recipients and players, this is the natural way to encounter First Spark.

A prepared Nexus 01 can travel as an independent local artifact. It does not need to remain inside a Git repository, and Git is not required in order to play it.

The **Neutral Nexus Carrier** contains the runtime needed for the current Nexus 01 experience and may travel as a folder or ZIP.

Inside the prepared carrier, start Nexus 01 with:

```bash
./START_HERE.sh
```

Python 3.11 or newer and a Bash-compatible terminal are required.

The purpose of this context is simple:

**play the Nexus as a Nexus.**

The recipient receives an inspectable local artifact, decides how to activate it, enters First Spark through the Nexus, and may continue into the wider structure after First Spark is completed.

This is also the context that makes Nexus 01 suitable for deliberate person-to-person carrying or gifting.

### 2. From the source repository

The same Nexus can also be started directly from its public source tree.

From the repository root:

```bash
python3 modules/nexus_01_nexus_mesomerie/run_nexus.py
```

This is the main source-tree entry point for the full Nexus 01 runtime.

The purpose of this context is different:

**inspect, understand, test, modify, or develop the Nexus while playing it.**

The repository exposes the surrounding source code, tests, documentation, schemas, packaging tools, and other technical structures.

Someone using this path may therefore move freely between the playable surface and the implementation beneath it.

Reading the source can reveal mechanics or solutions. If you prefer to discover First Spark entirely through play, treat source inspection as potentially spoiler-heavy.

For installation and source-tree setup, see:

- [Getting started on Linux](../../../docs/GETTING_STARTED_LINUX.md)
- [Playing a Nexus](../../../docs/PLAYING_A_NEXUS.md)
- [Nexus 01 overview](../README.md)

### 3. As a standalone First Spark

First Spark can still be run independently of the larger Nexus 01 runtime.

From the repository root:

```bash
python3 modules/nexus_01_nexus_mesomerie/first_spark/run_first_spark.py
```

Or, from this directory:

```bash
python3 run_first_spark.py
```

A prepared standalone First Spark package can likewise run from its own local folder.

The purpose of this context is partly practical and partly historical:

**experience or inspect the original small Nexus seed on its own.**

First Spark existed before the Atrium and the wider Resonance architecture. Keeping its standalone boundary makes that original design understandable and preserves a small independently playable artifact.

It is also useful when someone wants to work specifically with First Spark without entering the rest of Nexus 01.

The standalone path may use neutral public demo data or a deliberately prepared private local activation.

Press `Ctrl-C` to interrupt First Spark and return safely to the terminal.

## One Chamber, different contexts

The different start contexts do not turn First Spark into different games.

The same small Chamber can participate in different surrounding structures:

```text
prepared Nexus 01
    |
    v
First Spark
    |
    v
wider Nexus

source repository
    |
    v
First Spark
    +
inspectable implementation

standalone artifact
    |
    v
First Spark
```

This separation is intentional.

A Nexus should be able to travel without requiring its development environment.

Its source should remain available to people who want to inspect or change it.

And a small component should be able to retain its own identity even after becoming part of something larger.

## The small First Spark loop

First Spark is intentionally narrow.

Its basic playable shape can be described without revealing the solution:

```text
arrival -> exploration -> connection -> completion
```

The player explores a small terminal space, discovers its local vocabulary, follows traces, and gradually finds a way through the Chamber.

The experience is compact by design.

First Spark was never intended to contain the whole Nexus. It was built as a small seed from which a larger structure could grow.

## Commands and guidance

You do not need a command reference before playing.

Use `/help` to see what is available in the current space.

If you want a gentle hint, use `/trace`.

If you want the complete solution path, use `/walkthrough`. It warns before revealing the solution.

**Spoiler note:** The expandable command reference below names actions that become available during First Spark and may reveal parts of the Chamber's structure. If you prefer to discover those actions through play, leave it closed.

<details>
<summary>Complete command reference — spoilers</summary>

The exact available commands depend on the current First Spark state.

- `/help` - Show available commands for the current module.
- `/look` - Inspect the current space or follow an available transition.
- `/read <trace-name>` - Read a visible trace.
- `/link spark` - Perform the First Spark linking action when available.
- `/unlock` - Use the unlock action when available.
- `/trace` - Reveal a gentle next hint.
- `/walkthrough` - Show the complete solution path after a spoiler warning.
- `/resonance-node` - Show the optional public-safe resonance node draft when available.
- `/quit` - Leave First Spark.

</details>

The source code itself may reveal further mechanics or solutions and should also be treated as potentially spoiler-heavy.

## Completion and return

Reaching the end of First Spark produces its completion signal.

In standalone play, First Spark can simply remain a completed small artifact. It does not become consumed or invalid after completion.

Its completed state remains something the player may revisit within the experience, including optional public-safe after-play material.

When First Spark is entered through the full Nexus 01 runtime, its own terminal interaction and local game state remain inside the Chamber.

The surrounding Nexus observes only whether First Spark reached its completion signal and uses that result when returning to the Atrium.

For the player-facing continuation after completion, see:

- [What next after First Spark?](WHAT_NEXT.md)

## Local activation

First Spark can use a private local activation file:

```text
modules/nexus_01_nexus_mesomerie/first_spark/activation.local.json
```

A safe public example is included as:

```text
modules/nexus_01_nexus_mesomerie/first_spark/activation.example.json
```

For the standalone local workflow, a helper can create `activation.local.json` from the public example without overwriting an existing local activation:

```bash
python3 modules/nexus_01_nexus_mesomerie/first_spark/create_local_activation.py
```

For details, see:

- [Local Activation Guide](LOCAL_ACTIVATION_GUIDE.md)

A private activation can change the personal context of the experience without changing what belongs to the reusable public First Spark code.

## Public and private

The public First Spark module contains reusable code, public-safe text, neutral demo behavior, example activation data, and documentation.

Private activation material stays local unless someone deliberately chooses to carry it through a private channel.

In particular, real recipient-specific activation data and private gift messages do not belong in the public repository.

First Spark also does not automatically create play logs or publish a record of completion.

Its optional `/resonance-node` command displays a public-safe draft after completion. It does not post the draft or write it to a file.

For the wider Nexus boundary, see:

- [Privacy and local data](../../../docs/PRIVACY_AND_LOCAL_DATA.md)

## The original seed

First Spark began as a small proof that several Nexus principles could work together in one playable artifact.

The early seed established that a Nexus could:

- run locally in a terminal;
- expose a small explorable game space;
- keep its player-facing state simple;
- combine public code with private local activation;
- fall back to safe public demo material;
- complete without automatically saving unnecessary player data;
- remain revisitable after completion;
- offer optional public-safe material that a player may choose to carry onward.

Two early principles still describe First Spark well:

> Completion may create meaning, but it does not need to create files.

and:

> The Nexus is not consumed; it becomes remembered.

The development shorthand was:

> First make the spark run.  
> Then widen the trace.

The trace has widened since then.

First Spark now sits inside a Nexus with an Atrium, a Resonance Chamber, carried Resonance Tokens, return paths, a Resonance Archive, and other structures that did not belong to the original small seed.

But First Spark has deliberately not been rewritten into those later layers.

Its own mechanics remain locally contained, and the larger Nexus connects to it through a small boundary.

That separation preserves both its history and its role as a reusable Chamber.

## Testing

For the complete current Nexus 01 production and integration suite, run from the repository root:

```bash
python3 modules/nexus_01_nexus_mesomerie/run_all_tests.py
```

First Spark also retains its focused flow test:

```bash
python3 modules/nexus_01_nexus_mesomerie/first_spark/tests/test_first_spark_flow.py
```

The focused test covers the First Spark flow and protects parts of its documented player-facing command grammar.

## Read further

For the current Nexus around First Spark:

- [Nexus 01 overview](../README.md)
- [Playing a Nexus](../../../docs/PLAYING_A_NEXUS.md)
- [Getting started on Linux](../../../docs/GETTING_STARTED_LINUX.md)

For First Spark itself:

- [What next after First Spark?](WHAT_NEXT.md)
- [Local Activation Guide](LOCAL_ACTIVATION_GUIDE.md)

For the wider privacy boundary:

- [Privacy and local data](../../../docs/PRIVACY_AND_LOCAL_DATA.md)

---

First Spark was small enough to understand.

The first spark did not have to contain the whole Nexus.

It only had to make the next trace possible.

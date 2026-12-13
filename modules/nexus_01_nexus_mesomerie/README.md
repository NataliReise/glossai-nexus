# Nexus 01 — Nexus-Mesomerie

**Nexus 01 — Nexus-Mesomerie** is the first playable Nexus in the **glossAI Nexus** project.

It is a deliberately compact local terminal experience built from connected Chambers, traces, tools, and carried artifacts.

Nexus 01 is not a large or highly complex game world. It is a complete first Nexus in which the project's central grammar already becomes playable:

```text
enter
explore
discover
respond
carry something further
```

Its structure is designed so that individual components can remain understandable while larger constellations may grow from them.

## Start Nexus 01

From the repository root, run:

```bash
python3 modules/nexus_01_nexus_mesomerie/run_nexus.py
```

This is the main supported source-tree entry point.

A prepared Nexus 01 can also travel and run as an independent local artifact. It does not require Git or the source repository in order to be played.

On a fresh local Nexus, the recipient chooses explicitly how it opens:

```text
1. Activate normally — begin with First Spark
2. Activate with one deliberately selected Resonance Token — answer a carried resonance
q. Cancel without activating
```

Nothing nearby is discovered or substituted automatically.

For installation and first-start instructions, see:

- [Getting started on Linux](../../docs/GETTING_STARTED_LINUX.md)
- [Playing a Nexus](../../docs/PLAYING_A_NEXUS.md)

## The Nexus Atrium

The Atrium is the shared navigation space of Nexus 01.

It does not implement the mechanics of individual Chambers. It keeps track of which paths are available in the current session and delegates each Chamber to its own runtime.

At the Atrium, `/help` shows the paths currently available.

The principal Chamber paths are:

- **First Spark**
- **Resonance**

Which paths are open depends on the local activation and on what has happened during the current Nexus session.

A normal First Spark path begins small. Completing First Spark can open the way back into the larger Nexus structure.

A deliberately selected compatible Resonance Token opens the Nexus as a carried resonance that can be answered.

## First Spark

[First Spark](first_spark/) is the opening Chamber and the smallest complete playable structure inside Nexus 01.

It introduces the basic exploration grammar:

- perceive the current space;
- inspect what is available;
- read traces;
- discover local commands;
- request guidance when wanted;
- act and observe how the Nexus responds.

First Spark remains playable as a coherent small experience of its own, while the full Nexus 01 runtime connects it to the Atrium and the wider resonance path.

## The Resonance Chamber

The Resonance Chamber allows a trace to become part of a deliberate human-mediated exchange.

Depending on how Nexus 01 was opened, a person may begin a resonance or respond to one that has been carried to them.

The exchange remains local and deliberate. The software does not send, discover, retrieve, or transfer contributions automatically.

You do not need to know the complete exchange structure before playing. The Nexus can reveal its available actions through its own interface and guidance.

**Spoiler note:** The expandable section below names the main stages, artifacts, and return structure of the Resonance path. Leave it closed if you prefer to discover that structure through play.

<details>
<summary>Technical Resonance flow — spoilers</summary>

### COMPOSE

In the compose path, a person can shape a small resonance contribution from explicit choices.

A successful confirmed composition can create:

```text
a Resonance Token V2
+
a travelling invitation
+
a matching private Return Workspace
```

The travelling invitation can then be carried deliberately to another person.

The private Return Workspace stays with the originating side.

### ANSWER

A recipient who deliberately opens a compatible Resonance Token V2 can answer the carried contribution.

The answer remains local while it is being created.

Only after explicit confirmation is a Return Artifact written to a chosen local destination.

That artifact can then be carried back manually.

### RETURN

The returned artifact can be placed deliberately into the matching private Return Workspace.

The return-opening path validates the match and creates one persistent local poetic result.

Once created, the saved result is reopened unchanged rather than regenerated on every visit.

The return path does not send, discover, move, or retrieve artifacts automatically.

The detailed result format belongs to the deeper Return Resonance documentation rather than this overview.

### A human-mediated path

The complete resonance exchange is intentionally separated into local steps.

In compact form:

```text
COMPOSE
   |
   v
Resonance Token V2
   |
   | carried deliberately
   v
ANSWER
   |
   v
Return Artifact
   |
   | carried deliberately
   v
private Return Workspace
   |
   v
persistent local result
```

The software prepares and validates artifacts.

People decide whether and how those artifacts travel.

</details>

## Resonance Archive

The Resonance Archive is a local read-only collection of public-safe traces carried by the Nexus.

Its entries can reveal something about Nexus, its world, and the paths that have reached this particular constellation.

As deliberately carried Archive Blocks are added, an individual Nexus may gradually develop a history of its own — a history made from preserved traces rather than records of the people behind them.

The Archive is therefore not a player history or a record of private activity.

It preserves deliberately carried public-safe traces rather than private histories of the people who carried them.

Opening it does not begin a compose or answer cycle.

Nexus 01 also includes local tooling for inspecting compatible Archive Blocks and deliberately coupling a validated public-safe Block to a selected local Nexus.

No Archive Block is discovered or coupled automatically.

Archive Blocks are not meant to travel as an inseparable whole.

The carrying principle is selective: when Archive material is deliberately passed onward, the person carrying it should be able to choose which public-safe Blocks continue with it.

A Nexus may preserve more than it passes on.

What continues is a choice.

## Main technical areas

Nexus 01 is divided into focused implementation areas so that different responsibilities remain inspectable rather than disappearing behind one large runtime.

The detailed component map is available below for readers who want to inspect the implementation.

**Spoiler note:** Some directory and component names reveal technical structures that are not necessary to know before playing.

<details>
<summary>Technical component map — possible spoilers</summary>

```text
run_nexus.py
    canonical Nexus 01 start boundary

atrium/
    Nexus-level navigation and Chamber availability

first_spark/
    First Spark playable Chamber and activation layer

chambers/resonance/
    current Resonance interaction and contribution logic

return_resonance/
    local return-path validation, persistence, and opening logic

packaging/
    Neutral Nexus Carrier, invitations, verification,
    and local Builder tools

resonance_language_library/
    retained resonance-language structures and related tooling

examples/
    fictional public-safe examples and fixtures

tests/ and component test directories
    production and integration checks

run_all_tests.py
    canonical Nexus 01 test runner
```

</details>

## Neutral Nexus Carrier

The current travelling Nexus package is the **Neutral Nexus Carrier**.

It contains the public runtime required to open Nexus 01 but no completed personal activation.

A recipient decides locally whether to:

- begin normally with First Spark;
- use one deliberately selected compatible Resonance Token;
- or cancel without activating.

An optional Token may travel with the carrier as an inert invitation, but its presence alone does not activate or select it.

Private data associated with a carried exchange does not belong inside the travelling carrier.

The current Neutral Nexus Carrier does not automatically export additionally coupled Archive Blocks. Selective carrying of Archive material is a separate concern and should remain an explicit choice rather than an automatic consequence of packaging a Nexus.

For packaging details, see [Nexus 01 Packaging](packaging/README.md).

## Local-first boundaries

Nexus 01 is local-first and human-mediated.

Local activation state, selected Resonance context, private exchange data, and generated local results are not automatically published, uploaded, synchronized, or transmitted.

Public-safe material may be carried deliberately.

Private material may remain private.

For the operational boundary, see [Privacy and local data](../../docs/PRIVACY_AND_LOCAL_DATA.md).

## Testing

The canonical Nexus 01 production and integration suite is run from the repository root:

```bash
python3 modules/nexus_01_nexus_mesomerie/run_all_tests.py
```

The runner collects the explicit production test groups for the Atrium, Resonance Chamber, First Spark, packaging, resonance-language structures, Return Resonance, and Nexus-level integration checks.

For contribution and risk-based verification guidance, see [CONTRIBUTING.md](../../CONTRIBUTING.md).

## Read further

For player-facing orientation:

- [Getting started on Linux](../../docs/GETTING_STARTED_LINUX.md)
- [Playing a Nexus](../../docs/PLAYING_A_NEXUS.md)
- [First Spark](first_spark/README.md)

For technical and operational boundaries:

- [Nexus 01 Packaging](packaging/README.md)
- [Return Resonance](return_resonance/README.md) — deeper technical documentation that may reveal the exchange structure
- [Privacy and local data](../../docs/PRIVACY_AND_LOCAL_DATA.md)

For project principles:

- [Code of Resonance](../../CODE_OF_RESONANCE.md)
- [AI use](../../AI_USE.md)
- [Licensing](../../LICENSING.md)

---

First Spark opens a path.

A response can become a trace.

A trace can be carried.

What happens next remains a human choice.

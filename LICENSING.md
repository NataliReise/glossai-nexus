# Licensing

Nexus 01 uses two main licensing layers.

The goal is simple:

> The meaning may remain open. The permissions should not.

This file is the canonical guide to which project materials are licensed under the MIT License and which are licensed under Creative Commons Attribution 4.0 International (CC BY 4.0).

## 1. Software and technical artifacts — MIT

Unless a file or section is explicitly identified otherwise, the MIT License applies to software and implementation-oriented technical artifacts, including:

- Python source code;
- test code;
- builders, verifiers, validators, and command-line tools;
- packaging and runtime helpers;
- machine-oriented configuration;
- technical templates;
- formal technical contracts and schemas;
- technical test and protocol fixtures whose primary purpose is implementation or verification.

The canonical MIT license text is:

- [LICENSE](LICENSE)

Python files remain MIT-licensed as whole files even when they contain player-facing or narrative strings.

For this public edition, licensing boundaries are deliberately drawn at file boundaries rather than attempting to assign a different license to individual string literals inside source files.

## 2. Authored prose and standalone creative content — CC BY 4.0

Creative Commons Attribution 4.0 International applies to authored prose and standalone creative or narrative material in the public edition, unless a file is explicitly identified otherwise.

This includes, in particular:

- the root `README.md`;
- `TRACE.md` and `TRACE.de.md`;
- `AI_USE.md`;
- `CODE_OF_RESONANCE.md`;
- public prose documentation under `docs/`;
- public prose README and guidance files inside Nexus 01;
- standalone Resonance Archive content;
- standalone Resonance Language Library content;
- standalone creative result or reference fixtures identified below.

Creative Commons provides the [full CC BY 4.0 license text](https://creativecommons.org/licenses/by/4.0/legalcode.en) and a [plain-language summary](https://creativecommons.org/licenses/by/4.0/).

CC BY 4.0 allows sharing and adaptation, including commercial reuse, subject to its terms. In particular, attribution, a license reference, and an indication of changes are required where applicable.

## 3. Formal technical documents remain MIT

Some Markdown files are primarily interoperability or implementation contracts rather than authored project prose.

These remain MIT-licensed even though their file format is Markdown.

Examples include:

- formal contracts under `modules/nexus_01_nexus_mesomerie/contracts/`;
- the current Resonance Token schema;
- the current Resonance Language Library schema;
- other files explicitly identified as formal technical specifications.

The distinction is based on function, not filename extension.

## 4. Standalone data files

Standalone data is licensed according to what the file principally contains.

### MIT

Structured technical examples, protocol fixtures, templates, manifests, and configuration-like data remain MIT when their primary purpose is implementation, compatibility, demonstration, or testing.

Examples in this edition include:

```text
modules/nexus_01_nexus_mesomerie/examples/resonance_return_demo/resonance_return.demo.json
modules/nexus_01_nexus_mesomerie/examples/resonance_return_demo/return_slots.template.json
modules/nexus_01_nexus_mesomerie/examples/return_artifact.demo.txt
modules/nexus_01_nexus_mesomerie/examples/return_artifact.quiet_garden.demo.txt
modules/nexus_01_nexus_mesomerie/examples/return_artifact.unknown_slot.demo.txt
modules/nexus_01_nexus_mesomerie/examples/return_slot.demo.json
```

### CC BY 4.0

Standalone files whose substantial content is creative, poetic, narrative, or lore-oriented are licensed under CC BY 4.0.

This includes:

```text
modules/nexus_01_nexus_mesomerie/chambers/resonance/archive_blocks/builtin/n01-resonance-archive-origin/content/*.json
modules/nexus_01_nexus_mesomerie/resonance_language_library/v0_1/*.json
modules/nexus_01_nexus_mesomerie/examples/return_resonance_result.demo.md
modules/nexus_01_nexus_mesomerie/resonance_language_library/tests/fixtures/resonance_artifact_cases.json
```

The fact that a creative reference file is also used by a test does not by itself turn its creative content into software.

## 5. A practical rule for mixed files

For this edition:

```text
software file with embedded narrative strings
-> MIT for the whole file

standalone narrative or creative content file
-> CC BY 4.0

formal technical contract / schema
-> MIT
```

This keeps reuse understandable without creating line-by-line licensing inside individual files.

A future edition may move more player-facing text out of source code and into standalone content files. That is not required for this edition.

## 6. Private player content is not automatically open-licensed

The repository licenses do **not** automatically apply to private or local material created, entered, received, or carried by players.

This includes, for example:

- private activation messages;
- personal names or relationship context;
- local activation files;
- private Return Workspaces;
- local Return Slots containing situated data;
- private Return Artifacts;
- local Return Results;
- other user-created or user-supplied material that has not been intentionally submitted for public inclusion.

Running the software on private material does not grant the project a general right to publish or relicense that material.

A person who later chooses to submit material publicly must have the rights necessary to do so and accepts the licensing rules of the target area.

## 7. Contributions: inbound = outbound

Contributions are published under the license that applies to the part of the project they modify.

In practical terms:

```text
code / technical artifact contribution
-> MIT

authored prose / lore / creative content contribution
-> CC BY 4.0
```

A mixed contribution should make its licensing clear before merge.

Please only contribute material that you have the right to share under the license that applies to that part of the project.

No Contributor License Agreement is required for the current public edition.

See [CONTRIBUTING.md](CONTRIBUTING.md) for the contribution workflow.

## 8. Attribution for CC BY content

A practical attribution form is:

```text
Nexus / glossAI content by Natali Reise
Licensed under CC BY 4.0
Source: https://github.com/NataliReise/glossai-nexus
```

When reusing an adapted version, also indicate that changes were made.

Equivalent reasonable attribution formats are welcome where the medium requires a different presentation.

## 9. Third-party material and exceptions

Third-party material, if added later, may use different terms.

Any such material must be identified clearly enough that its license is not confused with the default Nexus licensing described here.

Where an explicit per-file notice conflicts with this general guide, the explicit notice controls for that file.

## 10. Public edition history and copyright

The public Git history of this repository begins with a curated public edition.

That history is not intended to imply that every included file was first created at the public root commit, nor does a new Git history by itself create or transfer copyright ownership.

Licensing applies to the material included in the public edition according to the rights held and the terms stated here.

---

If you are unsure which license applies to a particular file, open an Issue or Discussion before reusing it in a way that depends on the distinction.

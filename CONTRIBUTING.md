# Contributing to Nexus

Nexus is open to careful contributions.

You can report problems, suggest improvements, explore alternative implementations, improve documentation, or propose changes to the software and its public content.

The project values contributions that keep the system understandable, inspectable, and safe to work with.

> Technical clarity comes before mystery.

## Before you start

For a concrete bug, broken behavior, or clearly actionable problem, open an **Issue**.

For questions, ideas, interpretation, early proposals, or broader discussion, use **GitHub Discussions**.

If you are unsure whether something belongs in an Issue or a Discussion, starting with a Discussion is fine.

## Making a change

The normal contribution path is:

1. fork the repository;
2. create a branch for your change;
3. make a focused change;
4. test or verify what you changed;
5. open a Pull Request explaining what changed and why.

Small, reviewable changes are preferred over large unrelated bundles.

A Pull Request should make it reasonably clear:

- what problem or goal it addresses;
- which parts of Nexus it changes;
- how the change was checked;
- whether it affects player-facing behavior, local data, licensing, or compatibility.

## Testing and verification

Use verification that matches the risk of the change.

For code or behavior changes, run the relevant focused tests first.

The canonical full Nexus 01 test suite can be run from the repository root with:

```bash
python3 modules/nexus_01_nexus_mesomerie/run_all_tests.py
```

Not every change requires the complete technical suite.

For prose-only documentation changes with no known test, path, packaging, or runtime coupling, verify the changed document and relevant links instead.

Changes that affect runtime behavior, technical contracts, packaging, paths used by the software, or test-bound documentation should receive the corresponding technical checks.

When opening a Pull Request, describe the checks you actually performed.

## Player-facing documentation

Player-facing documentation should be written for **real entry paths**, not only for the ideal reading order.

A reader may arrive through the root README, but may also land directly on a document through a search result, a shared link, repository browsing, or a filename that looks relevant. Do not assume that another player-facing document has already been read.

Before finalizing a player-facing document, ask:

1. **How might someone arrive here?**
2. **What are they likely to know already?**
3. **Which project-specific terms could be unclear without prior context?**
4. **What is the shortest safe action path for each likely reader role?**

Give enough local context to make the document understandable as a direct entry point, without repeating the entire project introduction.

Terms such as a private activation, gift message, Resonance Token, Atrium, or other Nexus-specific concepts should either be briefly explained on first use or linked to an appropriate orientation document when their meaning is not obvious from the page itself.

### Progressive disclosure

When one document can serve both new players and technically interested readers, prefer two clear layers:

1. **Orientation and practical path** — explain what the document is for, whether the reader needs it, and the shortest safe path to the next action. This layer should be understandable without technical background and sufficient for the ordinary player task.
2. **Optional technical depth** — explain file locations, formats, validation, Git behavior, tests, schemas, implementation details, or other deeper context for readers who want or need it.

Keep both layers in one document by default.

Split them into separate documents only when the technical layer makes the practical path harder to find, harder to understand, or unnecessarily intimidating.

The first layer must remain technically accurate and usable on its own. The technical layer may explain or expand it, but should not quietly correct or contradict it.

A useful player-facing sequence is:

> **What is this? → Is this for me? → What do I do? → How does it work?**

And a useful first-screen test is:

> **The first screen should be enough to know what to do next.**

This rule is especially important for documentation that directly affects entering, activating, carrying, or playing a Nexus.

## Privacy and local data

Do not commit or submit private player data.

This includes private activation data, private messages, personal context, local Return Workspaces, Return Slots, Return Artifacts, local Return Results, credentials, access tokens, private keys, or other material that was not intended for public inclusion.

Public-safe material is not automatically public merely because it can safely be shared.

See [Privacy and local data](docs/PRIVACY_AND_LOCAL_DATA.md) for the current boundaries.

## Licensing and rights

Contributions are published under the license that applies to the part of the project they modify.

In practical terms:

```text
code / technical artifact
-> MIT

authored prose / lore / creative content
-> CC BY 4.0
```

This is the project's inbound = outbound rule.

Only submit material that you have the necessary rights to contribute under the applicable license.

For mixed contributions or unusual cases, see [LICENSING.md](LICENSING.md) or ask before submitting.

No Contributor License Agreement is required for the current public edition.

## AI-assisted contributions

AI assistance is allowed, but it is not required.

Contributors remain responsible for what they submit. AI-generated material should be reviewed rather than treated as authority, and substantial AI use should not be deliberately concealed where it matters for review, trust, licensing, attribution, security, or interpretation.

See [AI_USE.md](AI_USE.md) for the project's current AI policy and production context.

## Keep the system readable

Nexus may be playful, ambiguous, and open to interpretation.

Its technical behavior should not be.

Do not introduce deliberate obscurity into code, documentation, data handling, or technical contracts merely to preserve mystery.

Prefer:

- clear code;
- explicit boundaries;
- understandable data flows;
- focused changes;
- inspectable behavior;
- uncertainty stated as uncertainty.

Player-facing mystery belongs in the experience, not in hidden technical behavior.

For the broader project principles, see [CODE_OF_RESONANCE.md](CODE_OF_RESONANCE.md) and [Speaking code](docs/SPEAKING_CODE.md).

## Public edition context

This repository contains a curated public edition of Nexus 01.

Its public Git history begins with that edition and is not presented as the complete historical development record of Nexus.

Contributions should work with the current public project rather than depend on private development history, internal planning material, or unpublished provenance documents.

The public repository should remain sufficient to understand, run, inspect, test, and extend Nexus.

---

Questions are welcome.

Careful changes are welcome.

New traces are welcome too — as long as the technical path remains visible.

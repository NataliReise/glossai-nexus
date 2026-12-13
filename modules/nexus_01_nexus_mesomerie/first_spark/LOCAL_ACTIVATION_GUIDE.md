# Local Activation Guide

A **local activation** lets First Spark carry a private recipient alias and private message without putting that material into the public repository.

If you arrived here through a direct link, a search result, or by browsing the repository, this short introduction is enough to orient you:

- **Nexus 01** is a local, terminal-based playable Nexus.
- **First Spark** is its opening experience and can also run on its own.
- A **gift activation** is simply a personalized local version of that experience.
- The **private message** is a message chosen for the recipient. In First Spark, it remains locked until the spark has been completed.
- The private activation stays local unless someone deliberately copies or sends it elsewhere.

> The module may be public.  
> The activation remains private.

---

# Layer 1 — Find your path

You do not need to understand the technical activation system just to play.

Choose the situation that matches you.

## I received a prepared Nexus or First Spark gift

Normally, you do **not** need to edit an activation file.

Follow the start instructions that came with the prepared Nexus or gift.

If you received a prepared Nexus 01, its private activation may already be present.

Do not change `activation.local.json` just to begin playing.

## I want to play Nexus 01 from the public repository

From the repository root, start Nexus 01 with:

```bash
python3 modules/nexus_01_nexus_mesomerie/run_nexus.py
```

If no local activation exists yet, Nexus 01 asks how this local Nexus should open and creates the required local activation state only after your explicit choice.

You do not need to create or edit JSON files before playing.

For a broader first-time introduction, see [Getting Started on Linux](../../../docs/GETTING_STARTED_LINUX.md).

## I want to prepare a personal standalone First Spark

This is the main case where you may want to create `activation.local.json` yourself.

You only need three steps:

1. create the local activation file,
2. edit the recipient alias and private message,
3. start First Spark directly.

### 1. Create the local activation file

From the repository root:

```bash
python3 modules/nexus_01_nexus_mesomerie/first_spark/create_local_activation.py
```

The helper creates:

```text
modules/nexus_01_nexus_mesomerie/first_spark/activation.local.json
```

It refuses to overwrite an existing local activation file.

### 2. Edit the private values

Open `activation.local.json` with any text editor.

For a normal First Spark gift, keep:

```json
"profile_id": "first-spark"
```

Then replace the placeholder recipient alias and private message with the values you want to use.

Example:

```json
{
  "profile_id": "first-spark",
  "recipient_alias": "recipient_name",
  "activation_purpose": "gift",
  "private_message": "A private local message."
}
```

The alias is the name or label shown locally for the recipient.

The private message is the text that First Spark reveals only after the spark has been completed.

Keep both private if they contain personal or gift-specific information.

### 3. Start First Spark

From the repository root:

```bash
python3 modules/nexus_01_nexus_mesomerie/first_spark/run_first_spark.py
```

With a valid private activation present, the recipient alias appears during startup. The private message remains locked until First Spark is completed.

If you do not create `activation.local.json`, standalone First Spark still runs with its public fallback activation.

For more context about First Spark itself, see the [First Spark README](README.md).

## I only want to understand how activation works

You can skip the practical steps above and continue with **Layer 2 — Optional technical details**.

That section explains:

- where activation files live,
- what `profile_id` means,
- how Nexus 01 handles activation,
- how Git treats the local file,
- and how to run the focused First Spark test.

## If something goes wrong

If the activation file contains invalid JSON or an unsupported activation profile, First Spark stops with a readable activation error and points you back to the public example file.

The public example is:

```text
modules/nexus_01_nexus_mesomerie/first_spark/activation.example.json
```

Fix the local file and start again.

## Privacy reminder

`activation.local.json` is private local data.

Do not publish it just because the surrounding module is public.

Git ignore rules help prevent accidental commits, but they are not encryption and do not make a private file safe to publish or send.

For the wider boundary, see [Privacy and Local Data](../../../docs/PRIVACY_AND_LOCAL_DATA.md).

---

# Layer 2 — Optional technical details

You do not need this section just to play Nexus 01 or to prepare a normal private First Spark activation.

Read on if you want to understand the activation structure, Git behavior, Nexus 01 activation flow, or testing.

## Public module and private activation

The public repository may contain reusable code, public documentation, safe examples, and tests.

It should not contain real private activation material such as:

- recipient-specific names or aliases that you do not want to publish,
- private gift messages,
- contact details,
- secrets or access data,
- private return material.

The local activation file lives at:

```text
modules/nexus_01_nexus_mesomerie/first_spark/activation.local.json
```

The public example file lives at:

```text
modules/nexus_01_nexus_mesomerie/first_spark/activation.example.json
```

The repository's Git rules ignore `activation.local.json`.

## Why `profile_id` matters

A normal First Spark activation uses:

```json
"profile_id": "first-spark"
```

Do not manually change the profile to:

```json
"profile_id": "return-resonance"
```

The `return-resonance` path depends on additional Resonance Token context that is created and validated by the Nexus 01 activation flow.

For that path, start Nexus 01 normally and make the corresponding explicit activation choice there.

## How Nexus 01 handles activation

The canonical Nexus 01 start command is:

```bash
python3 modules/nexus_01_nexus_mesomerie/run_nexus.py
```

If no local activation exists, Nexus 01 offers an explicit choice:

- normal activation beginning with First Spark,
- activation with one deliberately selected Resonance Token,
- or cancellation without activation.

A Resonance Token is not discovered, substituted, uploaded, or selected automatically.

If `activation.local.json` already exists, Nexus 01 reads the existing local activation state instead of replacing it.

## Check that Git ignores the local file

Inside a Git checkout, you can inspect the ignore rule directly:

```bash
git check-ignore -v modules/nexus_01_nexus_mesomerie/first_spark/activation.local.json
```

You can also inspect ignored files with:

```bash
git status --ignored modules/nexus_01_nexus_mesomerie/first_spark/activation.local.json
```

The local activation should be ignored, not staged for commit.

Before publishing, copying, or packaging files, still inspect what you are actually sharing. An ignored file can still be copied or sent manually.

## Focused First Spark test

The focused flow test is:

```bash
PYTHONDONTWRITEBYTECODE=1 python3 modules/nexus_01_nexus_mesomerie/first_spark/tests/test_first_spark_flow.py
```

Expected final line:

```text
First Spark flow tests passed.
```

The focused test does not require your private activation content to be published.

## If you paste a shell command into First Spark

First Spark accepts its own slash-command grammar.

Use:

```text
/help
```

to show the available commands.

Use:

```text
/quit
```

to leave First Spark and return to your shell.

A shell command pasted into the Nexus prompt may simply be treated as an unknown First Spark command.

## Keep the boundary deliberate

A local activation is useful precisely because it separates a reusable public module from a private encounter.

Keep the public code public-safe.

Keep private activation material private.

Share either one only when you deliberately mean to.

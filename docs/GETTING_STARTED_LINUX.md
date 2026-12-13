# Getting started on Linux

This guide shows the shortest supported path for running **Nexus 01** from a local Linux terminal.

You do not need to understand the code before you begin.

## What you need

You need:

- a Linux system;
- a terminal;
- Git;
- Python 3;
- an internet connection to clone the repository.

After cloning, the normal Nexus experience runs locally.

## 1. Open a terminal

On many Linux desktops, you can open a terminal with:

```text
Ctrl + Alt + T
```

You can also search for `Terminal` in your application menu.

## 2. Check Git and Python

Run:

```bash
git --version
python3 --version
```

If both commands show version information, you can continue.

If either command is missing, install it with your Linux distribution's package manager.

On Debian, Ubuntu, Linux Mint, or related systems, this is usually:

```bash
sudo apt update
sudo apt install git python3
```

## 3. Clone Nexus

Choose a folder where you want to keep the project.

For example:

```bash
cd ~
```

Then clone the public repository:

```bash
git clone https://github.com/NataliReise/glossai-nexus.git
```

Enter the repository:

```bash
cd glossai-nexus
```

## 4. Start Nexus 01

From the repository root, run:

```bash
python3 modules/nexus_01_nexus_mesomerie/run_nexus.py
```

This is the main supported entry point for Nexus 01.

## 5. Choose how the Nexus opens

If this local Nexus has not been activated before, it will ask how you want to open it.

The normal choices are:

```text
1. Activate normally — begin with First Spark
2. Activate with one deliberately selected Resonance Token — answer a carried resonance
q. Cancel without activating
```

If you are simply exploring the public edition, choose:

```text
1
```

This begins the normal First Spark path.

Choose the Resonance Token path only when you already have a compatible Token V2 that you deliberately want to use.

Nexus does not automatically discover nearby Tokens or silently substitute one.

Cancelling does not create an activation state.

## 6. Enter the experience

After activation, Nexus opens into its local terminal experience.

You can follow the prompts from there.

If you would like a spoiler-light explanation of how to interact with Nexus, see [Playing a Nexus](PLAYING_A_NEXUS.md).

## Leaving Nexus

Use the exit or quit option offered by the current part of the experience.

You can also interrupt a terminal program with:

```text
Ctrl + C
```

If a command is interrupted during startup, Nexus cancels rather than silently switching to another activation path.

## Local data

Nexus is local-first.

Activation state, private messages, Resonance context, Return material, and other local data should not be committed or published unless you deliberately intend to share material that is safe to share.

For the full boundary between public and local material, see [Privacy and local data](PRIVACY_AND_LOCAL_DATA.md).

## For contributors

If you are changing code rather than simply playing, see [CONTRIBUTING.md](../CONTRIBUTING.md).

That document describes the current testing and verification approach.

## If something does not work

First check that:

- you are inside the `glossai-nexus` repository;
- you are running the command from the repository root;
- `python3 --version` works;
- the path `modules/nexus_01_nexus_mesomerie/run_nexus.py` exists.

For questions or support, you can use the project's GitHub Discussions area.

When asking for help, describe what you tried and what happened.

Do not post private activation data, private messages, Resonance Tokens, Return Artifacts, credentials, or screenshots that reveal private content.

---

You do not need to understand the whole system before entering it.

Start locally.

Follow the first trace.

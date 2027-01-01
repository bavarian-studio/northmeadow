<p align="center">
  <a href="https://northmeadow.ai">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset=".github/assets/northmeadow-banner-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset=".github/assets/northmeadow-banner-light.svg">
      <img src=".github/assets/northmeadow-banner-light.svg" alt="Northmeadow — Northmeadow is the agent brain and the knowledge base of the company: provider-independent, with human access, securely protected." width="840">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://northmeadow.ai">Website</a> ·
  <a href="SECURITY.md">Security</a> ·
  <a href="https://github.com/bavarian-studio/northmeadow/issues/new?template=bug.yml">Report a bug</a> ·
  <a href="https://github.com/bavarian-studio/northmeadow/issues/new?template=feature.yml">Request a feature</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Status-Alpha-C6A25B?style=flat&amp;labelColor=120F1B" alt="Status: Alpha">
  <a href="https://northmeadow.ai"><img src="https://img.shields.io/badge/Website-northmeadow.ai-8A6D2A?style=flat&amp;labelColor=120F1B" alt="Website: northmeadow.ai"></a>
  <img src="https://img.shields.io/badge/Runs%20on-your%20computer-8A6D2A?style=flat&amp;labelColor=120F1B" alt="Runs on: your computer">
</p>

## One place for what your agents and people know

What your agents work out and what your people bring in lives in one place.
Agents from different providers work with the same knowledge: today Claude Code and Codex. On a Mac, they can only read.
In the alpha, your notes are stored encrypted on your own computer.

A mandate is the unit of work: a client, a project, a case.

- **Brain.** One state of knowledge per mandate that every agent reads and writes. New knowledge reaches everyone it concerns.
- **Confidential.** Each mandate is sealed. The keys stay with the people and agents entitled to them; we cannot read your notes.
- **Checkable.** Every access to Northmeadow is in the audit, a hash chain your company checks itself with the open-source verifier.

**The original wins.** People and agents work in the same original notes, rather than a pre-extracted summary. [Read the MemoryTax study](https://arxiv.org/html/2610.29823).

## Try it on your own machine

**Current version: 0.4.1**, released on 1 January 2027. New: choose Read or Read & write when you allow an agent, pause agents, and see the PDFs of a mandate. [What changed](https://github.com/bavarian-studio/northmeadow/releases/tag/v0.4.1)

**[Install with your AI](https://northmeadow.ai/setup)**: copy the prompt from that page into Claude Code, Codex or another AI, and it guides you step by step.

Or type this line in a terminal (Linux, macOS, or WSL2 on Windows):

```
curl -fsSL https://northmeadow.ai/install | bash
```

Using the alpha? [Get one mail when the Beta starts.](mailto:hello@northmeadow.ai?subject=Beta%20list%20-%20README) Everyone on the list gets 15 minutes of personal setup help.

Northmeadow is in alpha: unfinished test software, on a computer that only you use. Questions? See the [Help](https://northmeadow.ai/help/).

The **Family Version is coming soon**: a shared, protected place for the family's knowledge.

This repository holds releases, user documentation and feedback. The application's code is not in this repository.

## Verify a download

Every release is signed. Before you run anything, check the signature against this key fingerprint; it is published here and on [northmeadow.ai](https://northmeadow.ai), so you can compare two places:

```
SHA256:CzC/Gd6E6tP6tVgKku77rfAxMwoSonPekhBGGUz/W8s
```

The release notes give the exact commands. Questions and ideas: [Discussions](https://github.com/bavarian-studio/northmeadow/discussions).

## Getting the next version

When a newer alpha comes out, you install it the same way as this one, and it keeps what is already here: your notes, your mandates, your PINs and your printed recovery key keep working. If a future version ever cannot take over something from this one, its release notes will say so before you install it, and will tell you how to save a readable copy of your notes first (in Settings, choose "Save a readable copy of everything"). Do not delete the folder `.northmeadow-alpha` in your home folder: that is where Northmeadow keeps your sealed notes and keys.

## Help shape it

[Report a bug](https://github.com/bavarian-studio/northmeadow/issues/new?template=bug.yml),
[request a feature](https://github.com/bavarian-studio/northmeadow/issues/new?template=feature.yml),
or [ask a question](https://github.com/bavarian-studio/northmeadow/issues/new?template=question.yml).
For bugs, include your version, operating system, steps, and expected and actual results.

Forms add a type and **needs-triage**. Area and platform choices help sort reports;
we review them, ask for missing information and set priority. [See the labels](https://github.com/bavarian-studio/northmeadow/labels).

**Keep customer data private.** Do not include customer data, note contents, names,
screenshots of mandates, passwords, recovery keys or tokens. Use invented examples.

## Security

Report vulnerabilities through [private vulnerability reporting](https://github.com/bavarian-studio/northmeadow/security/advisories/new), never a public issue.
[SECURITY.md](SECURITY.md) explains what helps us investigate and how we respond.

Sealed means note contents are encrypted; it does not hide the access metadata recorded by the service.

---

<p align="center">
  © 2026 Bavarian Studio · <a href="https://northmeadow.ai">northmeadow.ai</a> ·
  <a href="https://northmeadow.ai/imprint/">Imprint</a> ·
  <a href="https://northmeadow.ai/privacy/">Privacy</a>
</p>

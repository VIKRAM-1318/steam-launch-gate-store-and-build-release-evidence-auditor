# Steam Launch Gate — Store and Build Release Evidence Auditor

> **One-line description:** A pre-launch evidence audit that reconciles Steam store claims, assets, depots, packages, and gameplay tests before Valve review or public launch.

## The problem it solves

A Steam launch fails quietly when the store page, the build, and the tests disagree — a feature claimed on the store page that is not in the build, a depot or package misconfigured, or a gameplay test never recorded. Finding that out during Valve review or after launch is expensive.

This repo is the public companion to the Agensi skill of the same name. It explains the audit, shows what a release-evidence pack looks like, and gives you a worked example output you can inspect before you use the skill. It does not contain the paid skill itself.

## Who it is for

- Indie game developers and small studios launching on Steam
- Producers and QA leads responsible for a release gate before Valve review
- Anyone who needs a single, checkable record that store, build, and tests agree

## What you get

Via the Agensi skill, you get a guided, instruction-based workflow that:

- Reconciles Steam store claims against what is actually in the build
- Checks assets, depots, and packages for consistency
- Records gameplay test evidence against the release checklist
- Produces a release verdict: go, go with conditions, or no-go — with the evidence behind it

**Format:** a structured release-evidence audit (reconciliation tables, checklist, and a go / no-go verdict) produced by working through the Agensi skill with your own store and build information.

## Worked sample output — example only

The example below is illustrative, with a fictional game and figures. It shows the shape of an output, not a real customer result.

```text
EXAMPLE — Steam Launch Gate verdict (illustrative)

Game: Example Quest (fictional indie title)
Store claims checked: 8 | Build checks: 6 | Gameplay tests: 5

Matched:  15 checks
Mismatch:  2 checks — "Co-op mode" claimed on store, not in build;
           one depot missing a language pack
Blocked:   1 check — final gameplay test not yet recorded

Verdict: NO-GO until the two mismatches are fixed and the test is recorded.
```

See the full worked example in [`examples/sample-output.md`](examples/sample-output.md).

## How to use it via Agensi

1. Open the skill: https://agensi.io/skills/steam-launch-gate-store-and-build-release-evidence-auditor
2. Price: **$29** (one-time, on Agensi)
3. Follow the skill's workflow with your own Steam store, depot/package, and test information.
4. Use this repo's example output as a reference for what a completed audit looks like.

## Project structure

```text
.
├── README.md
├── LICENSE
├── .gitignore
├── SKILL.md
├── CHANGELOG.md
└── examples/
    └── sample-output.md
```

## Links

- GitHub: https://github.com/VIKRAM-1318
- LinkedIn: https://www.linkedin.com/in/vikram1318
- Agensi creator page: https://www.agensi.io/creators/agensi-io-creators-vikram-r
- Agensi skill: https://agensi.io/skills/steam-launch-gate-store-and-build-release-evidence-auditor

## Author

**Vikram R** — Data Analyst & AI Tools Builder. Creator on Agensi since Nov 2026.

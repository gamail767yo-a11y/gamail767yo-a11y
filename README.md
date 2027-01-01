# 18 open-source tools for debugging software

Does the local dev server belong to the Git checkout you’re testing? Why is a Compose variable empty? Did a browser tool really press the button? Why does the same 3D scene look different in two viewers? Pick the question that matches yours. Many demos open in a browser without installing anything; the local CLI previews have their own quickstarts and stated platform limits.

**For developers:** [Three checks before calling an AI-assisted change successful](guides/developer-evidence-workflows.md). Reproduce listener identity, Compose variable provenance, and paired evaluation coverage with stable releases.

**Practical guide:** [Six cheap checks before you trust a creative export](guides/visual-delivery-checklist.md). Learn which evidence to capture and how to reproduce a controlled example before accepting a visual revision.

**Quick local recipes:** [Pick a problem: seven quick local evidence recipes](guides/choose-your-evidence.md). Try one pinned fixture, compare its expected result, and see what remains unverified.

## Featured: reliable AI agents & 3D assets

Three new open-source local previews focused on reproducible evidence, not claims of success.

| The problem | Try the project | See an actual example |
| --- | --- | --- |
| One approval stalls an overnight coding-agent queue | **[DAWN Orchestrator](https://github.com/gamail767yo-a11y/dawn-orchestrator)** — plan independent work and park approvals; offline control-plane preview, no live agent execution. | [Local fixture walkthrough](https://github.com/gamail767yo-a11y/dawn-orchestrator/blob/main/media/dawn-walkthrough.mp4) |
| A hook exits with code 0, but did the signal reach its intended route? | **[Hook Signal Contract](https://github.com/gamail767yo-a11y/hook-signal-contract)** — compare sanitized captured output with a modeled route; actual agent delivery remains unknown. | [Example diagnostic](https://github.com/gamail767yo-a11y/hook-signal-contract/blob/main/examples/selected-output/warning-report.html) |
| A GLB looks unchanged, yet its authored origin has moved | **[Geometry Acceptance Contract](https://github.com/gamail767yo-a11y/geometry-acceptance-contract)** — compare two supported static GLB revisions against a pinned contract; unsupported evidence is held, never silently accepted. | [Moved-origin failure report](https://github.com/gamail767yo-a11y/geometry-acceptance-contract/blob/main/examples/user-pair-demo/moved-origin-report.html) |

These are independent previews with specific scope limits. Each README includes a reproducible quickstart and the current verification boundaries.

## Six places to start

**Agents and evaluations**
- **[Agent Preflight](https://github.com/gamail767yo-a11y/agent-preflight)** checks one local Linux listener's working-directory evidence against the intended Git checkout. A match does not prove what the server actually serves. [Demo](https://gamail767yo-a11y.github.io/agent-preflight/) · [Stable Linux v0.2.1](https://github.com/gamail767yo-a11y/agent-preflight/releases/tag/v0.2.1)
- **[Skill Pair Ledger](https://github.com/gamail767yo-a11y/skill-pair-ledger)** compares the same recorded trials with a skill on and off, so gains and regressions don’t disappear into one average. [Demo](https://gamail767yo-a11y.github.io/skill-pair-ledger/) · [Latest stable release](https://github.com/gamail767yo-a11y/skill-pair-ledger/releases/latest)

**Configuration and Git**
- **[Compose Env Trace](https://github.com/gamail767yo-a11y/compose-env-trace)** finds the file and line that made a Docker Compose variable empty without printing its value. [Demo](https://gamail767yo-a11y.github.io/compose-env-trace/) · [Latest stable release](https://github.com/gamail767yo-a11y/compose-env-trace/releases/latest)
- **[Git Disk Detective](https://github.com/gamail767yo-a11y/git-disk-detective)** shows where a local repo uses space and when branches share the same history. It measures; it doesn’t delete. [Demo](https://gamail767yo-a11y.github.io/git-disk-detective/)
- **[RuleDiff](https://github.com/gamail767yo-a11y/rulediff)** compares the repository instructions a selected directory would inherit at two Git revisions. [Example comparison](https://gamail767yo-a11y.github.io/rulediff/)

**3D rendering**
- **[Splat Passport](https://github.com/gamail767yo-a11y/splat-passport)** compares one Gaussian splat in Spark and PlayCanvas with the same camera. [See both renders](https://gamail767yo-a11y.github.io/splat-passport/)

## Five more tools

| If you need to… | Try |
| --- | --- |
| Compare a WebMCP tool with the matching UI click (in the sample shop only one action adds an item) | [Agent Mirror](https://github.com/gamail767yo-a11y/agent-mirror) · [See the mismatch](https://gamail767yo-a11y.github.io/agent-mirror/) |
| Spot repeated tool results in a recorded agent run without sharing the raw text | [Repeat Receipt](https://github.com/gamail767yo-a11y/repeat-receipt) · [Demo](https://gamail767yo-a11y.github.io/repeat-receipt/) |
| See which pixels differ between a Remotion preview and export at selected frames | [Remotion Frame Parity](https://github.com/gamail767yo-a11y/remotion-frame-parity) · [Demo](https://gamail767yo-a11y.github.io/remotion-frame-parity/) |
| Compare animated titles in several writing systems on one timeline | [Polytitle Timeline](https://github.com/gamail767yo-a11y/polytitle-timeline) · [Demo](https://gamail767yo-a11y.github.io/polytitle-timeline/) |
| See how much of a render a saved sensor log actually covers | [RenderReceipt](https://github.com/gamail767yo-a11y/renderreceipt) · [Demo](https://gamail767yo-a11y.github.io/renderreceipt/) |

## Four more local evidence tools

| If you need to… | Try | Recorded example |
| --- | --- | --- |
| See how much memory a trusted Linux command actually uses | [Workspace Governor](https://github.com/gamail767yo-a11y/workspace-governor) — sampled RSS/CPU for a direct child; advisory threshold, not enforcement. | [Job profile](https://github.com/gamail767yo-a11y/workspace-governor/blob/main/examples/job-profile-1mib.html) |
| Check whether selected local artifacts changed after review | [Review Capsule](https://github.com/gamail767yo-a11y/review-capsule) — pinned SHA-256 receipts and same-length change detection; no upload. | [Comparison report](https://github.com/gamail767yo-a11y/review-capsule/blob/main/examples/local-review/comparison/review.html) |
| Catch UI changes outside an explicitly allowed region | [Design Contract](https://github.com/gamail767yo-a11y/design-contract) — compare local before/after PNGs with a pixel-scope gate. | [Allowed-change report](https://github.com/gamail767yo-a11y/design-contract/blob/main/examples/user-pair-allowed/review.html) |
| Find omissions in a selected GitHub comment export | [Research Coverage Gate](https://github.com/gamail767yo-a11y/research-coverage-gate) — reconcile selected export counts; live coverage remains unknown. | [Partial-export report](https://github.com/gamail767yo-a11y/research-coverage-gate/blob/main/examples/export-audit/partial-report.html) |

Download the HTML examples and open them locally to see the full reports.

Repository links open the current source. For a versioned download, use the project’s **Releases** page and check its supported platforms.

**Tried a tool?** A small reproducible example, a bug report or feedback about the workflow is welcome. Open an issue on the relevant repository; please redact private data.

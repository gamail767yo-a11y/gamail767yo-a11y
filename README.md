# Small tools for debugging software

Does the local dev server belong to the Git checkout you’re testing? Why is a Compose variable empty? Did a browser tool really press the button? Why does the same 3D scene look different in two viewers? Pick the question that matches yours. The demos open in a browser without installing anything.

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

Repository links open the current source. For a versioned download, use the project’s **Releases** page and check its supported platforms.

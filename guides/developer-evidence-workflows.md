# Three checks before calling an AI-assisted change successful

The server responded. CI found an environment variable. The benchmark reported wins. All three can be technically true and still leave the central question unanswered.

Here are three small, reproducible exercises for a developer reviewing an AI-assisted change. Each uses dummy data or a disposable Git fixture and an explicitly versioned open-source release. The tools are optional; the design of the checks is the important part.

Disclosure: these are projects maintained by this GitHub account. AI assistance helped prepare and check this guide. The three stable Linux exercises were run against the published, checksum-verified artifacts. This is not a comparison of real models, a report of actual customer incidents, or a measurement of savings.

## 1. Before browser QA: identify the checkout behind the port

A browser preview could use the correct numeric port but the wrong Git worktree. IPv4 and IPv6 loopback endpoints can coexist at the same numeric port. A useful test records the exact endpoint as well as the intended checkout.

**Try the controlled fixture.** Use Linux x86-64 with Git, Python 3, accessible procfs and IPv6 loopback. In a new empty directory, download `agent-preflight-linux-x86_64.tar.gz` and `agent-preflight-linux-x86_64.tar.gz.sha256` from the [Agent Preflight v0.2.1 release](https://github.com/gamail767yo-a11y/agent-preflight/releases/tag/v0.2.1). Verify the archive before extraction. The source checkout is for the versioned fixture scripts, not a second installed binary.

```sh
sha256sum -c agent-preflight-linux-x86_64.tar.gz.sha256 &&
tar -xzf agent-preflight-linux-x86_64.tar.gz &&
./agent-preflight --version &&
git clone --branch v0.2.1 --depth 1 https://github.com/gamail767yo-a11y/agent-preflight.git preflight-source &&
cd preflight-source &&
python3 scripts/demo-address.py ../agent-preflight
```

Expected version: `0.2.1`. In the verified run, two real child processes listened on the same numeric ephemeral port, one at `127.0.0.1` and one at `::1`. Each had a different linked worktree as its process working directory; both were created for this experiment.

| Intended checkout | IPv4 loopback | IPv6 loopback |
| --- | --- | --- |
| A | match (exit 0) | different (exit 1) |
| B | different (exit 1) | match (exit 0) |

The [fixture script](https://github.com/gamail767yo-a11y/agent-preflight/blob/v0.2.1/scripts/demo-address.py) asserts these four outcomes and cleans up its own listeners. An uncertain CLI result (exit 2) is not a match, and the fixture will fail rather than record the expected four outcomes. The port changes between runs.

**What this establishes:** process working-directory evidence for a selected listener. What it does not establish: served files, document root, loaded build, browser route or deployed commit. No browser navigation or HTTP request was made by this experiment. To verify a rendered application, check an independent known marker or route in the intended build as a separate test.

Stable v0.2.1 is Linux x86-64. The project's Mac/Windows previews have different, restricted evidence boundaries. Do not use a Linux match as evidence on those platforms. [Requirements and limits](https://github.com/gamail767yo-a11y/agent-preflight#60-second-quickstart-linux).

## 2. Before deployment: trace which configuration assignment wins

The presence of `DB_HOST` in a service env file is not proof that the rendered Compose service has a nonempty value. An explicit higher-priority assignment may resolve to an empty string.

Consider the dummy Compose file bundled with this release:

```yaml
services:
  web:
    image: busybox:1.36
    env_file: service.env
    environment:
      DB_HOST: ${DB_HOST}
```

Here `service.env` supplies `DB_HOST=demo-database`. The interpolation file `project.env` deliberately omits DB_HOST; `project-present.env` supplies `DB_HOST=demo-host`. The Compose input used to interpolate a placeholder is not necessarily the file that sets a container environment. If the shell and interpolation file omit DB_HOST, Compose warns and substitutes an empty string. The explicit service `environment` assignment takes precedence over the service's env file, even if it is empty.

See the official [Compose environment precedence](https://docs.docker.com/compose/how-tos/environment-variables/envvars-precedence), [env_file and environment instructions](https://docs.docker.com/reference/compose-file/container-spec/#env_file), and [interpolation reference](https://docs.docker.com/reference/compose-file/interpolation/).

**Try the release fixture.** In a separate new empty directory, download `compose-env-trace-0.3.1-linux-x86_64.tar.gz` and `SHA256SUMS` from [Compose Env Trace v0.3.1](https://github.com/gamail767yo-a11y/compose-env-trace/releases/tag/v0.3.1). This release provides a Linux x86-64 binary; it does not require a Docker daemon for these local traces.

```sh
sha256sum -c SHA256SUMS &&
tar -xzf compose-env-trace-0.3.1-linux-x86_64.tar.gz &&
cd compose-env-trace-0.3.1-linux-x86_64 &&
./compose-env-trace --version &&
cd examples/empty-override &&
env -u DB_HOST ../../compose-env-trace web DB_HOST --env-file project.env &&
env -u DB_HOST ../../compose-env-trace web DB_HOST --env-file project-present.env
```

Expected version: `0.3.1`. The actual output was:

| Explicit interpolation input (both runs unset the shell variable) | Resolved state | Selected service assignment | Shadowed assignment |
| --- | --- | --- | --- |
| DB_HOST omitted | empty | compose.yaml:6 | service.env:1 (nonempty) |
| DB_HOST supplied | nonempty | compose.yaml:6 | service.env:1 (nonempty) |

The winning YAML location is the same in both cases. Its interpolation input changes, which changes the service state.

An explicit expectation turns this into a check rather than a screenshot:

```sh
env -u DB_HOST ../../compose-env-trace web DB_HOST --env-file project-present.env --expect nonempty
echo "exit=$?"    # 0

env -u DB_HOST ../../compose-env-trace web DB_HOST --env-file project.env --expect nonempty || { code=$?; printf 'exit=%s\n' "$code"; }
# Expected exit=1: the requirement was not met.
```

These exit statuses were reproduced using the published executable. If the manifest itself must reject a missing or empty variable, Compose supports `${DB_HOST:?DB_HOST must be set}`. That is the simplest prevention for this example.

If Docker Compose is installed, use its own [config command](https://docs.docker.com/reference/cli/docker/compose/config/) to compare the dummy rendered model without starting containers:

```sh
env -u DB_HOST docker compose --env-file project.env config
env -u DB_HOST docker compose --env-file project-present.env config
```

The release CI links tests of Compose parity; the two Docker commands above were not executed in this review environment. Do not use config output from real secrets in public reports. Compose Env Trace hides variable values but names and paths may remain sensitive. Its supported local scope excludes image ENV, runtime overrides, implicit overlay discovery, include, extends and unsupported YAML reset/replacement forms. Use full Compose rendering and application integration tests for overall correctness.

## 3. Before claiming a skill improved outcomes: check the missing cases

A report showing two wins and one loss can sound encouraging. But outcomes from unmatched or noncomparable cases may be excluded from that headline.

**Try the synthetic coverage exercise.** In a third new empty directory, download these three files from [Skill Pair Ledger v0.2.2](https://github.com/gamail767yo-a11y/skill-pair-ledger/releases/tag/v0.2.2): `skill_pair_ledger-0.2.2-py3-none-any.whl`, `skill_pair_ledger-0.2.2.tar.gz`, and `SHA256SUMS`. Use Python 3.11+ with venv and pip; the following shell paths are for POSIX. No model, API key or registry connection is required for this example. The installation and both runs were verified in a fresh Python 3.12 virtual environment.

```sh
sha256sum -c SHA256SUMS &&
python3 -m venv .venv &&
.venv/bin/python -m pip install --no-index --no-deps ./skill_pair_ledger-0.2.2-py3-none-any.whl &&
.venv/bin/skill-pair-ledger --version &&
.venv/bin/skill-pair-ledger demo --fixture mixed &&
( code=0; .venv/bin/skill-pair-ledger demo --fixture mixed --min-coverage 95 || code=$?; printf 'exit=%s\n' "$code"; test "$code" = 1 )
# Expected exit=1: only 5/10 cases were comparable.
```

Expected version: `0.2.2`. The invented fixture reported:

- 10 distinct case IDs across the two conditions, 8 present on both sides, 5 comparable outcome pairs.
- Among the 5 comparable pairs: candidate wins 2, ties 2, baseline wins 1.
- The other 5: one unavailable outcome, one criteria mismatch, one different test-total pair, one baseline-only case and one candidate-only case.
- The default valid report exits 0. With a minimum 95% coverage requirement the report remains the same, but exits 1.

These are invented outcomes, not observations of actual model performance. A matched-pair count and coverage gate do not establish statistical significance, cause, genuine skill usage, generalization or billing. Choose a justified coverage threshold **before** collecting the results. Freeze planned IDs, grading criteria, role assignments and repeat identifiers independently. Keep unavailable outcomes as missing evidence rather than silently converting them to wins or losses. The project also has a [planned coverage audit](https://github.com/gamail767yo-a11y/skill-pair-ledger/blob/v0.2.2/docs/benchmark-audit.md) for explicitly recorded benchmark slots.

## Put the three checks together

| Before declaring success | Ask for | Still test separately |
| --- | --- | --- |
| Browser QA | Exact endpoint and intended worktree evidence | An expected served build or route |
| Deployment configuration | Selected value state and its provenance | Full configuration and application runtime |
| Agent evaluation | Comparable pairs and separately planned coverage | Repeated, controlled trials and interpretation |

These checks help separate a genuine observation from a broader claim. None is a replacement for your integration tests, security review, or judgment. If an unexpected result occurs, first shrink it to a disposable fixture, record the exact version, commands, expected and actual exit statuses, and share only non-sensitive necessary evidence. Do not upload raw agent transcripts, secret-bearing configuration, private paths or customer data.

A useful next experiment: make just one controlled variable change in each synthetic fixture. Predict which conclusion must change and which must stay unknown. If the report gives a different result, that is an actionable reproduction, not a reason to claim that every other test has passed.

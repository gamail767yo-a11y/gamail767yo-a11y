# Pick a problem: seven quick local evidence recipes

Choose **one** check matching the problem you have. Run its small, invented fixture before trusting the tool with your own inputs. Each fixture run was repeated on the pinned public source below using Linux and Python 3.12. The checks take seconds after setup; download and installation time varies. These are independent development previews, not an integrated runtime or stable production releases.

AI assistance helped prepare and verify this guide. The projects are maintained by this account.

## Start in the right place

Use Python 3.12+ and a fresh checkout. Only Design Contract needs a third-party Python package for the exercise below (pinned Pillow). No provider credential, paid model session or external service is involved in the fixture runs.

Each project link opens the exact source revision. You can download that source from GitHub, or clone its repository and select the linked commit. For example, for DAWN:

```sh
git clone https://github.com/gamail767yo-a11y/dawn-orchestrator.git &&
cd dawn-orchestrator &&
git checkout --detach 032b617c1e005b40a425f441163dd6075115c5d7
```

For another recipe, use its repository name and the full commit from its source link. Run commands from the selected repository's root. Output directories below must be new. Read the scope document before using real data.

## 1. One approval stalls every task — DAWN

[Source](https://github.com/gamail767yo-a11y/dawn-orchestrator/tree/032b617c1e005b40a425f441163dd6075115c5d7) · [Scope](https://github.com/gamail767yo-a11y/dawn-orchestrator/blob/032b617c1e005b40a425f441163dd6075115c5d7/docs/plan-preview.md) · [Recorded result](https://github.com/gamail767yo-a11y/dawn-orchestrator/blob/032b617c1e005b40a425f441163dd6075115c5d7/examples/planning/review-pending.json)

```sh
python3 -B -m dawn.plan_preview inspect examples/planning/plan.json
python3 -B -m dawn.plan_preview inspect examples/planning/plan.json --scenario hypothetical-review-cleared
```

**Observe:** with a review pending, docs and tests are projected (6/7 estimated units); clearing it hypothetically admits approval, docs and integration (7/7) and holds the independent tests under the same cap. Both forecasts exit 0; provider calls, actual approvals and executed tasks are zero.

**Boundary:** this is estimated planning, not background agent execution, quota prediction or an authorization.

## 2. A completed hook gives the wrong kind of feedback — Hook Signal Contract

[Source](https://github.com/gamail767yo-a11y/hook-signal-contract/tree/b5e473d4b75fe28a55c95301d5f237b997453610) · [Scope](https://github.com/gamail767yo-a11y/hook-signal-contract/blob/b5e473d4b75fe28a55c95301d5f237b997453610/docs/selected-output-v03.md) · [Recorded result](https://github.com/gamail767yo-a11y/hook-signal-contract/blob/b5e473d4b75fe28a55c95301d5f237b997453610/examples/selected-output/warning-report.json)

```sh
python3 -B -m hook_signal_gate inspect-output \
  --stdout examples/selected-output/warning.stdout \
  --stderr examples/selected-output/empty.stderr \
  --event PostToolUse --mode sync --exit-code 0 \
  --sanitized --complete --expect model_context
```

**Observe:** modeled `user_warning`; expected context route false; actual delivery unknown. Exit 0 means the report was generated, not that delivery succeeded.

**Boundary:** caller-selected sanitized streams and a conditional documentation model, not live hook execution, telemetry or proof of model comprehension. Even hashes and byte counts can be sensitive.

## 3. Before increasing parallelism, measure one job — Workspace Governor

[Source](https://github.com/gamail767yo-a11y/workspace-governor/tree/28140f82d1a82b4cd3a5b19b4b53499f31ae01a3) · [Scope](https://github.com/gamail767yo-a11y/workspace-governor/blob/28140f82d1a82b4cd3a5b19b4b53499f31ae01a3/docs/JOB-PROFILE.md) · [Recorded result](https://github.com/gamail767yo-a11y/workspace-governor/blob/28140f82d1a82b4cd3a5b19b4b53499f31ae01a3/examples/job-profile-1mib.json)

```sh
python3 -B -m governor profile-job --trusted-local-job --budget-mib 1 \
  -- "$(command -v python3)" examples/profile_job_example.py
```

**Observe:** the harmless included direct child exits normally. The run observed an RSS sample over the deliberately tiny 1 MiB threshold; counts and sample values vary with the host.

**Boundary:** Linux only; direct-child sampled RSS/CPU, not descendant or machine-wide accounting, unique physical memory, enforced cap, isolation, or retry controller. Never substitute an untrusted program.

## 4. A revised file has the same size — Review Capsule

[Source](https://github.com/gamail767yo-a11y/review-capsule/tree/13a70f6a7da57f6bdc8e3702822f32aaa10cac7c) · [Scope](https://github.com/gamail767yo-a11y/review-capsule/blob/13a70f6a7da57f6bdc8e3702822f32aaa10cac7c/docs/LOCAL-REVIEW.md) · [Recorded result](https://github.com/gamail767yo-a11y/review-capsule/blob/13a70f6a7da57f6bdc8e3702822f32aaa10cac7c/examples/local-review/comparison/report.json)

```sh
python3 -B -m capsule.local_review snapshot \
  --root examples/local-review/initial \
  --file render-summary.txt --file checklist.txt --output review-baseline
```

Copy the printed `current_receipt_sha256` to a separately trusted note. For this invented example only, derive it from the just-recorded baseline:

```sh
PIN=$(sha256sum review-baseline/receipt.json | cut -d' ' -f1)
python3 -B -m capsule.local_review recheck \
  --root examples/local-review/revised \
  --file render-summary.txt --file checklist.txt \
  --receipt review-baseline/receipt.json --expected-sha256 "$PIN" \
  --output review-comparison
```

**Observe:** expected exit 1, CHANGED. Slot one is 28→28 bytes but its content hash differs; slot two stays unchanged at 23 bytes. Open the local comparison report.

**Boundary:** POSIX local selected ordinary file bytes, not file semantics, authorship, trustworthy approval, malware safety or data transfer. A separately retained SHA-256 may suffice for a single file.

## 5. A small UI edit changes pixels outside its intended rectangle — Design Contract

[Source](https://github.com/gamail767yo-a11y/design-contract/tree/ef3c473514079b5d9287901e9ac5d1237ad3730f) · [Scope](https://github.com/gamail767yo-a11y/design-contract/blob/ef3c473514079b5d9287901e9ac5d1237ad3730f/docs/user-screenshot-check.md) · [Recorded result](https://github.com/gamail767yo-a11y/design-contract/blob/ef3c473514079b5d9287901e9ac5d1237ad3730f/examples/user-pair-allowed/report.json)

Set up an isolated environment with the pinned decoder. Verification used the already installed pinned Pillow 13.0.0; package download time depends on your connection:

```sh
python3 -m venv .venv &&
.venv/bin/python -m pip install -r requirements-visual.txt
```

```sh
.venv/bin/python -B -m design_contract.check \
  --before evidence/northwind-fixture/base-desktop-rest.png \
  --after evidence/northwind-fixture/approved-cta-desktop-rest.png \
  --allow 222,312,260,49 --require-change --output local-review
```

**Observe:** exit 0, PASS, 1,392 changed pixels and zero protected changes. Omit the allowed rectangle with a fresh output path to deliberately protect the whole screenshot.

**Boundary:** same-size supported static PNGs and declared physical pixel regions; no site capture, semantic design or accessibility certification. Default HTML embeds screenshots; keep it private for real inputs or use the documented summary-only mode.

## 6. A page of comments got copied, but did it cover the expected total? — Research Coverage Gate

[Source](https://github.com/gamail767yo-a11y/research-coverage-gate/tree/ff5a391e5260c66ba51eafb4f5fead52dfde587c) · [Scope](https://github.com/gamail767yo-a11y/research-coverage-gate/blob/ff5a391e5260c66ba51eafb4f5fead52dfde587c/docs/EXPORT-AUDIT.md) · [Recorded result](https://github.com/gamail767yo-a11y/research-coverage-gate/blob/ff5a391e5260c66ba51eafb4f5fead52dfde587c/examples/export-audit/partial-report.json)

```sh
python3 -B examples/export-audit/demo.py
python3 -B examples/export-audit/demo.py --complete
```

**Observe:** 50 selected of 74 reported → PARTIAL_EXPORT (gap 24 if source counts are stable); two selected pages totaling 74 → RECONCILED_EXPORT. Both demo scripts produce reports normally. Live coverage stays UNKNOWN in both.

**Boundary:** explicitly selected body-only GitHub issue/PR conversation comment exports; not live pagination, review-thread coverage, authenticated source or a scraper. Matching counts does not prove coverage.

## 7. A 3D model keeps its size but its authored origin changes — Geometry Acceptance Contract

[Source](https://github.com/gamail767yo-a11y/geometry-acceptance-contract/tree/a7df2c757c7675495348b2e1db5444154f130aae) · [Scope](https://github.com/gamail767yo-a11y/geometry-acceptance-contract/blob/a7df2c757c7675495348b2e1db5444154f130aae/docs/user-pair-quickstart.md) · [Recorded result](https://github.com/gamail767yo-a11y/geometry-acceptance-contract/blob/a7df2c757c7675495348b2e1db5444154f130aae/examples/user-pair-demo/moved-origin-report.json)

```sh
D=examples/user-pair-demo
python3 -B -m geometry_gate.user_pair compare --baseline "$D/baseline.glb" \
  --candidate "$D/moved-origin.glb" \
  --contract "$D/moved-origin-contract.json" \
  --contract-sha256 7033f65c70c4b10d0ee9ed086bd2f04b87ade6dd6381dcbb03979600feec211c \
  --format text
```

**Observe:** expected exit 1, 18 PASS / 6 FAIL / 0 HOLD. Dimensions 1 × 2 × 3 m and eligible signed-derived volume 1 m³ agree; transforms, authored origins and mesh identity do not.

**Boundary:** geometry-only supported static indexed GLB, not general textured/animated Blender exports, engineering certification, physical solid-volume measurement or approval of assets. The pinned original synthetic contract is not permission to accept any real model.

---

After one recipe, decide what you still cannot conclude. If you uncover a genuine discrepancy, report the exact version, command, expected versus actual result and a minimal invented reproduction to that project's issue tracker. Never publish raw transcripts, secret-bearing logs, private screenshots or customer file paths.

More established Linux release exercises: [three checks before declaring an AI-assisted change successful](developer-evidence-workflows.md). For creative workflows: [six checks before trusting a creative export](visual-delivery-checklist.md).

# Six cheap checks before you trust a creative export

Open-source developer notes from Said Dev Labs, prepared with AI coding-agent assistance. These are independent checks, not an integrated production pipeline. You can use any of them without the others. The numerical examples below are from the project's public original fixtures, not third-party customer work or hardware benchmarks.

A scene can look right and still have the wrong origin. A translated title can look broken even though its timing JSON parses. A successful render can conceal unexpected pixels. Before accepting an edit, choose the evidence that would falsify your expectation.

## 1. Check the geometry before you diagnose the renderer

When a revision should preserve physical shape, first check a consistent asset coordinate system, world extents, topology and authored origin. Run the [Khronos glTF Validator](https://github.com/KhronosGroup/glTF-Validator) for file validity; a valid file does not imply that it matches your intended baseline. A visual thumbnail alone will miss a compensated transform.

[Geometry Acceptance Contract](https://github.com/gamail767yo-a11y/geometry-acceptance-contract) adds a narrowly scoped local before/after geometry check. The current v0.3.0rc1 source accepts explicitly selected, geometry-only static indexed GLB pairs (not typical textured/animated exports). In an original tetrahedron example, the altered authored origin retains dimensions of 1 × 2 × 3 m and volume of 1 m³, yet fails six checks. A metadata-only revision passes all 24. It cannot certify a model for manufacturing or replace format validation.

Choose your own supported input paths in that project's source checkout, with Python 3.12+:

```sh
python -m geometry_gate.user_pair inspect --glb before.glb
python -m geometry_gate.user_pair plan-preservation --baseline before.glb --candidate after.glb > pair-contract.json
```

Read the contract before approving the chosen preservation expectations. The pin binds only the declared bytes, not the authenticity of an approval:

```sh
PIN=$(python -c 'import hashlib; print(hashlib.sha256(open("pair-contract.json","rb").read()).hexdigest())')
python -m geometry_gate.user_pair compare --baseline before.glb --candidate after.glb \
  --contract pair-contract.json --contract-sha256 "$PIN" --format text
```

Read `0 = PASS`, `1 = FAIL`, `2 = HOLD` in this command's scope. HOLD includes unsupported observations; it is not acceptance.

## 2. If a Gaussian splat is blank, test the framing first

A scene that appears empty may have a misleading camera fit. Inspect PLY properties, overall coordinate bounds and count before deciding whether to alter it. Compare two renderers with the same image dimensions and camera; keep their versions and graphics backend with the captures.

[Splat Passport](https://github.com/gamail767yo-a11y/splat-passport) performs this experiment for a supported static binary little-endian DC-only Gaussian PLY subset. It does not cover arbitrary point clouds, SPZ, SOG or RAD. In its [original 262-point outlier experiment](https://github.com/gamail767yo-a11y/splat-passport/blob/main/docs/field-note.md), both renderers produce near-uniform images from the full bounds; changing only the camera fit makes the subject visible (34,359 and 30,978 non-background pixels for Spark and PlayCanvas). Those values only demonstrate visibility in the software WebGL2 scene.

From that repository after Node 22+, `npm ci`, `npm run build` and its documented `npm run browser:install`:

```sh
node dist/src/cli.js compare examples/orbital-garden-outlier.ply --out outlier-full --software
node dist/src/cli.js compare examples/orbital-garden-outlier.ply --out outlier-trimmed --software --trim-frame-percent 1
```

No splat is removed. Compare the [full](https://github.com/gamail767yo-a11y/splat-passport/blob/main/evidence/outlier-full/report.json) and [trimmed](https://github.com/gamail767yo-a11y/splat-passport/blob/main/evidence/outlier-trimmed/report.json) reports. Choose a fresh output directory for each run. Do not treat a visible image as proof of renderer equivalence or GPU performance. Software rendering is used intentionally here, not as a substitute for an untested Mac or phone. The `--view` presets and newer diagnostic wording depend on checkout/release version.

## 3. Set localized timing without splitting a written character in the wrong place

A title editor needs to distinguish a grapheme from an animation beat. Japanese copy may not contain whitespace group markers; Arabic letter joining depends on surrounding text. [Remotion's Arabic text guide](https://github.com/remotion-dev/skills/blob/main/skills/remotion-best-practices/remotion-markup/arabic-text.md) explains the separate issues of direction and joining. [GSAP's split Arabic helper](https://gsap.com/docs/v3/HelperFunctions/helpers/splitArabicText/) offers another approach when a per-letter effect is really necessary.

[Polytitle Timeline](https://github.com/gamail767yo-a11y/polytitle-timeline) deliberately keeps manual timing separate from glyph shaping. Try the public offline editor from its README, load its sample title, use manual grouping for Japanese and an intact browser-shaped RTL run for Arabic. Align the motion on a shared timeline, review the sampled frames and export validated timing JSON. Its example has four Japanese manual groups without inserting spaces. It is a planning/editor tool, not a translation service or video exporter.

If you later use a Remotion composition, adapt the title and timing data yourself. There is no asserted native JSON handoff between these projects. Verify target fonts, language direction, line breaks and real animation output, particularly after importing localized text.

## 4. Catch a preview/export disagreement on the frames that matter

Capture beginning, text reveal, transition and end frames with the same dimensions and props. Keep a difference-area gate separate from a strict channel-level gate if subtle changes matter. Frame selection and environment matter; passing selected samples does not establish all-frame correctness.

[Remotion Frame Parity](https://github.com/gamail767yo-a11y/remotion-frame-parity) compares selected Player and still-export frames or, in the current development source, accepts a pair of already captured PNGs. Its bundled synthetic capture has a change in a 16 × 12 patch. The default changed-area gate sees zero Pixelmatch differences, while a separate exact comparison records 192 different pixels and maximum channel delta 3. Adding a channel ceiling of 2 changes the gate result to a failure. This is a controlled example, not a reproduction of a user's real-render bug.

From the current source checkout, with the documented setup complete:

```sh
node scripts/compare-pair.mjs proof/subtle-strict/8-preview.png proof/subtle-strict/8-export.png --out ./pair-info
node scripts/compare-pair.mjs proof/subtle-strict/8-preview.png proof/subtle-strict/8-export.png --out ./pair-strict --max-channel-delta 2
```

The first exits 0 and the second exits 1. This local pair command does not establish the renderer identities or capture frame number, and is not included in the older published v0.3.0 archive. See the README for the selected-frame manifest path. In particular, this does not certify cloud, Safari or whole-video parity.

## 5. Check whether an intended UI edit changed protected regions

Choose the same viewport, device scale, focus/interaction state, theme and rendering context for before/after screenshots. Lock the baseline first. Define allowed pixel rectangles before changing anything; use coordinates in physical pixels, not CSS coordinates. Pixel-level acceptance is one test, not the same as semantic, accessibility or user approval.

[Design Contract](https://github.com/gamail767yo-a11y/design-contract) now works on an explicitly selected pair of supported local PNGs. Its published original button fixture has 1,392 altered pixels within the allowed rectangle; all protected pixels remain identical. In a different keyboard-focus fixture, the rest screenshot doesn't change, but the focus screenshot reveals 1,988 protected pixel changes.

From its repository with Python 3.12+ and the documented Pillow setup:

```sh
python -m design_contract.check \
  --before evidence/northwind-fixture/base-desktop-rest.png \
  --after evidence/northwind-fixture/approved-cta-desktop-rest.png \
  --allow 222,312,260,49 --require-change --output local-review
```

Open the local HTML report. For real captures, repeat the relevant interaction states and viewports independently. The CLI accepts identical-size bounded supported PNGs and does not launch a browser or infer what an interface means. Do not share the default HTML report when screenshots contain private content; use `--summary-only` only after reviewing what remains in report JSON.

## 6. Compare render runs using measurement coverage, not just seconds

If two render jobs differ in time, use the same workload, machine, software, settings and monitoring source. Record actual start/end times in the same clock as the sampled data. Treat unavailable sensor values as unknown; do not replace them with zero or connect arbitrarily long gaps. A device-wide sensor reading is not per-process power or wall electricity.

[RenderReceipt](https://github.com/gamail767yo-a11y/renderreceipt) analyzes a saved NDJSON/CSV capture and does not start rendering, collect sensors or alter fan/thermal controls. A synthetic two-second fixture contains 40 joules of covered GPU-sensor energy (0.0111 Wh, 100% time coverage). When an explicit data-quality policy excludes two at-or-below-10°C observations, the temperature becomes unknown while that energy remains unchanged. The cutoff is not a hardware threshold and the example is invented data.

From the project with Swift 6+:

```sh
swift run render-receipt fixtures/temperature-sentinel.ndjson --gpu-temp-floor-c 10
```

For actual local monitoring, its documented `--format macmon-pipe` importer targets macmon 0.12.3 exports and requires recorded epoch-millisecond render boundaries. Check collector version and missing-value semantics. Only compare energy when coverage is comparable. Do not infer safety from a sample maximum or a successful report.

## What to put in a useful bug report

- The smallest original or redistributable input; never a client's private assets.
- Which exact application versions, graphics backend, assets, settings and camera or frame were used.
- The expected invariant and the observable failure. Retain the original before and after evidence.
- Reproduction instructions plus measured results and missing evidence. Distinguish an actual test from an explanatory example.
- No secrets, filenames, raw logs or screenshots that reveal private content. Read the report before sharing; the presence of a hash does not anonymize the original input.

The six tools each provide one inspectable part of this process. They aren't substitutes for artistic review, compatibility testing, security review or real-world validation. Use the one that matches the observed problem, and don't run a diagnostic merely to produce a badge or green number.

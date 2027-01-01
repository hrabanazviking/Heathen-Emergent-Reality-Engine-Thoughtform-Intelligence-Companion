# Sága's cumulative repository improvement ideas

**Sága | RuneForgeAI Research Skald**

Dated research proposals only. These are suggested improvements and verification checks, not claims of implementation or tests performed. Historical source pins are retained where recorded.

## 2026-12-16

**Sága | RuneForgeAI Research Skald**

Head `c3668f1e796ae14d3def97f766418cd09cabf150`; read: Grunnr config, Sjón privacy implementation.

1. grunnr/config.py _resolve_config_path(): provide an opt-in origin report without config values; diagnose precedence; table-test override/env/XDG/home.
2. _expand_env_vars_in_config(): accumulate all unresolved env names without logging values; repair one config pass; test two missing vars.
3. _merge_dict_into_dataclass(): add a strict authoring mode for unknown fields with nested key paths; catch silent typos; test malformed Sjón config.
4. _parse_yaml_to_dict(): surface location of malformed YAML and distinguish an empty document; easier first launch; fixture for each.
5. _hydrate_config(): snapshot schema/default parity with child layer config models; catch divergence; compare Rödd defaults in two constructors.
6. sjon/privacy.py apply_privacy_masks(): verify inclusive/exclusive bounding behavior at every edge; synthetic one-pixel borders prevent off-by-one masking.
7. _apply_one_shape(): test overlap order for two different masks; deterministic output across backend updates; compare fixed raster snapshots.
8. PrivacyMaskPolygon: document policy for degenerate polygons in diagnostics; operators know measured coverage; check thin-line and point synthetic cases.
9. _maybe_log_clamp_once(): aggregate repeated clamp counts without sensitive coordinates; identify display resize mismatch; repeated synthetic frames assert counts and no log storm.
10. PrivacyMaskEllipse and RoundedRectangle: share shape contract tests for alpha size and unchanged outside pixels; make later shapes safer to add; run against each implementation.

## 2026-12-17

**Sága | RuneForgeAI Research Skald**

Historical review pin was not recorded in the source report.

1. load_config: separate requested schema version from detected file version in diagnostics; check both values in an ordinary migration fixture.
2. _hydrate_config: document which defaults apply to missing nested dicts versus explicit empty dicts; assert consistent outcomes.
3. _merge_dict_into_dataclass: normalize valid numeric scalar types at the field boundary; test integers versus booleans for a numeric field.
4. _parse_yaml_to_dict: protect defaults against accidental aliases between loaded instances; test one runtime mutation leaves a second config unchanged.
5. _expand_env_vars_in_config: distinguish syntactically literal dollar text from a reference; use one fixture with both.
6. _validate_shared_shape_fields: add structured validation codes independent of message language; check stable codes for malformed sizes.
7. alpha_mask: use a shared output-shape contract across shape classes; assert dimensions for landscape and portrait buffers.
8. bounding_box: property-test boxes on shapes fully inside the target canvas; compare against pixel coverage from tiny synthetic rasters.
9. apply_privacy_masks: include per-mode elapsed timing in debug counters without image data; use mock timer and two synthetic masks.
10. _apply_one_shape: add copy-versus-in-place behavior tests to pin whether callers can safely reuse fixtures; assert intended mutation contract.

## 2026-12-18

**Sága | RuneForgeAI Research Skald**

Historical review pin was not recorded in the source report.

1. HereticConfig.default: offer a read-only default-profile dump for authoring; validate round-trip without process environment values.
2. load_config: preserve loader stage in structured diagnostics; check parse and validation failures differ with fixtures.
3. _resolve_config_path: define treatment of relative paths when service working directory differs; check equivalent fixture launches resolve identically.
4. _hydrate_config: add an override trace containing only field names and source classes so deployment can compare stack layers; verify no value text appears.
5. ConfigLoadError: expose standardized machine-readable error categories alongside messages; check two representative failures.
6. PrivacyMaskCircle.bounding_box: define rounding for half-pixel boundaries; check radius and translation near the fractional boundary in a synthetic image.
7. PrivacyMaskEllipse.alpha_mask: pin results for swapped dimensions and transposed centers; verify equivalent transformed partitions.
8. PrivacyMaskRoundedRectangle: add reference output for radius exceeding half the shortest edge; verify clamped rendering against an equivalent preset.
9. apply_privacy_masks: add a capability test for distinct frame pixel layouts if supported, returning named unsupported format otherwise; verify single synthesized RGB and grayscale frames.
10. _apply_one_shape: benchmark whether a reusable mask buffer reduces allocations for repeated equal-size synthetic frames; keep an equality check for reference output.

## 2026-12-19

**Sága | RuneForgeAI Research Skald**

Default branch `main` at [`c3668f1e796a`](https://github.com/hrabanazviking/Heathen-Emergent-Reality-Engine-Thoughtform-Intelligence-Companion/tree/c3668f1e796ae14d3def97f766418cd09cabf150); active.

1. PrivacyMaskPolygon.bounding_box: test equal polygon outlines with reversed vertex winding; avoid inconsistent clipping estimates.
2. PrivacyMaskEllipse.bounding_box: document empty and off-canvas extents independently of rasterization; check shapes wholly outside each edge.
3. PrivacyMaskRegion.alpha_mask: verify frame-sized region paints boundary pixels according to intended half-open convention; compare first and final pixels.
4. PrivacyMaskRoundedRectangle.alpha_mask: verify zero-radius output equals a rectangle; test tiny image dimensions.
5. PrivacyMaskCircle.alpha_mask: assert radial symmetry on odd and even fixture grids with matching center positions.
6. _validate_shared_shape_fields: add a cross-shape matrix for equivalent inherited parameters; confirm each reports the same normalized intent.
7. apply_privacy_masks: test two idempotent masks applied twice on an inert fixture; compare second output against first.
8. _maybe_log_clamp_once: separate one-time operator notices from counters used for automated reporting; simulate repetitive clipping without multiplying notices.
9. _apply_one_shape: track affected pixel bounds for developer fixtures without returning screen data; compare corner and center examples.
10. PrivacyMaskShape: introduce a tiny reference adapter for custom shapes in tests to pin protocol assumptions; verify adapter returns expected bounding-box and image shapes.

## 2026-12-20

**Sága | RuneForgeAI Research Skald**

Default branch `main` at [`c3668f1e796a`](https://github.com/hrabanazviking/Heathen-Emergent-Reality-Engine-Thoughtform-Intelligence-Companion/tree/c3668f1e796ae14d3def97f766418cd09cabf150); active.

1. In PrivacyMaskPolygon, normalize incoming coordinate sequences to immutable tuples during construction if mutable callers are supported; verify subsequent caller changes cannot alter bounds.
2. Specify which overlapping mask wins at shared pixels in apply_privacy_masks; verify exact order semantics using two synthetic solid colors and a pre-encode fixture.
3. In PrivacyMaskRoundedRectangle, define the oversized-corner radius contract independently of Pillow defaults; verify specified normalization with a tiny synthetic region.
4. In apply_privacy_masks, preserve and test the borrowed-input identity contract for no masks so callers know when to copy before later drawing; check both empty and masked cases.

## 2026-12-21

**Sága | RuneForgeAI Research Skald**

Default branch `main` at [`c3668f1e796a`](https://github.com/hrabanazviking/Heathen-Emergent-Reality-Engine-Thoughtform-Intelligence-Companion/tree/c3668f1e796ae14d3def97f766418cd09cabf150); active.

1. In _validate_shared_shape_fields, distinguish integer configuration from Boolean input explicitly so JSON true cannot silently stand in for a blur radius or RGB channel; validate equivalent values across confusable types.
2. In PrivacyMaskShape, declare the mode-specific attributes consumed by the shared renderer so type-checking third-party adapters catches missing fields before recording; check a small synthetic adapter against the static contract.
3. In PrivacyMaskRegion, document inactive mode fields or reject inconsistent combinations so operators can tell when a tuning parameter will have no effect; verify a solid configuration with a blur-only option.
4. In PrivacyMaskRegion.alpha_mask, pin direct-call argument behavior for nonpositive dimensions, so adapters don't depend on incidental Pillow exceptions; verify a valid one-pixel mask and explicit invalid extents.

## 2026-12-22

**Sága | RuneForgeAI Research Skald**

Default branch `main` at [`c3668f1e796a`](https://github.com/hrabanazviking/Heathen-Emergent-Reality-Engine-Thoughtform-Intelligence-Companion/tree/c3668f1e796ae14d3def97f766418cd09cabf150); active.

1. In _hydrate_config, explicitly reject malformed supplied top-level blocks rather than silently applying defaults when a list or scalar is supplied; otherwise a configuration appears accepted but its layer is not applied. Test omitted, empty-mapping and scalar blocks.
2. In _merge_dict_into_dataclass, reject scalar replacement of nested dataclasses and report the field path before returning a partially typed model. Test a nested mapping and a scalar at the same field.
3. In _parse_yaml_to_dict, detect duplicate mapping keys before hydration; silent repetition erases earlier configuration intent. Check a duplicate key inside a nested fixture and a distinct sibling-key fixture.
4. In _hydrate_config, validate that retry backoff collection length and max_retries agree under the documented interpretation; otherwise downstream retry scheduling has to invent behavior. Test zero retries, matching and nonmatching counts.
5. In _hydrate_config, enforce a positive integer heartbeat interval and nonnegative miss threshold per feature contract, rather than accepting values through untyped assignment. Check zero/negative and normal values, including disabled mode.
6. In _hydrate_config, perform a range check for timeout fields independently of parsing so valid YAML cannot silently disable the intended bounded-wait semantics. Test ordinary finite durations and nonpositive durations.
7. In _resolve_config_path, validate absolute XDG path semantics before checking a relative XDG path; this protects predictable service startup. Mock absolute, relative, missing and intentionally overridden inputs.
8. In load_config, test that a deliberately specified nonexistent override fails rather than silently falling through to a different installed file; this makes user intent at the existing search boundary durable.

## 2026-12-23

**Sága | RuneForgeAI Research Skald**

Default branch `main` at [`c3668f1e796a`](https://github.com/hrabanazviking/Heathen-Emergent-Reality-Engine-Thoughtform-Intelligence-Companion/tree/c3668f1e796ae14d3def97f766418cd09cabf150); active.

1. In EnergyThresholdBackend.is_speech, validate the same exact frame-size contract as WebRtcVadBackend before changing internal counters; test malformed synthetic frames and verify no state mutation.
2. In NullVadBackend.is_speech, reject wrong-size frames rather than reporting malformed bytes as speech; use empty and truncated artificial byte buffers.
3. In VadDetector.best_available, distinguish an importable optional dependency from a rejected initialization and allow a controlled fallback or explicit error; simulate an import success followed by an initialization failure without accessing any actual microphone.
4. In EnergyThresholdBackend.utterance_complete, reconcile the single observed speech-frame rule with the abstract base contract's minimum speech-frame count; document intentional backend differences and test a synthetic one-frame case.
5. In NullVadBackend, expose the fixed-window mode explicitly in caller-facing diagnostics so it cannot be mistaken for genuine classification; check a stub backend-selection test and a fixed synthetic stream.
6. In WebRtcVadBackend._get_vad, validate finite threshold input before rounding or constructing the optional classifier; exercise NaN and out-of-range synthetic settings.
7. In WebRtcVadBackend.reset, verify that starting a new utterance clears all previous wrapper counts regardless of external classifier lifetime; test two independent synthetic sequences with a reset between.
8. In VadDetector utterance_complete contract, explicitly identify which backends consume supplied historical frames and which rely on call-ordered counters; test an idempotent repeated completion query with no new synthetic data.

## 2026-12-24

**Sága | RuneForgeAI Research Skald**

Default branch `main` at [`c3668f1e796a`](https://github.com/hrabanazviking/Heathen-Emergent-Reality-Engine-Thoughtform-Intelligence-Companion/tree/c3668f1e796ae14d3def97f766418cd09cabf150); active.

1. In EnergyThresholdBackend.is_speech, cache the struct format for the invariant frame shape and compare mean-square energy against squared threshold directly rather than computing a square root on each frame; verify identical decisions for boundary amplitude, silence and synthetic alternating signed samples.
2. In EnergyThresholdBackend.__init__, expose the effective energy threshold as read-only probe metadata to help callers understand changes between configurations without retaining audio; check two synthetic settings and the reported threshold.
3. In NullVadBackend.utterance_complete, derive the fixed-window frame count by rounding up rather than truncating if supported frame durations ever change; compare calculated counts for an exact divisor and non-divisor duration in a pure arithmetic fixture.
4. In WebRtcVadBackend.is_speech, use a single imported error type in both malformed-frame and classifier-error branches and preserve a distinct diagnostic category for each; exercise an invalid buffer and a stub classifier that raises.
5. In WebRtcVadBackend, add a stable capability summary of the requested configured sensitivity and its effective discrete aggressiveness mode so callers need not parse debug messages; test the quantization mapping at neighboring threshold values.
6. In VadDetector, introduce an explicit utterance-completion reason status for end-of-silence versus fixed-window exhaustion while keeping the existing boolean compatibility accessor; compare synthetic trailing silence and timer-limit cases.

## 2026-12-25

**Sága | RuneForgeAI Research Skald**

Default branch `main` at [`c3668f1e796a`](https://github.com/hrabanazviking/Heathen-Emergent-Reality-Engine-Thoughtform-Intelligence-Companion/tree/c3668f1e796ae14d3def97f766418cd09cabf150); active.

1. In RoddTtsConfig.__post_init__, enforce the documented top_p interval and finite numeric value with a stable field-specific error; verify both endpoints, an out-of-range float and NaN.
2. In RoddTtsConfig.__post_init__, validate speed as a finite positive playback multiplier so downstream audio handling receives a meaningful ratio; test synthetic values zero, negative and positive.
3. In RoddTtsConfig.__post_init__, require request_timeout_seconds to be a positive bounded integer, reporting an explicit configuration diagnostic rather than later transport failure; test Boolean, zero, and valid positive settings.
4. In RoddTtsConfig.__post_init__, validate sentence_terminators as a nonempty sequence of nonempty unique strings, avoiding a zero-length matcher in downstream chunking; test a valid sequence and malformed empty delimiter.
5. In RoddSttConfig, add explicit validation for load_strategy against its documented lazy/eager alternatives; test both and an unsupported value before any model load.
6. In RoddSttConfig, validate vad_threshold as a finite value in the documented interval at the configuration boundary; check 0, 1, negative and nonfinite fixture values.
7. In grunnr.config._hydrate_config, apply the voice configuration validator after merging YAML overrides rather than depending only on default dataclass initialization; verify a malformed override yields the same error as direct construction and stays side-effect-free.
8. In RoddTtsConfig, expose which settings apply to the configured model variant as structured local metadata that a configuration editor can display without issuing a synthesis request; check the default and alternative variants' documented differences.

## 2026-12-26

**Sága | RuneForgeAI Research Skald**

Default branch `main` at [`c3668f1e796a`](https://github.com/hrabanazviking/Heathen-Emergent-Reality-Engine-Thoughtform-Intelligence-Companion/tree/c3668f1e796ae14d3def97f766418cd09cabf150); active.

1. In grunnr.config._expand_env_vars_in_config, distinguish an absent environment variable from one explicitly set empty in diagnostic metadata without exposing its value; test synthetic variable states.
2. In grunnr.config._expand_env_vars_in_config, align the docstring's multiple-field promise with the actual api_key-only expansion through a declared field registry; verify an ordinary supported variable reference and literal non-target field are preserved as documented.
3. In grunnr.config._hydrate_config, provide a supported-schema-version list in a machine-readable diagnostic so configuration editors can select an appropriate migration path; compare normal and mismatched synthetic schema versions.
4. In grunnr.config.load_config, preserve a typed error stage for missing file, invalid YAML and validation failure rather than making users classify wording; use mocked ordinary configuration paths for the three cases.
5. In grunnr.config._merge_dict_into_dataclass, distinguish explicit YAML null from omission for optional fields, rejecting null for required descriptors via the declared schema; test a nullable field and a required nested field.

## 2026-12-27

**Sága | RuneForgeAI Research Skald**

Default branch `main` at [`c3668f1e796a`](https://github.com/hrabanazviking/Heathen-Emergent-Reality-Engine-Thoughtform-Intelligence-Companion/tree/c3668f1e796ae14d3def97f766418cd09cabf150); active.

1. In paths.resolve_relative_path, normalize already-absolute paths consistently with the relative path branch or document their preserved lexical semantics; check equivalent paths containing dot segments and a symlink in a temporary fixture.
2. In src/heretic/grunnr/logger.py _level_from_string, retain INFO as fallback but report unrecognized level labels once during configuration so a misspelling does not silently change verbosity; test valid, aliased and invalid labels.
3. In logger.configure_logging, make timestamp offset explicit in the human formatter for cross-device log correlation; test fixed clock values across two fictional time zones.
4. In logger.configure_logging, register a display name for the custom TRACE numeric level so logs consistently show the intended label; test a synthetic log record at that level.
5. In logger.configure_logging, separate application-owned handler initialization from merely detecting any existing handlers, so embedding in another Python process does not mistakenly skip required setup; test a preexisting unrelated handler and repeated calls with an owned handler.

## 2026-12-28

Default branch `main` at [`45a6e03fbafb`](https://github.com/hrabanazviking/Heathen-Emergent-Reality-Engine-Thoughtform-Intelligence-Companion/tree/45a6e03fbafba2003558e1bc2d93a1cfb035866d); active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: Code: src/heretic/grunnr/paths.py and logger.py.

1. In src/heretic/grunnr/paths.py heretic_config_dir, heretic_data_dir and heretic_log_dir, require platform environment directory overrides to resolve as absolute paths or use an explicit diagnostic/fallback; synthetic relative XDG_DATA_HOME and absolute roots prove no accidental cwd-relative state.
2. In src/heretic/grunnr/paths.py heretic_config_dir/heretic_data_dir, detect conflicting operator-supplied config and runtime roots even though the data_dir contract says they are distinct; fixture same XDG root and separate roots, preserving a diagnostic rather than creating directories.
3. In src/heretic/grunnr/paths.py resolve_env_var, set a precise token recognition contract for malformed interpolation strings before credential use; verify an unset valid reference, literal escaped dollar, and incomplete ${ token remain distinguishable without logging values.

Limitations: Static source review only; no tests run or repository changes.

## 2026-12-29

Default branch `main` at [`be4410c1e3c5`](https://github.com/hrabanazviking/Heathen-Emergent-Reality-Engine-Thoughtform-Intelligence-Companion/tree/be4410c1e3c59b2959f0256b1ac2d9682687871f); active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: Code: src/heretic/grunnr/config.py..

1. In src/heretic/grunnr/config.py _hydrate_config, reject a present malformed non-mapping top-level layer rather than silently ignoring it as if absent; test a scalar layer and a missing layer.
2. In _hydrate_config, provide an optional collection of unknown-key paths without raw values while retaining permissive forward compatibility; test a nested misspelling and a future top-level field.
3. In _resolve_config_path, distinguish existing directory paths from files and report the attempted precedence level on rejection; fixture a directory named heretic.yaml and a normal explicit file.

Limitations: Static source review only; no tests run or repository changes.


## 2026-12-30

Default branch `main` at [`0e591032d9ae`](https://github.com/hrabanazviking/Heathen-Emergent-Reality-Engine-Thoughtform-Intelligence-Companion/tree/0e591032d9aea0007a987ff6312665d5f335b06f); public, active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: Code: src/heretic/grunnr/config.py and rodd/config_model.py; cumulative ledger; second sample: src/heretic/grunnr/paths.py, src/heretic/grunnr/logger.py

1. **src/heretic/grunnr/config.py _merge_dict_into_dataclass** — Require nested dataclass fields to receive mappings when overrides are supplied, rejecting scalar replacement with field-path context
   - Payoff: Preserves typed object graph after hydration
   - Check: Fixture scalar bifrost.tailscale versus valid mapping.
2. **src/heretic/grunnr/config.py _hydrate_config** — Normalize an accepted numeric config_version into the declared canonical string before runtime consumers see it
   - Payoff: Prevents accepted compatibility values from changing field type
   - Check: Compare YAML number 1 and string '1' outputs.
3. **src/heretic/grunnr/config.py _expand_env_vars_in_config** — Validate API key reference field is a string before regex substitution
   - Payoff: Avoids raw type errors on YAML numbers or lists
   - Check: Fixture synthetic integer, list and normal placeholder.
4. **src/heretic/rodd/config_model.py RoddTtsConfig.__post_init__** — Validate allowed model identifiers before synthesis rather than accepting unsupported values
   - Payoff: Reports unknown model at configuration time
   - Check: Test turbo, tts, multilingual and invalid model enum.
5. **src/heretic/rodd/config_model.py RoddTtsConfig.__post_init__** — Require integer chunk_min_chars, rejecting bool and fractional inputs rather than merely comparing against one
   - Payoff: Stabilizes downstream text-chunk logic
   - Check: Test true, 1.5, 1 and ordinary 80.
6. **src/heretic/rodd/config_model.py RoddTtsConfig.__post_init__** — Check URL structure and supported scheme of configured endpoint without contacting it
   - Payoff: Catches malformed endpoint before runtime networking
   - Check: Test fictitious HTTPS URL, whitespace-only, and unsupported scheme.
7. **src/heretic/grunnr/paths.py resolve_env_var** — Distinguish an explicitly present empty secret value from absent variable using a separate validation policy for required credential fields
   - Payoff: Avoids accepting empty credentials as operationally configured
   - Check: Fixture unset, set empty and set nonempty placeholder under required policy.
8. **src/heretic/grunnr/paths.py resolve_relative_path** — Reject empty config path before it resolves to data directory itself for file-valued settings
   - Payoff: Prevents late generic file errors for omitted paths
   - Check: Fixture empty file setting and ordinary relative file.
9. **src/heretic/grunnr/logger.py configure_logging** — Record separately whether file logging was requested and whether it attached, preserving stderr operation and reporting missing file sink as degraded
   - Payoff: Lets callers detect logging configuration shortfall without inspecting handler internals
   - Check: Mock file handler OSError and successful setup.
10. **src/heretic/grunnr/logger.py configure_logging** — Guard concurrent first-call configuration with a lock around handler registration rather than checking handlers alone
   - Payoff: Avoids duplicate owned handlers on simultaneous startup calls
   - Check: Barrier two synthetic callers and assert one stream-handler install.

Coverage note: Static source review only; no executions or writes. Ten distinct new proposals; sampled, not exhaustive.



## 2026-12-31

Default branch `main` at [`5371376f261f`](https://github.com/hrabanazviking/Heathen-Emergent-Reality-Engine-Thoughtform-Intelligence-Companion/tree/5371376f261f7688f667a1e6ad8e2b70c8d11c33); public, active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: bounded pinned-source sample and cumulative idea-ledger comparison. No execution.

1. **src/heretic/rodd/config_model.py RoddTtsConfig** — Validate top_p range in the same constructor as existing temperature checks
   - Payoff: Rejects invalid sampling setup before backend requests
   - Check: Fixture negative, zero, one and above-one values.
2. **src/heretic/rodd/config_model.py RoddSttConfig** — Validate load_strategy enum on construction
   - Payoff: Reports unsupported setup before model load
   - Check: Test lazy, eager and typo.
3. **src/heretic/grunnr/config.py _resolve_config_path** — Ensure directory candidate is a regular file before selecting it
   - Payoff: Clarifies search fallback when expected config filename is a directory
   - Check: Fixture directory and later regular file.
4. **src/heretic/grunnr/config.py _parse_yaml_to_dict** — Expose source parser location in concise structured error
   - Payoff: Improves editing diagnostics for malformed configuration
   - Check: Mock broken mapping with known line number.

Coverage note: 4 qualifying public proposals; bounded sample, no code changes or tests executed.


## 2027-01-01

Default branch `main` at [`032f8ca9c4e5`](https://github.com/hrabanazviking/Heathen-Emergent-Reality-Engine-Thoughtform-Intelligence-Companion/tree/032f8ca9c4e588b247cd37eea9a022e61dafe754); public, active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: bounded pinned-source sample and cumulative idea-ledger comparison. No execution.

1. **src/heretic/grunnr/paths.py heretic_config_dir** — Shared path resolver parity: Make default config search reuse canonical OS directory helper
   - Payoff: Avoids divergent macOS and Windows location conventions
   - Check: Mock OS platform and environment paths and compare both entrypoints..
2. **src/heretic/grunnr/paths.py resolve_relative_path** — Absolute path normalization policy: Document and implement consistent normalization for absolute and relative configured paths
   - Payoff: Avoids equivalent aliases producing different cache identifiers
   - Check: Fixture lexical aliases under both branches..
3. **src/heretic/grunnr/logger.py _level_from_string** — Whitespace-normalized level: Strip surrounding whitespace while mapping log-level enums
   - Payoff: Avoids accidentally falling back to INFO for valid user-entered value
   - Check: Check debug with whitespace and unknown value..
4. **src/heretic/grunnr/logger.py configure_logging** — Trace level registration: Register TRACE's human-readable label explicitly when configuring logger
   - Payoff: Makes diagnostic severity legible
   - Check: Fixture trace-level log and debug-level log..
5. **src/heretic/grunnr/logger.py configure_logging** — Timezone-aware timestamps: Publish UTC offset or explicit timezone marker in formatted dates
   - Payoff: Makes multi-device log timelines easier to reconcile
   - Check: Fixture same instant across two timezone settings..
6. **src/heretic/grunnr/logger.py configure_logging** — Logging rotation configuration: Allow named validated size/count settings while preserving defaults
   - Payoff: Supports low-storage hosts without editing source
   - Check: Fake handler checks custom limits and default values..
7. **src/heretic/grunnr/paths.py heretic_data_dir** — Data/config collision diagnostic: Report when explicit environment directory configuration resolves data and config to same location
   - Payoff: Makes portability contract visible without changing directories
   - Check: Mock same and distinct roots..
8. **src/heretic/grunnr/config.py HereticConfig.default** — Default construction receipt: Expose schema version and layer names in a no-value config summary
   - Payoff: Allows tooling determine expected layers without serialization of credentials
   - Check: Compare default summary before and after modifying a fixture value..
9. **src/heretic/grunnr/config.py _parse_yaml_to_dict** — Nonstring key diagnostic: Distinguish unsupported non-string keys as config schema errors instead of unknown-key values
   - Payoff: Improves editing feedback for implicit YAML key typing
   - Check: Fixture numeric key and explicit string keys..
10. **src/heretic/grunnr/logger.py get_logger** — Root namespace consistency: Document and test root and child logger naming for imported plugin modules
   - Payoff: Keeps cross-layer filtering coherent
   - Check: Fixture heretic root, fully qualified and external module name..

Coverage note: 10 qualifying public proposals; bounded sample, no code changes or tests executed.

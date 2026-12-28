# Changelog

All notable changes to Autokit are documented here.

## [0.5.5] — unreleased

A correctness and robustness pass over the whole codebase. No new features.

### Changed

- **Moved from nih-plug to nice-plug**, a fork of it, and from egui 0.31 to
  0.37. Plugin IDs, parameter IDs and saved state are unchanged.
  Building from source now needs Rust 1.88 or newer.

### Fixed — CLAP editor

- **The CLAP editor did not open in hosts that check whether `show()`
  succeeded**, such as Transit. nih-plug always reported failure
  ([#4](https://github.com/Hornfisk/autokit/issues/4)).

### Fixed — crashes

- **Corrupt or hand-edited pattern data could panic the audio thread.** A
  `PatternBank` deserialized from the DAW's saved state, a preset file, or a
  pattern file was installed without validation, and the audio thread then
  indexed `patterns[active]`, `kit.pads[lane.pad_index]` and
  `trigger_flags[lane.pad_index]` directly. Any out-of-range value panicked;
  on the JACK backend that kills the process callback and leaves PipeWire
  holding a dead client. `PatternBank::sanitize()` now runs at every
  deserialization point and restores the pattern count, lane count, lane
  indices, and every numeric range (including NaN), and the audio path carries
  its own bounds guard as a backstop.
- **`Every(0)` / `NotEvery(0)` conditional trigs divided by zero.** Not
  reachable through the UI, which offers only N ∈ {2,4,8}, but representable
  in JSON. Sanitized to `Always` on load, and `evaluate_condition` guards too.
- **The reverb could panic at low sample rates.** `Comb`/`Allpass` indexed
  their delay buffers unconditionally while `Delay` guarded, so a rate low
  enough to truncate a tuning to zero samples panicked.
- **The DJ filter blew up at or below 36 kHz.** Its 18 kHz maximum cutoff was
  not clamped below Nyquist before prewarping, so `tan(π·f/sr)` went negative
  and the state-variable filter diverged. Affected 32 kHz and 22.05 kHz hosts
  and offline bounces.
- **A sample decoding to NaN killed the scanner thread**, leaving the UI stuck
  on "Scanning" with no error. The classifier now orders by `total_cmp`.

### Fixed — behaviour

- **The delay-time readout disagreed with the delay you heard.** The host
  display quantized the knob with `(v·4).round()` while the audio thread used
  `(v·3).round()`. At knob = 0.75 the readout said "1/4" while 1/8 played.
  Both now go through one function; the knob also accepts typed values.
- **The first undo after a library scan wiped your patterns.** The undo
  snapshot taken when a scan completed read `Sequencer::bank`, a field nothing
  in the audio or UI path ever wrote, so it captured an empty pattern set
  instead of the live one. It now snapshots `SharedState::pattern_bank`.
- **DAW state was silently never saved when the GUI won a startup race.** Both
  threads poll for the completed scan; the flag that arms the persist timer
  lived on the audio thread only, so if the GUI installed the scan first the
  timer never armed. The flag is now shared.
- **Presets, patterns and config could be destroyed by a crash mid-save.**
  Every save used `fs::write`, which truncates before writing.
  Standalone session state saves on a timer, so this was not a rare path.
  All saves now write to a temporary file, fsync, and rename.
- **Presets were written to the wrong place on macOS and Windows.** The preset
  path helper only understood `XDG_DATA_HOME`/`HOME` and fell through to the
  *relative* path `.local/share`, which on Windows resolved against whatever
  directory the DAW was launched from. Platform paths now live in one module
  shared with the config loader.
- **The audio thread took a blocking lock when a scan completed.** Every other
  audio-thread access uses `try_lock`; this one blocked, and the GUI holds the
  same mutex every frame. It now retries on the next buffer instead.
- **Compressor, limiter, delay and reverb state survived transport jumps.**
  `Plugin::reset()` was not implemented, so seeking back to bar 1 replayed the
  tail of wherever you just were.

### Changed

- **CLAP ID is now `com.hyperfocusdsp.autokit`** (was `com.rexist.autokit`),
  matching the vendor rename. **CLAP users:** a project that already loaded
  Autokit needs the plugin re-added once. VST3 projects are unaffected — the
  VST3 class ID is unchanged.
- Plugin metadata now advertises a homepage and support URL, and the CLAP
  description no longer claims the sample classifier is "AI-powered" — it is
  FFT feature extraction plus thresholds, which is what `Cargo.toml` always
  said.
- Missing sample paths from a restored preset are recorded in shared state
  instead of being dropped with a `TODO`.

### Internal

- **Removed two parallel implementations of the audio path.** `VoicePool` and
  `Sequencer` each had a shipping version and a near-copy, and the test suite
  exercised the copies — so the four-bus FX routing introduced in 0.5.0 had no
  test coverage at all, and the dead sequencer path had a `pad_index` bounds
  check the live one lacked. Tests now run against the shipping code.
- Test count 104 → 136, all against paths that actually ship.
- `VoicePool::trigger` took 12 positional arguments including five consecutive
  `Option<f32>`s; `process_sends` took eight `&mut [f32]`s;
  `draw_toolbar_snapshot` took 16 arguments including five consecutive
  `bool`s. These are now `Trigger`, `RenderBuses` and `ToolbarView`.
- `main.rs` no longer re-declares the entire module tree — it links the
  library. The crate was previously compiled twice.
- Zero clippy warnings, `cargo fmt` clean, and a CI workflow that runs fmt,
  clippy, and tests on every push. Previously nothing ran the tests outside a
  release tag.

## [0.5.4] — 2026-07-22

### Changed

- **Vendor renamed to Hyperfocus DSP.** `Plugin::VENDOR` and the README now
  read "Hyperfocus DSP" instead of the previous artist alias. Hosts re-file
  the plugin under the new vendor after a rescan.

## [0.5.3] — 2026-04-20

### Fixed

- **Low-frequency percussive one-shots were being discarded during scans.**
  The one-shot heuristic rejected short, low-ZCR files as likely wavetables,
  which also caught legitimate content: Renoise-sliced knocks, 808 sub-kicks,
  finger-on-shell hits. A crest-factor gate now distinguishes them — a pure
  tone sits near √2 while a percussive hit spikes above 3 — so those samples
  are accepted while rendered single-cycle waveforms are still rejected.

## [0.5.2] — 2026-04-20

### Changed

- **Sample-rate-aware loading.** All audio loaded into Autokit (bundled default kit, scanned library, preset recall) is now resampled to the host/standalone sample rate at load time via `rubato` sinc interpolation. Previously samples were stored at their native rate and played back through the voice engine without rate conversion, which pitched samples up on 48 kHz hosts (common with Slammer bounces) and down on 88.2/96 kHz hosts. Rate-matched sources now sound the way they were bounced, regardless of the project rate. `load_wav_mono` / `load_wav_mono_from_bytes` take a `target_rate: f32`; `decode_mono` returns the native rate; `resample_if_needed` is a no-op when native == target.

## [0.5.1] — 2026-04-20

### Fixed

- **Default-kit samples leaking into user-scanned libraries.** `populate_kit_from_library` now clears non-locked pads before filling and falls back to any unused sample when a category is absent from the user's library. Pointing Autokit at a folder that classifies into only some of the 8 kit categories (e.g. kicks + hats + clap, no cymbal/perc/synth) no longer leaves bundled defaults on the uncovered pads. Empty-library safety net preserved — fresh installs with no user library still get the bundled kit.

### Added

- **Folder browser — show-hidden toggle.** A per-session "show hidden" checkbox in the built-in folder picker reveals dotfile directories (`.cache`, `.config`, etc.) that were previously always filtered out.

## [0.5.0] — 2026-04-12

### Added

- **4-bus FX architecture** — per-lane reverb/delay sends and filter toggle with parallel FX buses. Color-coded controls: purple (reverb), cyan (delay), amber (filter). Master FX knobs in toolbar (RVB, DLY, DJF).
- **Per-step FX p-locks** — each step can override lane FX sends (reverb, delay, filter) as parameter locks, with indicator dots on the grid.
- **Per-pattern FX state** — lane FX settings (reverb/delay/filter) are stored per-pattern, not globally. Master FX knobs snapshot to each pattern with capture-on-switch.
- **Step clipboard** — copy/paste individual step trigs (CPY/PST buttons + Ctrl+C/V).
- **Default sample kit** — 16 bundled WAV samples embedded via `include_bytes!`, 8 auto-loaded on fresh install for immediate playback.
- **Sample loading** — per-pad browse button, OS drag-and-drop, and sample map click-to-assign. Last browse directory persisted across sessions.
- **Per-track start/end knobs** — sample trim points (ST/END) in the sequencer param bar, per-lane.
- **Step smoother** — parameter smoothing for step transitions to avoid clicks.
- **FX engine** — reverb, delay, and DJ-style filter DSP (`src/engine/fx.rs`).

### Changed

- **Classification overhaul (cache v3)** — new DSP features (`sub_energy_ratio`, `high_freq_ratio`), rewritten fingerprint-based classifier with per-instrument discriminants, expanded filename/folder hints, tightened single-cycle wavetable filter.
- **Sample map visualization** — category-anchored positioning with feature-based scatter and grid-accelerated repulsion. Category anchors moved away from edges to eliminate left-wall dot pileup.
- **Sequencer param bar** — knobs grouped with vertical separators: `[ST END] | [VEL PAN PIT PRB] | [CND] | [RVB DLY FLT]`.
- **Pad view row height** — pad view now uses its own vertical reservation (20px vs 126px for sequencer), filling available space instead of wasting ~90px at the bottom.
- **DjFilter click fix** — SVF state always ticked with equal-power wet/dry crossfade, eliminating deadzone-bypass clicks on pattern switches.
- **Bottom bar layout** — PREV/NEXT pattern buttons, 2x4 right-aligned button grid.

### Fixed

- **Double-digit step numbers pushing sequencer row layout** — track effect row no longer shifts when step index exceeds 9.
- **Map left-edge clustering** — samples with low brightness no longer pile up in a vertical line at the left map boundary.

## [0.4.4] — 2026-04-07

### Added

- **Windows SmartScreen bypass guide** — added a Windows setup section to the README explaining why Defender flags unsigned binaries, how to click through SmartScreen, and why the binary is safe (open source, CI-built, SHA256-verified).

### Fixed

- **Windows standalone: no audio / sequencer stuck on step 1** — WASAPI in shared mode delivers buffers in the audio device's native period (observed: 1056–1266 samples on Windows 11), which can exceed nih-plug's default configured buffer size (512). The CPAL backend asserts exact equality and panics, killing the audio thread before any audio or sequencer callbacks run. `main.rs` now detects Windows at startup and relaunches the process with `--period-size 2048` if the flag was not explicitly supplied, making `autokit-standalone.exe` work correctly out of the box with no wrapper or manual flags required.

## [0.4.2] — 2026-04-06

### Fixed

- **Host freeze when loading projects with missing samples** — loading a saved DAW project (e.g. a Renoise song) whose persisted state referenced sample files that don't exist on the host could freeze the host process. Persisted-state restoration ran on the audio thread and synchronously opened/decoded each sample via symphonia under the shared-state lock; on missing files (different machine, removed folder) or stale network/FUSE mounts, the audio thread blocked on disk I/O long enough to starve the host's audio engine. Restoration now runs on the existing background scanner thread and ships pre-loaded `kit + patterns` back through the scan-result channel; the audio thread does a brief lock-and-swap with no I/O. Pads with missing samples come back empty (`sample = None`) but keep their original metadata and `sample_path` so the user can see what's broken and relocate them. Added a defensive parent-directory probe in `apply_to_kit` that short-circuits dead paths before attempting `open()`. Six new tests cover the missing-sample restoration paths.

### Notes

- macOS standalone still requires the 4096-frame buffer workaround introduced in 0.4.1, due to upstream nih-plug Apple Silicon CoreAudio issue [robbert-vdh/nih-plug#266](https://github.com/robbert-vdh/nih-plug/issues/266) (CoreAudio delivers more samples than the configured buffer). Plugin (VST3/CLAP) hosting is unaffected by this fix.
- macOS binaries remain unsigned/unnotarized — see the Gatekeeper bypass section in the README.

## [0.4.1] — 2026-04-05

### Added

- **Toggleable mouseover tooltips** — `[?]` button in the toolbar enables/disables short help tooltips on all interactive controls. Default: on. Covers toolbar (CMP, DRV, LIM, VOL, view tabs, undo/redo, dice/lock, presets, BPM), pad row (play, dice, lock, LVL knob, category tag), sequencer (M/S/L, step cells, pattern slots, shift, dice, fill, copy/paste/clear/save/load/export), and sample map.
- **Pattern shift left/right** — `◀`/`▶` buttons in the sequencer bottom bar rotate all lanes circularly by one step. All step data (velocity, p-locks, conditions) travels with the step. Undo supported.

## [0.4.0] — 2026-04-05

### Added

- **Pattern save/load/delete** — individual patterns to `~/.local/share/autokit/patterns/`. Load dialog with delete (x) button.
- **Preset delete** — x button in the load preset dialog.
- **Standalone state recall** — auto-saves kit + patterns on exit, restores on next launch from `~/.local/share/autokit/standalone_state.json`.
- **Master bus compressor** — RMS compressor (4:1, auto makeup gain), tanh soft-clipping saturator, brickwall limiter. Toolbar knobs: CMP (threshold), DRV (drive), LIM (on/off toggle). All DAW-automatable.

### Removed

- Broken scale selector.

### Fixed

- Knob smoother feedback — GUI knobs now read `unmodulated_plain_value()` to avoid fighting the parameter smoother.

## [0.3.0] — 2026-04-04

### Changed

- **Major refactor for maintainability and audio-thread safety** — separated GUI rendering from shared-state mutation, introduced snapshot-based rendering, improved lock discipline.

## [0.2.2] — 2026-04-05

### Added

- **Per-track LVL knob** — each track in seq and pads view has a 16px inline LVL knob wired to pad volume. Double-click resets to 100%. VOL knob removed from expanded pads panel (redundant).
- **Configurable sample library path** — new setup dialog with folder browser; config persisted to `~/.config/autokit/config.json`. Auto-discovers `~/Music/Samples` on first run.
- **Tempo control (standalone)** — editable BPM field in toolbar (range 30–300, drag or type). Not shown in plugin mode where host owns tempo.
- **Transport logging** — `tracing::debug!` logs at transport decision point and sequencer trigger for diagnostics.

### Fixed

- **Space-bar double-trigger in DAW** — pressing Space while the plugin GUI is focused in Renoise no longer fires both DAW transport AND internal play simultaneously. Internal play is gated: ignored when the host transport is actively driving playback.
- **Tempo change position jump** — changing BPM in standalone no longer resets the sequencer to step 1. Beat position is now accumulated incrementally instead of derived from `samples * tempo`.
- **Internal play clean start** — toggling internal play on now resets the sequencer to step 0 and clears the beat accumulator, preventing stale position jumps.
- **Standalone audio backend** — switched from JACK to ALSA backend in launch script, fixing silent `process()` failure under PipeWire's JACK emulation.

## [0.2.1] — 2026-04-05

### Fixed

- **Standalone auto-play from PipeWire/JACK transport** — the sequencer no longer auto-starts when the standalone backend reports `playing=true` without a real DAW transport. Only plays when the user presses PLAY (Space / button). DAW transport sync still works after the host stops and restarts playback.

## [0.2.0] — 2026-04-05

### Added

- **MIDI echo detection** — new `EchoDetector` suppresses doubled playback when the host routes sequencer MIDI output back as input. Activates automatically after detecting consecutive echoes; recovers after ~2s of silence. GUI shows "EXT" indicator when active.
- **DAW state persistence** — kit and pattern state now serializes to the plugin's persist block (~1s interval), so DAW save/recall restores the full session. Gated on async init completion to avoid overwriting restored state with empty defaults.
- **Lane reset** — double-click a track label in the sequencer to clear all steps, mute, and solo for that lane.
- **Step reset** — double-click a step cell to reset it to defaults.
- **Immediate pattern switch when stopped** — selecting a pattern while the sequencer is stopped now switches instantly instead of queuing for the next bar.
- **Step number header in pads view** — 1–16 column headers now appear above the pad rows, matching the sequencer grid layout.
- **Status message toast** — export feedback and errors display as a timed overlay with fade-out (~10s at 60fps).

### Changed

- **Host transport sync rewrite** — sequencer now derives step position directly from host beats every buffer, eliminating drift accumulation. Missed steps (e.g. from GUI lock contention) are caught up in order. Pattern-boundary switches happen correctly during catch-up.
- **Voice pan resolved at trigger time** — `VoicePool::process()` no longer needs a kit reference. Pan is cached when the voice fires, removing a data dependency and enabling lock-free audio rendering.
- **Audio rendering moved outside shared-state lock** — voices render after releasing the mutex, eliminating silence gaps when the GUI holds the lock.
- **Sequencer grid sizing** — cell size now scales to fill available height and width, clamped 20–48px. Pads view row height matches the sequencer grid exactly.
- **Step cell rendering** — velocity now controls fill brightness/saturation of the entire cell interior instead of a bottom-aligned bar. Color-coded glow borders: green (active), red (muted), purple (selected).
- **Sequencer layout consolidation** — pattern selector and step parameter knobs share a single row below the grid. SWING control removed from pattern bar. Bottom bar pushed to window edge.
- **Track labels** — replaced plain text labels with color-strip + category badge matching the pads view.
- **Knob double-click reset** — knobs now reset on double-click (manual detection via raw pointer events, working around egui-baseview's missing click_count). Drag suppressed on double-click frame.
- **Knob rendering** — uses `ui.painter()` instead of `painter_at(rect)` to avoid clipping strokes at rect edges; slightly smaller radius for cleaner look.
- **Pad row** — removed inline volume bar; category tag vertically centered; row height parameterized for consistency with sequencer.
- **Window width** — default editor size widened from 960 to 1060px.
- **`editor-state` persist key** renamed to `editor-state-v2` (breaking change for existing DAW sessions — window state resets once).

### Fixed

- **Host sync drift** — removed manual `last_pos_beats` accumulation that diverged from host position over time.
- **Pattern switch at bar boundary** — `process_buffer_with_patterns` now takes `&mut PatternBank` so queued pattern switches apply correctly during both catch-up and accumulator advancement.

## [0.1.0] — 2026-03-15

Initial release.

- 8-pad drum kit with per-pad volume, pan, pitch, and decay.
- Recursive sample library scan with spectral classification and 2D scatter map.
- 16-step, 8-track sequencer with per-step velocity, probability, pan/pitch p-locks, and conditional trigs.
- 16 patterns, swing, FILL mode, DICE randomization.
- Solo and mute per track; velocity drag-painting.
- Undo/redo (64-deep snapshot history).
- Save/load JSON presets; MIDI pattern export.
- Host transport sync and standalone internal transport.
- VST3, CLAP, and standalone formats on Linux, macOS, and Windows.

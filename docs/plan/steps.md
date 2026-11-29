# Work steps

Who: **A** = an agent can finish it alone (JVM or Python only), **S** = needs the Android SDK/NDK on the machine,
**D** = needs the physical Pixel 7, **H** = needs a human action or decision. Several letters mean several kinds of work.
Status column: update to `done` with the commit hash when the exit check passed. Review checkpoints are marked in bold.
Source of detail: the project plan and the detailed technical plan the owner holds; library details marked UNVERIFIED
must be checked first.

## Changing this plan

- Never renumber or reuse a `STEP-*` ID. A new step gets the next free number at the end of the sequence (after the
  highest existing ID), even when it belongs in the middle. Place its row where it belongs in the tables and say where
  it runs ("after STEP-05"). Do not use dotted IDs like `STEP-5.1`.
- Rows are in working order, not ID order. Refer to steps by ID, never by position.
- Small edits (wording, exit check, Who) keep the ID. If a step's meaning changes a lot, mark it
  `superseded by STEP-NN` in the Status column and add a new row. Do not delete rows.
- New open decisions in `docs/plan/project-plan.md` section 12 get the next number; record a resolution in the same
  entry with its date and who decided.
- Changing a threshold in `docs/gates.md` or a success criterion needs a human first (`AGENTS.md`).

## Preparation

| ID | Step | Who | Exit check | Status |
| --- | --- | --- | --- | --- |
| STEP-P1 | Install current stable Android Studio with NDK and CMake; enable USB debugging; `adb devices` lists the phone | H | phone listed | done |
| STEP-P2 | Note Android version and patch level (GATE-01) | H | recorded in results log | done |
| STEP-P3 | Make the room recording and confirm facts and questions (GATE-02, `docs/testing/test-protocol.md` v2); collect the voice-detection model and candidate speech models; convert to 16 kHz mono WAV | H | files in `data/`, `models/` | |
| STEP-P4 | Download the newest sherpa-onnx Android release (use the newest tag; an older write-up's version number is UNVERIFIED) | H | archive present | |
| STEP-00 | Install a pre-built sherpa-onnx demo APK and try your recording through a laptop speaker | H D | first impression of speed and accuracy noted | |

## M0 Skeleton and replay

| ID | Step | Who | Exit check | Status |
| --- | --- | --- | --- | --- |
| STEP-01 | Verify and bump placeholder versions in `android/gradle/libs.versions.toml`; generate the Gradle wrapper; make `:app` build | S | app installs and starts on the Pixel 7 | done a55f782 |
| STEP-02 | Pure-Kotlin `core` module (exists in skeleton; verify it builds and tests run on JVM) | A | `./gradlew :core:test` green | done 84ceaab |
| STEP-03 | Session format writer and parser with tests (skeleton has a first version; compare with `docs/session-format.md` and `fixtures/`) | A | round trip, truncated file, interrupted marker tests pass in Kotlin and Python | done 1ab1d29 |
| STEP-04 | WAV replay `AudioSource`: 512-sample frames (32 ms) at 16 kHz mono PCM16, real-time or fast pacing; fake recognizer and VAD | A | unit test runs a WAV fixture to segments | done 99cdbfb |
| STEP-05 | Pipeline orchestrator with fakes: source, raw writer, VAD, recognition queue, session store; state machine | A | fixture WAV through the pipeline gives the expected session file. **Checkpoint 1** | done 6e2f4f1 |
| STEP-40 | Enable CI (open decision 8; runs after STEP-05, around checkpoint 1): workflow triggers on `master` and pull requests, pin each action to a commit SHA (look each one up, do not guess), run the python job and `:core:test` | A H | one green GitHub Actions run of both jobs, recorded in the results log; a human pushes it | |

## M1 Capture

| ID | Step | Who | Exit check | Status |
| --- | --- | --- | --- | --- |
| STEP-06 | Manifest, permissions (microphone, foreground service types, notification), notification channel, permission flow; RECORD_AUDIO granted before the service goes foreground | S | denied permission shows a message, no crash | |
| STEP-07 | `CaptureService` foreground (microphone type), notification Stop action, started only while app visible, observable state | S D | survives 5 min, then 30 min screen locked with a navigation app (GATE-05) | |
| STEP-08 | `MicAudioSource`: AudioRecord 16 kHz mono PCM16, VOICE_RECOGNITION with a MIC switch, dedicated read thread | S D | no gaps in a 5-minute test | |
| STEP-09 | Raw audio writer: chunked WAV (about 5 min per file, my proposal), header repair after a kill | A D | force-stop; files play on the desktop, at most the last seconds lost | |
| STEP-10 | Session store on disk: append and flush per entry; interrupted marker on recovery | A D | force-stop test keeps the file valid. **Checkpoint 2** | |
| STEP-41 | Add an `:app:assembleDebug` job to CI (Android SDK setup on the runner); runs after STEP-40 once M1 is underway | A H | green run that builds the debug APK; no job depends on the phone | |
| STEP-42 | App launcher icon: adaptive icon (vector background, foreground, monochrome) from the supplied assets in `android/app/src/main/res/`, referenced by `android:icon` and `android:roundIcon` in the manifest. No legacy PNGs (minSdk 33). The Play Store PNG is not used (the POC is not published) | A S D | `:app:assembleDebug` succeeds and `aapt2 dump badging` lists the icon; the icon shows on the Pixel 7 launcher | build part verified; launcher check pending (phone not connected) |

## M2 Transcription

| ID | Step | Who | Exit check | Status |
| --- | --- | --- | --- | --- |
| STEP-11 | Add sherpa-onnx native libraries and Kotlin API; proguard keep rules; 16 KB page alignment check of every native library | S | app loads native libs; alignment documented | |
| STEP-12 | Push models to app storage with adb; load by file path | H D | files readable by the app | |
| STEP-13 | Voice detection wrapper (Silero via the library): long configurable end-of-speech silence (start 2 s, a guess), min speech 0.15 s, max speech duration cap | S D | segment boundaries fall at natural pauses on the desk recording | |
| STEP-14 | Recognizer wrapper for the first model under test (baseline: Whisper tiny or base) | S D | replay of the room recording yields a transcript; real-time factor logged | |
| STEP-15 | Recognition queue with bounded threads; lag shown in UI | S | with a slowed recognizer, recording continues and text catches up | |
| STEP-16 | Replay action in the app plus the desktop scorer (`voicetools check-facts`) | A D | one command produces a score per run | |
| STEP-17 | Compare engines, tune silence setting, fill results log for GATE-03 and GATE-04; the car recording is optional (protocol v2) | D H | written engine decision. **Checkpoint 3** | |

## M3 Questions and answers

| ID | Step | Who | Exit check | Status |
| --- | --- | --- | --- | --- |
| STEP-18 | Desktop answer-quality run (GATE-09): candidate 1 to 2 billion parameter models, keyword retrieval, the core 11 questions | A H | table of model vs answers, false yes marked | |
| STEP-19 | Chunker and keyword retriever in `core` (about 100 to 150 words, 20 overlap: a starting guess) | A | planted-fact questions return the right chunk in top 3 | |
| STEP-20 | Prompt builder and token budget in `core` behind a tokenizer interface; instruction "not mentioned if absent" | A | tests for fits, over-budget, empty retrieval | |
| STEP-21 | Native build of llama.cpp for arm64-v8a (start from its Android example; NDK current; 16 KB alignment) | S | library loads on the phone | |
| STEP-22 | `LlmEngine` implementation: two-stage load, mutex, cancellable generation, tokenizer count | S D | 20 load/generate/unload cycles with stable memory | |
| STEP-23 | In-app speed log: prompt tokens, time to first token, tokens per second; separately run llama.cpp's benchmark tool (GATE-06) | S D | log with both sets of numbers | |
| STEP-24 | Question flow: trigger, Thinking state, next utterance as question, retrieve, prompt, generate, log Q and A; typed-question field in debug builds | S | replay plus typed Q1 to Q11 produce tagged entries | |
| STEP-25 | Debug trace per question: retrieved chunks, final prompt, raw output | S | each question has a trace file | |
| STEP-26 | Phone gates GATE-07 and GATE-09, results log | D H | numbers recorded. **Checkpoint 4** | |

## M4 Speech output and routes

| ID | Step | Who | Exit check | Status |
| --- | --- | --- | --- | --- |
| STEP-27 | `TextToSpeaker` on Android TTS: wait for init, sentence by sentence with queue-add, stop discards queue, shutdown, offline voice check, TTS service in manifest queries | S D | answer spoken; stop within about a second | |
| STEP-28 | Sentence splitter in `core` (abbreviations, decimals, "4,800", input length limit) | A | unit tests | |
| STEP-29 | Route policy: continue capture or pause with gap marker per audio route | A | unit tests with fake routes; gap markers appear | |
| STEP-30 | Input device selection (built-in default), Bluetooth route handling, route tests (GATE-10) | S D H | table of routes with results | |
| STEP-31 | Audio focus: pause capture and write gap marker on loss, resume after | S D | test call leaves a valid session | |
| STEP-32 | MediaSession for headset button: log key events first, then map | S D H | headset and car trigger mapped actions in a 10-minute test. **Checkpoint 5** | |

## M5 Context and compression

| ID | Step | Who | Exit check | Status |
| --- | --- | --- | --- | --- |
| STEP-33 | `ContextManager`: used tokens, context size, warning threshold; fill bar | S | matches a manual count within a small margin | |
| STEP-34 | Compression: chunked summary, start/end markers, context reset; retrieval keeps searching the raw transcript | A S | marker parse tests; raw transcript byte-identical | |
| STEP-35 | Desktop validation script: mechanical checks, claim alignment with a different model, planted-facts checklist | A | report lists survived, lost, distorted facts. **Checkpoint 6** | |

## M6 Export and field test

| ID | Step | Who | Exit check | Status |
| --- | --- | --- | --- | --- |
| STEP-36 | Share-sheet export of the session Markdown with a short metadata header | S | opens on desktop with tags intact; failed share never deletes the session | |
| STEP-37 | Metrics sampling: memory, thermal status, per-stage timings into a log | S D | complete log for a 30-minute run | |
| STEP-38 | 30-minute soak then 2-hour drive (charging, mounted, navigation app, your headset) | D H | complete session file and metrics log for 2 hours | |
| STEP-39 | Fill results log for GATE-01 to GATE-10, write the one-page go/no-go note | H | note written | |

## Deferred

Not part of the proof of concept. Do not start before the gates are measured and the go/no-go note (STEP-39) says go.

| ID | Step | Who | Exit check | Status |
| --- | --- | --- | --- | --- |
| STEP-43 | Reduce raw audio storage on the phone with a reasonable compression. Candidate: FLAC (lossless), applied to each finished WAV chunk (after STEP-09), so capture itself stays unchanged. Needs an ADR that revisits DEC-10 (uncompressed WAV chunks). Encoder support on the Pixel 7 is UNVERIFIED | A S D H | storage saving measured and recorded; decoded samples identical to the WAV (if lossless); a kill during compression loses no audio; GATE-03 measured with compression running | |

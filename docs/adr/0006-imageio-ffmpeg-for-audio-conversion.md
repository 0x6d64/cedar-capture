# ADR-0006: imageio-ffmpeg as the desktop audio converter

- Status: Proposed
- Date: 2026-11-29
- Related: GATE-02, GATE-03, STEP-P3

## Context

The test recording comes off the phone compressed (m4a). The test protocol needs 16 kHz mono 16-bit WAV and, for
GATE-02, a known length. The human asked for the converter to live in the project's venv so the step is reproducible.

Options looked at:

- `imageio-ffmpeg`: a Python wrapper whose platform wheels include an `ffmpeg` executable. The wrapper is BSD-2-Clause.
- `av` (PyAV): bundles the FFmpeg libraries, but conversion would need a script of our own.
- A system install of FFmpeg (for example with `winget`): not pinned by the repository.

The bundled executable is not under the wrapper's licence. On Windows, version 0.8.2 ships FFmpeg 9.0.2 (gyan.dev
essentials build) configured with `--enable-gpl --enable-version3`, so it is a GPL v3 build (read from
`ffmpeg -version` on 2026-11-29). UNVERIFIED: the builds in the Linux and macOS wheels.

Checked on Windows with Python 3.11 on 2026-11-29: a generated 3 s tone in m4a converted to 16 kHz mono 16-bit WAV.

## Decision

Add `imageio-ffmpeg`, pinned to one version, as the optional extra `audio` of `tools/pyproject.toml`. Use only its
bundled executable, run by hand on the desktop. `voicetools` does not import it, it is not part of `dev` or CI, and
nothing from it ships in the app.

## Consequences

- `pip install -e ".[dev,audio]"` gives the same converter version on another machine. Version 0.8.2 declares no
  dependencies of its own.
- It converts audio only. It is not a transcription tool, so the rule that the reference transcript must not come from
  an engine is unaffected.
- There is no `ffprobe`; the length is read from the output of `ffmpeg -i`.
- Reverse this if the executable's licence becomes a problem (for example if it had to be redistributed).

# data/

Git-ignored. Recordings and the files derived from them are personal data: do not commit them. Agents must not read
`data/audio/` (`.claude/settings.json` denies it), so keep every audio file there.

Layout (`docs/testing/test-protocol.md`):

```
data/audio/<name>.m4a                    original recording
data/audio/<name>.wav                    16 kHz mono 16-bit WAV
data/recordings/<name>.notes.txt         notes from memory
data/recordings/<name>.reference.txt     your reference transcript
data/recordings/<name>.facts.json        confirmed facts
data/recordings/<name>.questions.json    confirmed questions
data/transcripts/                        transcripts produced by the engines you test
```

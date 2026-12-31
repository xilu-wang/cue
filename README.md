# Cue

Private, realtime meeting copilot & speech coach for Apple Silicon Macs (`macOS 14+`).

- **Download & Website:** https://xilu-wang.github.io/cue/
- **Releases:** https://github.com/xilu-wang/cue/releases
- **Open-Weight Model:** https://huggingface.co/xiluw/speech-coach-2b-mlx (Apache 2.0)

## Features
- **Realtime `SAY NEXT` (`Suggest` mode):** Instant keyword cues (`⚡`) and concise next-sentence suggestions anchored to your meeting context.
- **Mic-only Speech Coach (`Coach` mode):** Pace, filler count, clarity score, and rewrite tips strictly analyzing your own mic input.
- **100% Local & Private:** Runs on Apple Silicon via MLX. Audio and transcripts never leave your Mac.

## Latest Beta (`v0.3.8`)
- File: `Cue-0.3.8-arm64.dmg` (`17 MB`, Apple Silicon `M1–M5+`, `macOS 14+`)
- SHA-256: `1acceb1f6c7e0884698b42a744e70787e58c3d39fe9f368c52705a5cefecdf0e`
- First launch automatically downloads `xiluw/speech-coach-2b-mlx` (`898 MB`) and `senstella/parakeet-tdt-0.6b-v2-mlx` (`~2.3 GB`) once — no account needed.

### Early Beta Gatekeeper Note
Because this beta DMG is ad-hoc signed (not yet Apple notarized), right-click **Cue.app → Open** on first launch, or run:

```bash
xattr -cr /Applications/Cue.app
```

# Cue

Private, realtime meeting copilot & speech coach for Apple Silicon Macs (`macOS 14+`).

- **Download & Website:** https://xilu-wang.github.io/cue/
- **Releases:** https://github.com/xilu-wang/cue/releases
- **Open-Weight Model:** https://huggingface.co/xiluw/speech-coach-2b-mlx (Apache 2.0)

## Features
- **Realtime `SAY NEXT` (`Suggest` mode):** Instant keyword cues (`⚡`) and concise next-sentence suggestions anchored to your meeting context.
- **Mic-only Speech Coach (`Coach` mode):** Pace, filler count, clarity score, and rewrite tips strictly analyzing your own mic input.
- **100% Local & Private:** Runs on Apple Silicon via MLX. Audio and transcripts never leave your Mac.

## Latest Release (`v0.3.9` — Signed & Notarized)
- File: `Cue-0.3.9-arm64.dmg` (`18 MB`, Apple Silicon `M1–M5+`, `macOS 14+`)
- SHA-256: `17a31d3a801d21a11178336551e03d2ede68f4d57b774c5a562cf5bc652a15e5`
- Signed with Apple Developer ID & notarized — opens cleanly with zero Gatekeeper warnings.
- First launch automatically downloads `xiluw/speech-coach-2b-mlx` (`898 MB`) and `senstella/parakeet-tdt-0.6b-v2-mlx` (`~2.3 GB`) once — no account needed.

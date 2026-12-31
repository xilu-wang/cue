# Cue

Private, realtime meeting copilot & speech coach for Apple Silicon Macs (`macOS 14+`).

- **Download & Website:** https://xilu-wang.github.io/cue/
- **Releases:** https://github.com/xilu-wang/cue/releases
- **Open-Weight Model:** https://huggingface.co/xiluw/speech-coach-2b-mlx (Apache 2.0)

## Features
- **Glanceable Forward Guidance (`Suggest` mode):** Ultra-short 3–4 word coaching cues with a compact look-ahead arc (`Blockers › Owners › Recap`), phase-aware heuristics for openings/transitions/wrap-ups, and theme stickiness so guidance stays calm and steady while talking.
- **Mic-only Speech Coach (`Coach` mode):** Pace, filler count, clarity score, and rewrite tips strictly analyzing your own mic input.
- **Built-in In-App Updater:** Checks GitHub Releases automatically, verifies SHA-256 + Developer ID signature/Team ID, updates `/Applications/Cue.app` atomically, and relaunches.
- **Realtime Model Debug Inspector:** One-click bug icon opens `http://127.0.0.1:8081/debug` to inspect live prompts, chat templates, context, memory snapshots, raw streaming responses, and latency/TPS.
- **100% Local & Private:** Runs on Apple Silicon via MLX. Audio and transcripts never leave your Mac.

## Latest Release (`v0.4.0` — Signed & Notarized)
- File: `Cue-0.4.0-arm64.dmg` (`18 MB`, Apple Silicon `M1–M5+`, `macOS 14+`)
- SHA-256: `2af37e8043768dd437e999ab7df663fc2c77bdfdce9b7560d8568cb44a9f9ecc`
- Signed with Apple Developer ID & notarized — opens cleanly with zero Gatekeeper warnings.
- First launch automatically downloads `xiluw/speech-coach-2b-mlx` (`898 MB`) and `senstella/parakeet-tdt-0.6b-v2-mlx` (`~2.3 GB`) once — no account needed.

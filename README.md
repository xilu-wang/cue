# Cue

Private, realtime meeting copilot & speech coach for Apple Silicon Macs (`macOS 14+`).

- **Download & Website:** https://xilu-wang.github.io/cue/
- **Releases:** https://github.com/xilu-wang/cue/releases
- **Open-Weight Model:** https://huggingface.co/xiluw/speech-coach-2b-mlx (Apache 2.0)

## Features
- **Calm, Glanceable Suggest Mode:** Free-form coaching intent (`Identify timeline gaps`), concise suggested line, and clean live topic pills (`sales plays`, `unified timeline`, `GTM motions`).
- **Local MLX or Bring Your Own API (`⚙` Settings):** Runs 100% offline with `speech-coach-2b-mlx`, or switch anytime to OpenAI, Anthropic Claude, or any custom OpenAI-compatible endpoint with editable **Suggest** & **Coach** prompts (keys stored in macOS Keychain).
- **Mic-only Speech Coach (`Coach` mode):** Pace, filler count, clarity score, and rewrite tips strictly analyzing your own mic input.
- **Built-in In-App Updater:** Checks GitHub Releases automatically, verifies SHA-256 + Developer ID signature/Team ID, updates `/Applications/Cue.app` atomically, and relaunches.
- **Realtime Model Debug Inspector:** One-click bug icon opens `http://127.0.0.1:8081/debug` to inspect live prompts, chat templates, context, memory snapshots, raw streaming responses, and latency/TPS.

## Latest Release (`v0.5.1` — Signed & Notarized)
- File: `Cue-0.5.1-arm64.dmg` (`18 MB`, Apple Silicon `M1–M5+`, `macOS 14+`)
- SHA-256: `06590be7da3ccf57f1af28a32cc764da3085057b02d91e03e5a7040ea0cfd0ac`
- Signed with Apple Developer ID & notarized — opens cleanly with zero Gatekeeper warnings.
- Ships with **Model `v3`** (`100%` JSON valid, native free-form intent + grounded keywords) and **auto-upgrades** local models on launch when newer Hugging Face revisions are published.

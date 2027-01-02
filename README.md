# Cue

Private, realtime meeting copilot & speech coach for Apple Silicon Macs (`macOS 14+`).

- **Download & Website:** https://cue.certri-research.com/
- **Direct Latest DMG:** https://cue.certri-research.com/download/latest
- **Latest Release Metadata:** https://cue.certri-research.com/releases/latest.json

## Features
- **Calm, Glanceable Suggest Mode:** Free-form coaching intent (`Identify timeline gaps`), concise suggested line, and clean live topic pills (`sales plays`, `unified timeline`, `GTM motions`).
- **Local Metal or Bring Your Own API (`⚙` Settings):** Runs 100% offline with `speech-coach-2b-gguf` (`llama.cpp` Metal, ~75 ms warm TTFT), or switch anytime to OpenAI, Anthropic Claude, or any custom OpenAI-compatible endpoint with editable **Suggest** & **Coach** prompts (keys stored in macOS Keychain).
- **Mic-only Speech Coach (`Coach` mode):** Pace, filler count, clarity score, and rewrite tips strictly analyzing your own mic input.
- **Built-in In-App Updater:** Checks GitHub Releases automatically, verifies SHA-256 + Developer ID signature/Team ID, updates `/Applications/Cue.app` atomically, and relaunches.
- **Realtime Model Debug Inspector:** One-click bug icon opens `http://127.0.0.1:8081/debug` to inspect live prompts, chat templates, context, memory snapshots, raw streaming responses, and latency/TPS.

## Latest Release (`v0.6.1` — Pure Native Swift + C++ Metal, Signed & Notarized)
- File: `Cue-0.6.1-arm64.dmg` (`21 MB`, Apple Silicon `M1–M5+`, `macOS 14+`)
- SHA-256: `7a438ead2d0c499a6c0024de8dcf88747c68a6991e8993e7951605663b72fca7`
- **Zero Python / zero `uv`:** Native SwiftUI + `transcribe.cpp` Metal STT (`parakeet-unified-en-0.6b-Q8_0.gguf`, `731 MB`) + isolated `llama-server` Metal LLM (`speech-coach-2b-v3-Q4_K_M.gguf`, `1.0 GB`).
- **~1.73 GiB** total first-launch download (down from ~3.3 GiB), auto-updates local models via `.llm_hf_revision`, and includes open-speaker echo gating in both `Coach` and `Suggest` modes.

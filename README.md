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
- File: `Cue-0.3.8-arm64.dmg` (`18 MB`, Apple Silicon `M1–M5+`, `macOS 14+`)
- SHA-256: `883078e1b15237115ee90cd6f534a71ce317121efa70cd420c8a1a132c5f2fb3`
- First launch automatically downloads `xiluw/speech-coach-2b-mlx` (`898 MB`) and `senstella/parakeet-tdt-0.6b-v2-mlx` (`~2.3 GB`) once — no account needed.

### Early Beta Gatekeeper Note
Because this beta DMG is ad-hoc signed (not yet Apple notarized), macOS will show **"Apple could not verify Cue"** on first launch:

- **Option 1 (GUI):** Click **Done** → open **System Settings → Privacy & Security** → scroll to **Security** → click **Open Anyway**.
- **Option 2 (Terminal):**
  ```bash
  xattr -cr /Applications/Cue.app
  ```

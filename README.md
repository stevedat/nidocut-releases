# NidoCut — AI-Native Video & Audio Studio for macOS

> **Signed (Developer ID `9QCZ4F58K8`) & Apple Notarized** · **macOS 14.0 Sonoma+ (Apple Silicon)** · **Free Core Forever + Zero-Key Nido Suite Pro**

NidoCut is an Apple Silicon native video & audio editor engineered for local-first speed: cut on timeline, isolate speech on Apple Neural Engine, transcribe frame-accurate captions with Whisper, synthesize Vietnamese voiceovers with VieNeu-TTS, record synchronized cursor + webcam screen demos, and collaborate with AI editors cleanly offline or via NidoHub.

---

## Download Installers (v0.1.0)

This public repository hosts **verified binary installers and release manifests only** (no application source code).

| Package | Architecture | Format | Size | Direct Download |
| :--- | :--- | :--- | :---: | :--- |
| **NidoCut Installer** | Apple Silicon (`arm64`) | `.dmg` | 16.0 MB | [Download `NidoCut-mac-arm64.dmg`](https://github.com/stevedat/nidocut-releases/releases/latest/download/NidoCut-mac-arm64.dmg) |
| **NidoCut Versioned DMG** | Apple Silicon (`arm64`) | `.dmg` | 16.0 MB | [Download `NidoCut-0.1.0.dmg`](https://github.com/stevedat/nidocut-releases/releases/download/v0.1.0/NidoCut-0.1.0.dmg) |
| **NidoCut Archive** | Apple Silicon (`arm64`) | `.zip` | 15.1 MB | [Download `NidoCut-macOS-arm64.zip`](https://github.com/stevedat/nidocut-releases/releases/latest/download/NidoCut-macOS-arm64.zip) |

### Install via Homebrew

```bash
brew tap stevedat/tap
brew install --cask nidocut
```

Upgrade anytime with:

```bash
brew upgrade --cask nidocut
```

---

## Edition Tiers (No Account Required for Core)

- **Free Forever Core:** Full multi-track timeline editing, 1080p / social presets, color grading & LUTs, transitions, keyframes, Neural Engine Voice Isolation, Single Voiceover TTS, Whisper Auto Captions, Silence/Beat/Vision analysis.
- **Nido Suite Pro Unlock (`3/3` Ecosystem):** 4K & ProRes 422 HQ export, Screen Studio Pro (cursor telemetry, auto-zoom, style packs), Batch Scene Script Voiceover, and AI Editor unlock automatically when **NidoBox**, **NidoOffice**, and **SenBoard** (Team ID `9QCZ4F58K8`) are installed on your Mac — no license key or cloud login needed.

---

## Verify Checksums (`SHA256SUMS.txt`)

```text
b3ebc1f500001f23f7063e13f336e8991e894dec0db1cb0499713724af24506b  NidoCut-0.1.0.dmg
0b0f70fd0fb7d9968ef7961fb78c5f660caa04f80beee3710bab12a9020226fe  NidoCut-0.1.0-macOS-arm64.zip
b3ebc1f500001f23f7063e13f336e8991e894dec0db1cb0499713724af24506b  NidoCut-mac-arm64.dmg
b3ebc1f500001f23f7063e13f336e8991e894dec0db1cb0499713724af24506b  NidoCut-macOS-arm64.dmg
0b0f70fd0fb7d9968ef7961fb78c5f660caa04f80beee3710bab12a9020226fe  NidoCut-macOS-arm64.zip
```

```bash
shasum -a 256 -c SHA256SUMS.txt
```

---

## Documentation & Legal
- [Privacy Policy](PRIVACY.md) — Local-first processing & opt-out zero-PII diagnostics
- [Terms of Use](TERMS.md) — Proprietary software terms & edition rules
- [License Notice](LICENSE) · [Third-Party Notices](THIRD_PARTY_NOTICES.md)
- Report bugs or feature requests on [Issues](https://github.com/stevedat/nidocut-releases/issues)

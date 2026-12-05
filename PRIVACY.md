# Privacy Policy — NidoCut

Effective Date: December 5, 2026
Publisher: NIDO HOLDINGS NEXT GENERATION COMPANY LIMITED

## 1. Local-First Processing
NidoCut processes your video timelines, audio tracks, voice isolation, screen recordings, Whisper speech transcription, and VieNeu-TTS voice synthesis locally on your Mac. Your project files, media assets, transcripts, and exported videos are **never uploaded** by NidoCut to Nido Holdings servers.

If you explicitly connect an AI provider (such as NidoHub, Claude Code, Codex, or OpenAI/Gemini API keys), only the prompts and structured timeline metadata you initiate are sent directly to your configured provider.

## 2. Optional Anonymous Diagnostics & Update Checks
Direct and Homebrew editions include a daily update check (`Settings › General › Updates`) that may include non-PII diagnostic fields to improve compatibility and stability:
- Random per-install UUID (`iid`, hashed on the server using keyed `HMAC-SHA256`; never persisted in plaintext)
- Mac hardware family/identifier (e.g., `Mac15,6`, chip family, physical RAM GB, host/Rosetta architecture) and macOS version
- NidoCut version, build number, distribution channel, edition status (`Free` or `Pro`), and aggregate feature counters (`export`, `export4k`, `screenRecord`, `captions`, `voiceover`, `aiEditor`)

**What is NEVER collected:** Hardware serial numbers (`IOPlatformSerialNumber`), MAC addresses, IP addresses in the database, filenames, project contents, transcripts, or personal identities.

You can opt out at any time via **Settings › General › Updates › Share anonymous usage & device diagnostics**, or by creating `~/.config/nidocut/no-track` (emits `notrack=1`).

## 3. Nido Ecosystem Offline Verification
NidoCut verifies companion sibling apps (`NidoBox`, `NidoOffice`, `SenBoard`) locally via Apple `Security.framework` static code-signature checks (`Team ID: 9QCZ4F58K8`). No account credentials or personal data leave your Mac during this check.

## 4. Contact
Questions or issues may be reported via <https://github.com/stevedat/nidocut-releases/issues> or <https://tools.nido-holdings.com>.

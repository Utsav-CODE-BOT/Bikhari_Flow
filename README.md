# Utsav Flow (`Bikhari_Flow`)

A fast, cross-platform, local-first push-to-talk voice dictation desktop app and showcase web frontend — **reverse-engineered from Whisper Flow (Wispr Flow)** to bring system-wide voice-to-text into any app without subscriptions or vendor lock-in.

Hold **Right Alt / Right Option** (including **AltGr** on international layouts) to speak, watch live provisional words stream in a non-activating floating pill HUD, and release to automatically transcribe, clean up, and paste formatted text right at your active cursor without stealing window focus.

---

## Highlights & Architecture

### 1. Two-Model Local Speech Pipeline
- **Live Streaming Preview (`Vosk`)**: Streams low-latency provisional transcripts while you hold the hotkey (auto-downloaded and cached at `~/.cache/utsav-flow/models/vosk-model-small-en-us-0.15`). Preview text is throwaway and never injected directly.
- **Final Transcription (`faster-whisper`)**: Runs locally on CPU (`int8`, `vad_filter=False` so quiet or wireless mics aren't clipped). Supports `tiny`, `base`, `small`, and `medium` models with hot-swapping from Settings.

### 2. 3-Tier Transcript Cleanup & Hallucination Guard
After transcription, raw speech passes through a resilient cleanup pipeline (`utsav_flow/format.py`) with a **1.5× word-count hallucination guard**:
1. **Tier 1 — Groq Cloud** (`qwen/qwen3.8-27b` by default): Ultra-fast filler removal, self-correction resolution, punctuation, and capitalization.
2. **Tier 2 — Local Ollama** (`llama3.2:3b` at `http://localhost:11434` by default): Automatic local LLM fallback when offline or without a Groq key.
3. **Tier 3 — Offline Rule Engine**: Zero-dependency regex fallback that removes filler words (`um`, `uh`, `like`, `you know`), maps spoken punctuation (`comma`, `period`, `question mark`, `new line`, `open/close quote`), and fixes sentence capitalization.

### 3. Desktop Experience & Audio Resilience
- **Personal Dictionary**: Case-insensitive, word-boundary-safe replacements applied after cleanup (e.g., `"pie torch" → "PyTorch"`, `"kubernetes" → "K8s"`).
- **Resilient Audio Capture**: Opens microphones at native sample rate and channel count, downmixes stereo to mono, resamples to 16 kHz via polyphase filtering, and detects 1.5s of continuous digital silence (e.g., disconnected wireless dongle) to automatically switch to a fallback mic.
- **Non-Activating HUD & System Tray**: Native `PyObjC` HUD + `NSStatusItem` on macOS; `Tkinter` + `WS_EX_NOACTIVATE` HUD + `pystray` tray on Windows and Linux (with Wayland `evdev`/`wl-clipboard`/`wtype`/`ydotool` support).
- **4-Tab Settings Dashboard**: Manage General, Transcription, Cleanup, and Dictionary settings with dirty-state tracking, live config hot-reload, OS keychain API key storage (`keyring`), and Launch-on-Login integration.

---

## Repository Structure

```text
Bikhari_Flow/
├── desktop/                # Utsav Flow Desktop App (Python 3.10+, uv, faster-whisper, vosk)
│   ├── utsav_flow/         # Core application modules (audio, preview, transcribe, format, hud, tray, settings, ...)
│   ├── tests/              # Unit tests and smoke tests
│   └── pyproject.toml
├── frontend/               # Utsav Flow Showcase Website (Next.js 16, React 19, Tailwind CSS v4)
│   ├── app/                # Pages, metadata, global styles
│   ├── components/         # Animated Hero, VoicePanel preview, Sections, Theme & Font switchers
│   └── package.json
├── LICENSE                 # MIT License
└── README.md
```

---

## Getting Started

### Desktop App (`desktop/`)

#### Prerequisites
- **Python 3.10+** (managed automatically via [`uv`](https://docs.astral.sh/uv/))
- **Optional:** A [Groq API key](https://console.groq.com/) for Tier 1 cleanup, or [Ollama](https://ollama.com/) running locally for Tier 2 cleanup.

#### Install & Run (Windows / macOS / Linux)
```bash
cd desktop
uv sync --python 3.12
uv run utsav-flow
```

*(On Linux Wayland, also install `libportaudio2 python3-tk wl-clipboard wtype ydotool`, add your user to the `input` group, and sync with `uv sync --python 3.12 --extra wayland`.)*

#### Useful CLI Commands
```bash
# Start Utsav Flow (tray + floating HUD + global hotkey)
uv run utsav-flow

# Open the Settings dashboard standalone
uv run utsav-flow --settings

# List available microphones and sample rates
uv run utsav-flow --list-devices

# Lock to a specific microphone (index or name substring)
uv run utsav-flow --device 1
```

#### Configuration & API Keys
- **Config File:** Saved atomically at `~/.config/utsav-flow/config.json` (API keys are never written to `config.json`).
- **Groq API Key:** Resolved from the **OS Keychain** (`keyring` service `Utsav Flow`, account `groq_api_key` — configurable in **Settings → Cleanup**) or `GROQ_API_KEY` in `desktop/.env`.
- **Windows Administrator Note:** Due to Windows UIPI, pasting into elevated (Administrator) windows requires launching Utsav Flow as Administrator.

#### Running Tests
```bash
cd desktop
uv run python -m unittest discover -s tests -v
uv run python tests/format_smoke.py
```

---

### Web Frontend (`frontend/`)

```bash
cd frontend
npm install
npm run dev
```

Open `http://localhost:3000` in your browser. To build for production:

```bash
npm run build
npm run start
```

---

## License

This project is licensed under the [MIT License](LICENSE).

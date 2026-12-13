# Utsav Flow (Bikhari_Flow)

Cross-platform local push-to-talk voice dictation desktop app and showcase web frontend.

## Repository Structure

- `desktop/` — **Utsav Flow Desktop** (`utsav-flow` / `utsav_flow`): Python push-to-talk dictation app with Vosk live streaming preview, `faster-whisper` final transcription, 3-tier transcript cleanup (Groq → Ollama → offline rules), personal dictionary, and system tray/HUD.
- `frontend/` — **Utsav Flow Web** (`utsav-flow-frontend`): Next.js 16 + React 19 + Tailwind CSS v4 showcase website.

## Quick Start

### Desktop App (`desktop/`)
```powershell
cd desktop
uv sync --python 3.12
uv run utsav-flow
```
Open Settings standalone:
```powershell
uv run utsav-flow --settings
```

### Web Frontend (`frontend/`)
```powershell
cd frontend
npm install
npm run dev
```

## License

Licensed under the [MIT License](LICENSE).

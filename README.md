# VideoAnalyzer

**Drop a video. Get a transcript and an action prompt for Claude.**

A free, open-source local tool that turns any video into an AI-ready knowledge packet — transcript, key frames, and a one-click prompt you paste into [Claude](https://claude.ai) to immediately start building, learning, or creating from what you just watched.

---

## Why This Exists

You watch a TikTok about a new coding technique, an AI workflow, a design pattern. You save it. Then it sits in your camera roll and you never do anything with it.

**VideoAnalyzer closes that gap.** AirDrop your saved TikToks, screen recordings, or tutorial clips to your Mac, drop them into VideoAnalyzer, and in seconds you have:

- A full transcript of everything said in the video
- Key frames extracted at smart intervals
- A **"Copy for Claude"** button that packages the entire video into a structured prompt

Paste that prompt into Claude Code or claude.ai, and you're instantly working — building the thing shown in the video, deploying a new skill, recreating a workflow, or extracting the key ideas into notes.

### Real-World Workflow

1. Watch a TikTok showing how to build an AI agent
2. Save it to your phone, AirDrop to your Mac
3. Drop the video into VideoAnalyzer
4. Hit **"Copy for Claude"** and paste into Claude Code
5. Claude reads the transcript + every frame, understands the full context
6. Ask Claude to build it, explain it, or adapt it to your project
7. Ship it

This turns passive video consumption into active creation. Every tutorial, every demo, every "I should try that" moment becomes something you can act on in minutes.

## Features

- **100% Local** — Whisper runs on your machine (on the Apple GPU via whisper.cpp when installed). Nothing leaves your computer.
- **Thumbnails** — Visual previews in the history list so you can find videos at a glance
- **Status Tracking** — Mark videos as New, Doing It, Skipped, or Revisit Later
- **LLM-Generated Titles** — Smart headlines via local Ollama (e.g., "Build an AI Agent in 5 Minutes")
- **Whisper Model Selection** — Choose accuracy vs. speed: tiny, base, small, medium, or large
- **Copy for Claude** — One click produces a complete prompt with transcript + `read` commands for every frame
- **Zero Setup** — Single `uv run` command, no virtual environments, no build step

## Saved TikToks → R&D lessons

VideoAnalyzer can also take **links** instead of files and turn each video into a rated lesson:

- **Paste TikTok links** (one per line) or **Import TikTok data file** (TikTok → Settings → Account → Download your data →
  JSON; every Favorite/saved video is queued, 50 per import, already-saved ones skipped). Needs `brew install yt-dlp`.
  For videos that need sign-in, set `VA_YTDLP_COOKIES_BROWSER=safari` (or `chrome`). Each download is limited to one
  video and 300 MB, and yt-dlp can reach the internet only through a per-download loopback proxy that rejects non-public
  destinations. On macOS, `sandbox-exec` additionally confines yt-dlp and its children to that proxy; other platforms log
  that the unavailable sandbox wrapper was skipped while retaining the proxy check.
- **Three thumbnails** per video (15 %, 50 %, 85 %) so lessons are easy to recognise.
- **Lesson analysis by a local model** (OpenAI-compatible endpoint: Ollama, vllm-mlx, LM Studio — never a hosted API):
  lesson name, summary, key points, tools, category, and a recommendation (adopt / trial / watch / skip, value 0–10,
  where it fits your production flow, effort, steps). Thumbnails are sent as images when the model supports vision.
  Describe your current priorities, products, hardware, constraints and validation criteria in a **private** UTF-8 file
  (1–8000 characters) and point `VA_PRODUCTION_CONTEXT` at it. Do not commit private strategy to this repository.
  An explicitly configured but unreadable/invalid file leaves analysis unsuccessful rather than silently using stale context.
  Without a file, the model uses a generic, inventory-agnostic context.
  The opportunity-v1 score combines relevance (45%), potential impact (35%), feasibility (15%) and testability (5%);
  evidence credibility is rated separately. Irrelevant ideas are capped at 2/10; material blockers prevent trials.
  Promising, testable proposals are trials, not automatic adoption or deployment. Older model output without valid
  dimensions is marked as a legacy model-only score. Local metadata keeps assessment and context fingerprint;
  existing exports keep their schema and include the scoring audit trail in the recommendation rationale.
  Before enabling automatic export, evaluate with representative sources in a test environment.
  A video with **several topics** (a
  roundup, or a tip that moves on to another) becomes one lesson that covers every topic: its name lists them, the
  summary gives each at least one sentence, and the key points (up to 12) have at least one per topic.
- **Web links are checked in code, not trusted from the model** (`vet_links`): each link is its own key point at the
  end. A link in the caption, description or hashtags is kept as is; one only heard in the speech is kept with "heard
  in the video — check the spelling" if the address exists (a name lookup, two tries, nothing downloaded), otherwise it
  becomes a Google search for the name; a link mentioned nowhere (made up, or only on screen) is dropped. Points stay
  within 300 characters and never end in a cut address. Misheard names (speech-to-text writes "mu spark" for Muse Spark) are corrected only when the
  caption, hashtags or pictures show the right spelling.
- **Send to BadMonkey R&D**: exports the lesson to the BadMonkey workspace's R&D module (automatic when configured).

Settings go in the environment or `~/.video-transcriber/config.json` (Finder launches have no shell environment):

| Setting | Default |
|---|---|
| `VA_LLM_URL` / `VA_LLM_MODEL` | `http://127.0.0.1:11434/v1` / `qwen3.8:27b` |
| `VA_LLM_VISION` | `1` |
| `VA_PRODUCTION_CONTEXT` | generic, inventory-agnostic context |
| `VA_BADMONKEY_URL` / `VA_BADMONKEY_KEY` | `http://127.0.0.1:4181` / — (the workspace's `BM_RESEARCH_KEY`) |
| `VA_AUTO_EXPORT` | `1` |
| `VA_DATA_DIR` | `~/.video-transcriber` |
| `VA_WATCH_DIR` | iCloud Drive → `BadMonkey Inbox` (video files dropped there are processed, then moved to `Done`); `off` disables |
| `VA_INBOX_POLL` | `20` seconds between checks of the BadMonkey phone inbox (links shared from the iPhone) |
| `VA_PHONE_WHISPER_MODEL` | `small` when the whisper.cpp small model is installed, else `base` (phone links and watched files) |
| `VA_WHISPER_CPP_MODELS` | `~/.cache/whisper-cpp` (where `ggml-<model>.bin` files for whisper.cpp live) |

If the model is down the video is still saved; press **Re-analyse** later.

**From the phone:** links shared with the BadMonkey "Send to R&D" iPhone Shortcut wait in the workspace's phone inbox; VideoAnalyzer claims each link with its fencing token, heartbeats it every two minutes while queued or processing, and reports it as saved or failed with the same token. A `409` abandons the stale claim. Video files saved to iCloud Drive → BadMonkey Inbox are picked up too.

For the opportunity-scoring acceptance and rollout gates, see [R&D validation](docs/RD-Validation.md).

## Quick Start

### Prerequisites

Install via Homebrew:

```bash
brew install openai-whisper ffmpeg
```

Recommended (transcription on the Apple GPU, about ten times faster than the CPU Whisper on a busy Mac):

```bash
brew install whisper-cpp
mkdir -p ~/.cache/whisper-cpp
curl -L -o ~/.cache/whisper-cpp/ggml-small.bin https://huggingface.co/ggerganov/whisper.cpp/resolve/main/ggml-small.bin
```

A model is used by whisper.cpp only when its `ggml-<model>.bin` file is present; any other model falls back to the
CPU Whisper. Measured on a loaded Mac Studio, 2 minutes of speech: whisper.cpp small 12 s, CPU Whisper base 22 s,
CPU Whisper small over 10 minutes.

Optional (for smart title generation):

```bash
brew install ollama
ollama pull gemma3:4b
```

### Run

```bash
git clone https://github.com/Vault-AI-Labs/VideoAnalyzer.git
cd VideoAnalyzer
./start.sh
```

Opens at `http://localhost:7745`. Drop a video and go.

> **Note:** The app auto-discovers `ffprobe`, `ffmpeg`, and `whisper` binaries at startup, including from `/opt/homebrew/bin` and `/usr/local/bin`, and exports that PATH for child tools. This matters when launching from Finder because Whisper internally calls `ffmpeg` by name.

### macOS Desktop App

Double-click `VideoAnalyzer.app` or `VideoTranscriber.app` on your Desktop if you've built the launcher. The launcher starts the local Flask server and opens the browser.

## How It Works

1. **Upload** — Drop any video file (MP4, MOV, WebM, MKV, AVI)
2. **Analyze** — ffprobe extracts video duration
3. **Extract Audio** — ffmpeg converts audio to 16kHz mono WAV (handles all codecs reliably)
4. **Transcribe** — Whisper processes the extracted audio locally (model selectable): whisper.cpp on the Apple GPU when its model file is installed, otherwise the CPU Whisper
5. **Extract Frames** — ffmpeg pulls key frames at smart intervals:
   - Under 60s: every 3 seconds
   - 60-180s: every 10 seconds
   - Over 180s: every 20 seconds
   - Capped at 24 frames
6. **Generate Title** — Local LLM creates a 5-7 word headline
7. **Build Prompt** — Server-side construction with verified absolute frame paths
8. **Ready** — Copy for Claude, review the transcript, or browse frames

Long-running transcriptions send heartbeat events every 30s to keep the SSE connection alive — no timeouts on big videos.

## Troubleshooting

### Transcript says "Audio was present but no speech was detected"

If the video clearly has spoken audio, first make sure both tools are installed:

```bash
brew install openai-whisper ffmpeg
```

Finder-launched macOS apps do not inherit your full shell PATH. VideoAnalyzer now exports Homebrew and system binary paths before running Whisper so Whisper can find its own `ffmpeg` subprocess. If you still see this message after updating, quit the running local server and reopen the desktop app so it reloads the latest `app.py`.

### App opens but uses an old result

Processed videos are stored in `~/.video-transcriber/outputs/<job_id>/`. Results generated before a fix are not rewritten automatically; drop the source video into the app again to regenerate the transcript and frames.

## Stack

| Component | Technology |
|-----------|-----------|
| Backend | Python Flask (single file `app.py`) |
| Frontend | Vanilla HTML/JS (`templates/index.html`), no build step |
| Transcription | whisper.cpp on the Apple GPU when its model is installed; OpenAI Whisper (CPU) otherwise |
| Frame extraction | ffmpeg |
| Title generation | Ollama gemma3:4b (optional, heuristic fallback) |
| Link downloads | yt-dlp (optional) |
| Lesson analysis | Any local OpenAI-compatible model (optional; default Ollama `qwen3.8:27b`) |
| Dependencies | `uv run --with flask` (zero venv) |

## API

| Method | Path | Purpose |
|--------|------|---------|
| GET | `/` | Web UI |
| POST | `/api/upload` | Upload video, returns `job_id` |
| GET | `/api/stream/<job_id>` | SSE processing progress |
| GET | `/api/frames/<job_id>/<file>` | Serve extracted frame |
| GET | `/api/history` | List past transcriptions |
| PUT | `/api/status/<job_id>` | Update item status |
| POST | `/api/ingest-url` | Queue links: `{"url": "one or more links", "model": "base"}` |
| POST | `/api/import-tiktok` | Queue saved videos from TikTok's data-download JSON (multipart `file`) |
| GET | `/api/queue` | Jobs waiting for download |
| GET | `/api/thumbs/<job_id>/<file>` | Serve a thumbnail |
| POST | `/api/analyze/<job_id>` | Re-run the local model on a saved transcript |
| POST | `/api/export/<job_id>` | Send the lesson to BadMonkey R&D |
| GET | `/api/health` | Tools present, queue, disk, model and export settings (used by health agents) |

The web API accepts only `Host: localhost:<port>` or `Host: 127.0.0.1:<port>`. Mutating browser requests must have a
matching `Origin`. Local agents without an Origin must send `X-VideoAnalyzer-Token`, read from
`~/.video-transcriber/token`; VideoAnalyzer creates that file with mode `0600` when it is missing.

## Project Structure

```
~/.video-transcriber/           # Runtime data
  ├── port                      # Current port
  ├── token                     # Local agent API token (mode 0600)
  ├── uploads/                  # Temporary (deleted after processing)
  ├── config.json               # Optional settings (see above)
  └── outputs/<job_id>/         # Persisted results
      ├── metadata.json         # All job data + Claude prompt, source, analysis, export state
      ├── thumbs/thumb_*.jpg    # Three lesson thumbnails
      ├── transcript.txt        # Clean transcript
      └── frames/frame_*.jpg    # Extracted key frames
```

## Contributing

PRs welcome. Keep it simple — `app.py` is the Flask app; `research.py` holds the optional links/analysis/export add-on,
and `research_egress.py` is the download-only loopback proxy.
Tests: `uv run --with flask python -m unittest discover -s tests`.

## License

MIT

---

Built by [VaultAI](https://vaultai.us)

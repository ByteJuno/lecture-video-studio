# Lecture Video Studio · 录课视频工坊

[简体中文](README.md) | **English**

Turn **slides (PDF/PPTX) + a written lecture script** into a **narrated, subtitled lecture video using a cloned voice**. Everything runs locally on your own GPU with zero cloud API calls.

![Studio page](docs/screenshot-make.png)

## Features

- **Per-slide narration & automatic page turns**: Narrates each slide's script and aligns slide transitions precisely with the voiceover.
- **Voice cloning**: Upload a clean 15–30 second recording to teach with that voice. The server automatically extracts complete sentences and transcribes the prompt text.
- **Two TTS engines**: Switch in the web UI between [CosyVoice3](https://github.com/FunAudioLLM/CosyVoice) (fast and stable) and [VoxCPM2](https://github.com/OpenBMB/VoxCPM) (48 kHz, higher fidelity), with per-engine parameters.
- **Zero-typo subtitles**: Subtitles are generated directly from your written script rather than ASR, avoiding recognition typos. Long sentences split cleanly on punctuation; output as burned-in subtitles, toggleable soft subtitles, and standalone `.srt`.
- **Pronunciation & phrasing rules**: Map `"source term → spoken form"` using homophones to fix Chinese polyphones or adjust phrasing, plus automatic Chinese reading for numbers, units, and dates. Shared rules apply team-wide with per-rule toggles (including built-in rules for reading `"调"` as *tiáo*). Rules alter speech synthesis only while subtitles preserve the original text; both engines share the same pipeline, offer a highlighted pre-generation preview (flagging unused rules), and snapshot rules with each job for reproducible retries.
- **Self-hosted web app for teams**: Colleagues on the LAN can open it in any browser. Jobs queue sequentially so only one task occupies the GPU at a time and VRAM is freed upon completion.
- **Live-recording ASR subtitles**: Automatically transcribe human-recorded lectures with word-level timestamps using [Qwen3-ASR](https://github.com/QwenLM/Qwen3-ASR).

| Voice Library | Generated Video (Burned-in Subtitles) |
|---|---|
| ![Voice Library](docs/screenshot-voices.png) | ![Video Player](docs/screenshot-player.png) |

## Benchmarks (RTX 5070 Ti 16 GB)

| | CosyVoice3 | VoxCPM2 |
|---|---|---|
| Generation time for a 45-min lecture | ~21 min | ~0.5× video duration + ~1 min model load |
| Peak VRAM | ~3–4 GB | ~6 GB |
| Mispronunciation rate (ASR back-check vs. script; 3 slides / 404 chars) | 0.25% | 0% (at 0.9× speed) |
| Speech rate | In-model speed control (0.85 recommended) | Post-synthesis time-stretch (0.9 recommended) |

## Installation

Requirements: Linux, NVIDIA GPU (≥ 10 GB VRAM recommended, driver supporting CUDA 12.8), [Miniconda](https://docs.conda.io/en/latest/miniconda.html), `git`, and the following system packages:

```bash
sudo apt install poppler-utils fonts-noto-cjk      # PDF rendering and CJK subtitle fonts
sudo apt install libreoffice-impress               # Optional: needed for direct .pptx uploads
```

Then install and start:

```bash
git clone https://github.com/ByteJuno/lecture-video-studio.git
cd lecture-video-studio
./install.sh          # In mainland China, use ./install.sh --cn (Tsinghua conda / Aliyun pip mirrors)
./run.sh start        # Open http://<server-ip>:8095 (password is printed by install.sh or stored in .env)
```

`install.sh` creates three Python environments inside the repository directory and downloads four models from ModelScope (~15 GB total):

| Environment | Purpose |
|---|---|
| `envs/main` | CosyVoice3 + web server, includes `torch 2.7.1 (cu128)` and `ffmpeg` with `libass` |
| `envs/voxcpm` | VoxCPM2, layered on top of `envs/main` sharing PyTorch |
| `envs/asr` | Qwen3-ASR, same shared PyTorch setup |

> Three environments are separated due to dependency conflicts (e.g., `qwen-asr` pins `transformers 4.57` while VoxCPM2 requires `gradio 6`). `--system-site-packages` reuses `envs/main`'s PyTorch without downloading it three times.

Start on boot by adding `@reboot /path/to/lecture-video-studio/run.sh start` to `crontab -e`.

## Usage

### Web UI

1. **Upload materials**: Exporting slides to PDF from PowerPoint/WPS is recommended. Write the script following the format below. The web UI validates headings, slide numbers, and estimates video duration immediately.
2. **Voice & engine**: Select a voice (or add one in the Voice Library), pick an engine, and set speech rate.
3. **Pronunciation & phrasing**: Toggle entries under **Shared Pronunciation Rules**, enter one-off overrides under **Job-Specific Rules**, and click **Check Reading** to preview the final spoken text.
4. **Output**: Optionally render just a few slides first to audition; choose burned-in subtitles, soft subtitles, or `.srt` only.

### Pronunciation & Phrasing Pipeline

Before TTS synthesis, text passes through **Pronunciation Rules (shared + job-specific) → Chinese Number & Unit Normalization**. Text produced by a pronunciation rule is not rewritten by number normalization, so explicit rules always win. The preview highlights both types of edits in distinct colors with hover-to-view originals, and shows match counts next to each shared rule.

#### Pronunciation Rules

Two scopes are supported:

- **Shared rules**: Stored in the server data directory (`pronunciation-rules.json`) and shared across the team. Individual rules can be toggled, edited, deleted, or added from the UI. Built-in presets handle reading `"调"` as *tiáo* (`调 → 条`, or pinyin *tiáo* in CosyVoice) with exceptions (`强调`, `调度`, `对调`) disabled by default — toggle them on for control/electronics courses and add custom exceptions as needed.
- **Job-specific rules**: Apply only to the current run and override shared rules for the same source term.

When a job is submitted, the active shared rules and job-specific rules are snapshotted with the job so later edits to shared rules never affect queued jobs or retries.

One rule per line using `=>` or `→` (blank lines and `#` comments are ignored):

```text
调参 => 条参
我们 => 咱们
2026年 => 二零二六年
```

Rules alter only the text sent to the TTS model; subtitles keep the original text (`调参`, `我们`, `2026年`). Both engines work best with Chinese homophones or explicit Chinese readings — raw pinyin may be read aloud as English letters. Always audition a couple of slides first.

Rules apply across all selected pages, are case-sensitive, prefer longest-match at each position, and perform single-pass replacement (no cascading rewrites). Use multi-character phrases rather than single characters when context matters. Up to 100 shared rules and 100 job-specific rules are allowed with unique source terms; mapping a term to itself locks its default reading (e.g., `强调 => 强调`).

Preview flags any job-specific rules that had zero matches in the selected pages (usually a typo, case mismatch, or out-of-range page).

#### Chinese Number & Unit Reading

Enabled by default (fixes cases where VoxCPM2 misreads strings like `12.5m/s`). Normalizes expressions like `2026年`, `3.7V`, `5%`, `-10℃`, and `9:30` into spoken Chinese consistently across both engines via [WeTextProcessing](https://github.com/wenet-e2e/WeTextProcessing). Digit-by-digit model codes (e.g., `2212` motor, `COM3`) may otherwise be read as cardinals — add a rule like `2212 => 二二一二` to override.

Requires two FST rule files under `models/wetext-zh-tn/`, automatically extracted from the `WeTextProcessing` wheel by `install.sh`. If missing, the checkbox is disabled without affecting other features.

#### CLI Pronunciation Flags

The CLI does not load shared web rules. Save rules to a UTF-8 file and pass `--pronunciation rules.txt`; pass `--numbers` for number normalization, and `--tiao` (or put it in your rules file) for the `"调"` preset.

### Script Format

> Note: The parser matches the Chinese section headers (`## P01｜...`, `### 口播正文`, `### 过渡`) shown below.

```markdown
# 第1讲｜课程名称

## P01｜封面                ← Slide number (uses full-width "｜")
### 口播正文                ← Spoken narration
同学们好，欢迎来到本课程的第一讲。
### 讲解提示（不朗读）        ← Other subsections are ignored
封面停留即可。
### 过渡                    ← Spoken transition
先看一下今天的路线图。
```

See [`examples/demo.md`](examples/demo.md) and [`examples/demo.pdf`](examples/demo.pdf) for a complete example, and [`web/template.md`](web/template.md) for the starter template.

### CLI Usage

```bash
# Generate a lecture video
envs/main/bin/python lvs/make_video.py --script examples/demo.md --slides examples/demo.pdf \
    --voice-wav ref.wav --voice-text ref.txt --out demo --out-dir output [--engine voxcpm] [--pages 1-2]

# Extract a voice prompt from a recording (auto-picks a 12–28s sentence, writes prompt.wav / prompt.txt)
envs/asr/bin/python lvs/voice_prep.py recording.mp4 my_voice/

# Transcribe a human-recorded lecture into subtitles (add --burn to hardcode subtitles)
envs/asr/bin/python lvs/transcribe.py lecture.mp4 --terms "TechnicalTerm,PX4"
```

## Configuration

All configuration lives in `.env` at the repository root (template: [`.env.example`](.env.example)):

| Variable | Description |
|---|---|
| `LVS_PASSWORD` | Shared web UI access password |
| `LVS_HOST` / `LVS_PORT` | Bind address (default `0.0.0.0:8095`; set `127.0.0.1` for local-only access) |
| `LVS_DATA` | Job and voice data directory (default `data/`) |
| `LVS_BUILTIN_VOICE_*` | Optional built-in voice (name, reference audio, transcript) |
| `LVS_PY_*` / `LVS_*_MODEL` | Custom paths for pre-installed Python environments and models |

## Project Layout

```text
lvs/                 Core scripts shared by CLI and web UI
  make_video.py      Slides + script → TTS → video + subtitles
  burn.py            Subtitle line wrapping and burning (ASS, white text on translucent bar)
  voice_prep.py      Reference recording → voice prompt sample
  transcribe.py      ASR subtitle generation
  qasr.py script.py slides.py config.py
  pronunciation.py   Pronunciation pipeline (custom rules, "调", numbers) & preview
  number_reading.py  Chinese number and unit normalization
web/                 Web app (FastAPI + single-page frontend)
examples/            Sample slides and script
install.sh run.sh .env.example
```

## Testing

No GPU or model weights required:

```bash
python -m pip install -r tests/requirements.txt
python -m unittest discover -s tests -v
```

Unit tests cover rule matching, API validation, job persistence and retries, engine text inputs, and subtitle preservation. Real audio pronunciation should still be auditioned on a GPU host.

## Notes & Caveats

- **Obtain consent before cloning a voice.** The upload UI requires checking a consent confirmation, though the app cannot verify it technically. Only clone your own voice or voices you are authorized to use, and never impersonate others.
- **Intended for trusted LAN / intranet use only.** Authentication is a single shared password with no HTTPS and no per-user isolation — all users share the job queue and voice library and can download or delete items. Do not expose directly to the public internet.
- `.pptx` uploads are converted via LibreOffice, so fonts and layouts may differ slightly from PowerPoint; animations are flattened to each slide's final state.
- Tested end-to-end on Ubuntu 22.04 + RTX 5070 Ti (16 GB). `install.sh` reflects the setup steps on that machine and has not yet been run from scratch on a clean host; issues are welcome.

## Acknowledgements & Licenses

This codebase is licensed under the [MIT + NO CLAUDE License (MITNC-1.0)](LICENSE). Third-party models and tools have their own licenses — please review before use:

- [CosyVoice](https://github.com/FunAudioLLM/CosyVoice) / Fun-CosyVoice3-0.5B: Apache-2.0 code; see model card for weights
- [VoxCPM2](https://github.com/OpenBMB/VoxCPM): Apache-2.0
- [Qwen3-ASR / Qwen3-ForcedAligner](https://github.com/QwenLM/Qwen3-ASR): Apache-2.0
- [FFmpeg](https://ffmpeg.org/), [libass](https://github.com/libass/libass), [Poppler](https://poppler.freedesktop.org/), [LibreOffice](https://www.libreoffice.org/)

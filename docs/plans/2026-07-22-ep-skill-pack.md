# EP Skill Pack Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build 4 self-use Claude Code skills (image-openai / image-gemini / video-veo / audio-openai) that call official OpenAI + Google APIs via official SDKs, installed globally under `~/.claude/skills/`.

**Architecture:** Each skill = `SKILL.md` + `references/{api-summary,endpoint-index}.md` + `scripts/{healthcheck,example_call,_common}.py` (video-veo adds `poll_task.py`). A shared `lib/_common.py` (env reading, save-to-disk, base_url override) is synced into every skill's `scripts/`. Scripts default to `--dry-run` (print request, no network); `--live` makes real calls. Pure helpers are unit-tested; API scripts are verified by dry-run output then live end-to-end.

**Tech Stack:** Python 3.10+, `openai` SDK, `google-genai` SDK, `pytest` (dev only), `httpx` (transitive via SDKs).

## Global Constraints

- Python 3.10+ required; deps pinned in `requirements.txt`: `openai>=1.50`, `google-genai>=1.0`, `pytest>=8.0` (dev).
- Two env vars hold the official keys: `OPENAI_API_KEY`, `GEMINI_API_KEY`.
- Base URLs are the official endpoints by default; overridable via `OPENAI_BASE_URL` / `GEMINI_BASE_URL` env (reverse-proxy hook, cost-free).
- Scripts **never print** the API key (dry-run redacts `Authorization`).
- `--dry-run` is the default for every networked script; `--live` is opt-in.
- Generated artifacts save to each skill's `outputs/` directory; that dir is gitignored.
- Commits are frequent, one logical change each, message + `Co-Authored-By: Claude <noreply@anthropic.com>`.

## Research Notes (authoritative for this plan)

- **Gemini image**: use Interactions API `client.interactions.create(model="gemini-3.1-flash-image", input=..., response_format={"type":"image","aspect_ratio":...,"image_size":...})`; image bytes via `interaction.output_image.data` (base64). Aspect ratios valid: 1:1, 16:9, 9:16, 3:2, 2:3, 4:3, 3:4, 4:5, 5:4, 21:9. `image_size`: "1K" default, also "2K","4K" (uppercase K). Models: `gemini-3.1-flash-image` (default), `gemini-3-pro-image` (premium). `gemini-2.5-flash-image` is legacy — do not use as default.
- **OpenAI image**: `client.images.generate(model="gpt-image-1", prompt=, size=, quality=)` → `.data[0].b64_json`. edit: `client.images.edit(model="gpt-image-1", image=<bytes/file>, mask=<optional>, prompt=)`. sizes: 1024x1024, 1024x1536, 1536x1024, auto. quality: low/medium/high/auto.
- **OpenAI TTS**: `client.audio.speech.create(model="gpt-4o-mini-tts", voice=, input=, response_format="mp3", instructions=<optional>)` → `.content` (bytes). voices: alloy, echo, fable, onyx, nova, shimmer, coral, sage, ash, ballad.
- **OpenAI Whisper**: `client.audio.transcriptions.create(model="whisper-1", file=(<name>, <bytes>, <mime>))` → `.text`.
- **Veo**: most-likely `client.models.generate_videos(model="veo-3.0-generate-001", prompt=...)` returns a long-running operation; poll with `client.operations.get(operation)` until `operation.done`; retrieve video bytes from the operation response. **This API surface is the least certain** — the task verifies it live and adjusts to the actual response shape.

## File Structure

```
ep-skill-pack/
├── requirements.txt
├── .gitignore
├── lib/
│   └── _common.py            # single source of shared helpers
├── tests/
│   └── test_common.py        # unit tests for _common.py
├── scripts/
│   └── sync_common.py        # copies lib/_common.py into each skill's scripts/
├── docs/
│   ├── specs/2026-07-22-ep-skill-pack-design.md
│   └── plans/2026-07-22-ep-skill-pack.md   (this file)
├── image-openai/
│   ├── SKILL.md
│   ├── references/{api-summary.md, endpoint-index.md}
│   ├── scripts/{healthcheck.py, example_call.py, _common.py}
│   └── outputs/   (gitignored)
├── audio-openai/   (same shape)
├── image-gemini/   (same shape)
└── video-veo/      (same shape + scripts/poll_task.py)
```

---

### Task 1: Project skeleton, deps, shared `_common.py` (TDD)

**Files:**
- Create: `requirements.txt`, `.gitignore`
- Create: `lib/_common.py`
- Test: `tests/test_common.py`
- Create: `scripts/sync_common.py`

**Interfaces:**
- Produces: `_common.require_env(name)->str`, `_common.optional_env(name, default)->str`, `_common.save_bytes(data, suffix, outputs_dir=None)->Path`, `_common.save_b64(b64, suffix, outputs_dir=None)->Path`, `_common.OUTPUTS_DIR`.

- [ ] **Step 1: Write failing tests for `_common`**

Create `tests/test_common.py`:
```python
import base64
import sys
from pathlib import Path

import pytest

sys.path.insert(0, str(Path(__file__).resolve().parent.parent / "lib"))
import _common  # noqa: E402


def test_require_env_missing_exits_2(monkeypatch):
    monkeypatch.delenv("FOO_KEY", raising=False)
    with pytest.raises(SystemExit) as exc:
        _common.require_env("FOO_KEY")
    assert exc.value.code == 2


def test_require_env_present_returns_value(monkeypatch):
    monkeypatch.setenv("FOO_KEY", "abc")
    assert _common.require_env("FOO_KEY") == "abc"


def test_optional_env_default(monkeypatch):
    monkeypatch.delenv("MAYBE", raising=False)
    assert _common.optional_env("MAYBE", "def") == "def"


def test_optional_env_override(monkeypatch):
    monkeypatch.setenv("MAYBE", "x")
    assert _common.optional_env("MAYBE", "x-default") == "x"


def test_save_bytes_writes_file(tmp_path):
    p = _common.save_bytes(b"hello", ".txt", outputs_dir=tmp_path)
    assert p.exists()
    assert p.read_bytes() == b"hello"
    assert p.suffix == ".txt"


def test_save_b64_decodes(tmp_path):
    p = _common.save_b64(base64.b64encode(b"world").decode(), ".bin", outputs_dir=tmp_path)
    assert p.read_bytes() == b"world"
    assert p.suffix == ".bin"


def test_save_bytes_creates_missing_dir(tmp_path):
    target = tmp_path / "nested" / "deep"
    p = _common.save_bytes(b"x", ".dat", outputs_dir=target)
    assert p.exists()
    assert p.parent == target
```

- [ ] **Step 2: Run test to verify it fails**

Run: `cd E:/test--/ep-skill-pack && python -m pytest tests/test_common.py -v`
Expected: FAIL / collection error — `No module named '_common'`.

- [ ] **Step 3: Implement `lib/_common.py`**

```python
"""Shared helpers for ep-skill-pack skill scripts.

This single source is synced into every skill's scripts/_common.py by
scripts/sync_common.py. Keep it dependency-free (stdlib only).
"""
from __future__ import annotations

import base64
import os
import sys
import time
from pathlib import Path

# outputs/ lives next to the skill root (parent of scripts/).
OUTPUTS_DIR = Path(__file__).resolve().parent.parent / "outputs"


def require_env(name: str) -> str:
    """Return env var or exit with code 2 and a clear message if missing."""
    value = os.getenv(name)
    if not value:
        sys.stderr.write(f"missing required environment variable: {name}\n")
        raise SystemExit(2)
    return value


def optional_env(name: str, default: str) -> str:
    """Return env var if set and non-empty, else default."""
    value = os.getenv(name)
    return value if value else default


def save_bytes(data: bytes, suffix: str, outputs_dir: Path | None = None) -> Path:
    """Write bytes to outputs/ with a timestamped name; return the path."""
    target = outputs_dir or OUTPUTS_DIR
    target.mkdir(parents=True, exist_ok=True)
    stamp = time.strftime("%Y%m%d-%H%M%S")
    uniq = int(time.time() * 1000) % 100000
    path = target / f"output-{stamp}-{uniq:05d}{suffix}"
    path.write_bytes(data)
    return path


def save_b64(b64_text: str, suffix: str, outputs_dir: Path | None = None) -> Path:
    """Decode a base64 string and save it; return the path."""
    return save_bytes(base64.b64decode(b64_text), suffix, outputs_dir)
```

- [ ] **Step 4: Run tests to verify they pass**

Run: `cd E:/test--/ep-skill-pack && python -m pytest tests/test_common.py -v`
Expected: PASS (7 passed).

- [ ] **Step 5: Write `scripts/sync_common.py`**

```python
#!/usr/bin/env python3
"""Copy lib/_common.py into every skill's scripts/ directory."""
from __future__ import annotations

import shutil
from pathlib import Path

ROOT = Path(__file__).resolve().parent.parent
SRC = ROOT / "lib" / "_common.py"
SKILLS = ["image-openai", "audio-openai", "image-gemini", "video-veo"]


def main() -> int:
    for skill in SKILLS:
        dst = ROOT / skill / "scripts" / "_common.py"
        dst.parent.mkdir(parents=True, exist_ok=True)
        shutil.copyfile(SRC, dst)
        print(f"synced -> {dst.relative_to(ROOT)}")
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

- [ ] **Step 6: Write `requirements.txt`**

```
openai>=1.50
google-genai>=1.0
pytest>=8.0
```

- [ ] **Step 7: Write `.gitignore`**

```
__pycache__/
*.pyc
*.pyo
.DS_Store
.env
.env.local
*/outputs/
```

- [ ] **Step 8: Run sync + compile check + commit**

Run:
```bash
cd E:/test--/ep-skill-pack
python -m pip install -r requirements.txt
python scripts/sync_common.py
python -m py_compile lib/_common.py scripts/sync_common.py image-openai/scripts/_common.py
```
Expected: sync prints 4 lines; compile exits 0.
```bash
git add requirements.txt .gitignore lib/ tests/ scripts/ image-openai/scripts/_common.py audio-openai/scripts/_common.py image-gemini/scripts/_common.py video-veo/scripts/_common.py
git commit -m "feat: project skeleton, shared _common helpers, sync script" -m "Co-Authored-By: Claude <noreply@anthropic.com>"
```

---

### Task 2: `image-openai` skill (gpt-image-1 generate + edit)

**Files:**
- Create: `image-openai/SKILL.md`
- Create: `image-openai/references/api-summary.md`, `image-openai/references/endpoint-index.md`
- Create: `image-openai/scripts/healthcheck.py`, `image-openai/scripts/example_call.py`
- (_common.py already synced into `image-openai/scripts/` by Task 1.)

**Interfaces:**
- Consumes: `_common.require_env`, `_common.optional_env`, `_common.save_b64` (from Task 1).
- Produces: a runnable `example_call.py` that on `--live` writes a PNG to `image-openai/outputs/`.

- [ ] **Step 1: Write `healthcheck.py`**

```python
#!/usr/bin/env python3
"""image-openai healthcheck. Defaults to dry-run."""
from __future__ import annotations

import argparse

from openai import OpenAI

DEFAULT_BASE_URL = "https://api.openai.com/v1"


def main() -> int:
    parser = argparse.ArgumentParser(description="image-openai healthcheck")
    mode = parser.add_mutually_exclusive_group()
    mode.add_argument("--dry-run", action="store_true", default=True)
    mode.add_argument("--live", action="store_true")
    args = parser.parse_args()

    import _common
    key = _common.require_env("OPENAI_API_KEY")
    base_url = _common.optional_env("OPENAI_BASE_URL", DEFAULT_BASE_URL)
    print(f"OPENAI_API_KEY is set (len={len(key)})")
    print(f"base_url: {base_url}")
    print("healthcheck target: GET {base_url}/models".format(base_url=base_url))
    if not args.live:
        print("dry-run: network request skipped")
        return 0
    client = OpenAI(api_key=key, base_url=base_url)
    try:
        client.models.retrieve("gpt-image-1")
    except Exception as exc:  # noqa: BLE001
        print(f"network check failed: {exc}", flush=True)
        return 1
    print("OK: reached OpenAI")
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

- [ ] **Step 2: Write `example_call.py`**

```python
#!/usr/bin/env python3
"""image-openai example call. Defaults to dry-run; --live generates a PNG."""
from __future__ import annotations

import argparse

from openai import OpenAI

DEFAULT_BASE_URL = "https://api.openai.com/v1"
MODEL = "gpt-image-1"
PROMPT = "A minimal app icon: a stylized 'ep' monogram on deep blue, flat vector style"
SIZE = "1024x1024"
QUALITY = "medium"


def main() -> int:
    parser = argparse.ArgumentParser(description="image-openai example call")
    mode = parser.add_mutually_exclusive_group()
    mode.add_argument("--dry-run", action="store_true", default=True)
    mode.add_argument("--live", action="store_true")
    parser.add_argument("--prompt", default=PROMPT)
    parser.add_argument("--size", default=SIZE, choices=["1024x1024", "1024x1536", "1536x1024", "auto"])
    parser.add_argument("--quality", default=QUALITY, choices=["low", "medium", "high", "auto"])
    args = parser.parse_args()

    import _common
    key = _common.require_env("OPENAI_API_KEY")
    base_url = _common.optional_env("OPENAI_BASE_URL", DEFAULT_BASE_URL)

    print("LIVE RUN" if args.live else "DRY RUN")
    print(f"POST {base_url}/v1/images/generations")
    print(f"model: {MODEL}")
    print(f"size: {args.size} | quality: {args.quality}")
    print(f"prompt: {args.prompt}")
    if not args.live:
        print("dry-run: network request skipped")
        return 0

    client = OpenAI(api_key=key, base_url=base_url)
    result = client.images.generate(model=MODEL, prompt=args.prompt, size=args.size, quality=args.quality)
    b64 = result.data[0].b64_json
    if not b64:
        print("error: response had no b64_json", flush=True)
        return 1
    path = _common.save_b64(b64, ".png")
    print(f"saved: {path}")
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

- [ ] **Step 3: Compile + dry-run check**

Run:
```bash
cd E:/test--/ep-skill-pack
python -m py_compile image-openai/scripts/healthcheck.py image-openai/scripts/example_call.py
python image-openai/scripts/example_call.py --dry-run
```
Expected: compile exits 0; dry-run prints DRY RUN + the model/prompt without errors and exits 0 (requires `OPENAI_API_KEY` set, even for dry-run, to validate config).

- [ ] **Step 4: Write `SKILL.md`**

```markdown
---
name: image-openai
description: Use when the user wants to generate or edit an image with OpenAI's gpt-image-1 via the official OpenAI API.
version: 0.1.0
license: MIT
metadata:
  provider: OpenAI (official)
  base_url: https://api.openai.com/v1
  category: image
  required_env:
    - OPENAI_API_KEY
  models:
    - gpt-image-1
---

# OpenAI Image (gpt-image-1)

## Overview
Generate or edit images with `gpt-image-1` through the official OpenAI API. Base URL is `https://api.openai.com/v1` (override with `OPENAI_BASE_URL`). Auth: `Authorization: Bearer $OPENAI_API_KEY`.

## When to Use
- User asks to generate an image from a text prompt.
- User asks to edit an existing image (with or without a mask).
- Use the default `--dry-run` to preview the request; use `--live` only when the prompt is confirmed.

## Authentication
- Env var: `OPENAI_API_KEY`. Never log it.

## Endpoints
| Method | Path | Key params | Returns |
|---|---|---|---|
| POST | `/v1/images/generations` | model=`gpt-image-1`, prompt, size, quality | `data[].b64_json` |
| POST | `/v1/images/edits` | model=`gpt-image-1`, image, mask?, prompt | `data[].b64_json` |

## Parameters
- size: `1024x1024`, `1024x1536`, `1536x1024`, `auto`
- quality: `low` | `medium` | `high` | `auto`

## Workflow
1. Confirm the prompt and desired size/quality with the user.
2. Run `python scripts/example_call.py --dry-run` to preview.
3. Run `python scripts/example_call.py --live --prompt "..." --size 1024x1024 --quality medium`.
4. **Save the generated PNG (already written to `outputs/`) and report the local file path to the user.**

## Errors
| Code | Meaning | Recovery |
|---|---|---|
| 401 | bad/missing key | set OPENAI_API_KEY |
| 400 | bad size/quality/prompt | fix params |
| 429 | rate limit | back off |
| 5xx | OpenAI outage | retry |

## Verify
- `python scripts/healthcheck.py --dry-run`
- `python scripts/healthcheck.py --live`
```

- [ ] **Step 5: Write `references/api-summary.md` and `references/endpoint-index.md`**

`references/api-summary.md`:
```markdown
# image-openai API summary
- Provider: OpenAI (official), base https://api.openai.com/v1
- Auth: Bearer $OPENAI_API_KEY
- Model: gpt-image-1 (returns b64_json)
- Sizes: 1024x1024, 1024x1536, 1536x1024, auto
- Quality: low/medium/high/auto
- Env override: OPENAI_BASE_URL
```

`references/endpoint-index.md`:
```markdown
# image-openai endpoints

## POST /v1/images/generations
Body: {"model":"gpt-image-1","prompt":"...","size":"1024x1024","quality":"medium"}
Resp: {"data":[{"b64_json":"..."}]}

## POST /v1/images/edits
Multipart: model, image (file), mask (file, optional), prompt, size
Resp: {"data":[{"b64_json":"..."}]}
```

- [ ] **Step 6: Live verify (requires OPENAI_API_KEY) + commit**

Run:
```bash
cd E:/test--/ep-skill-pack
python image-openai/scripts/healthcheck.py --live
python image-openai/scripts/example_call.py --live
ls image-openai/outputs/
```
Expected: healthcheck prints "OK: reached OpenAI"; example_call prints `saved: <...>/outputs/output-*.png`; the PNG exists.
```bash
git add image-openai/SKILL.md image-openai/references image-openai/scripts/healthcheck.py image-openai/scripts/example_call.py
git commit -m "feat: image-openai skill (gpt-image-1 generate)" -m "Co-Authored-By: Claude <noreply@anthropic.com>"
```

---

### Task 3: `audio-openai` skill (TTS + Whisper)

**Files:**
- Create: `audio-openai/SKILL.md`
- Create: `audio-openai/references/api-summary.md`, `audio-openai/references/endpoint-index.md`
- Create: `audio-openai/scripts/healthcheck.py`, `audio-openai/scripts/example_call.py`

**Interfaces:**
- Consumes: `_common.require_env`, `_common.optional_env`, `_common.save_bytes`.
- Produces: runnable TTS (mp3) + STT (text) example.

- [ ] **Step 1: Write `healthcheck.py`**

```python
#!/usr/bin/env python3
"""audio-openai healthcheck. Defaults to dry-run."""
from __future__ import annotations

import argparse

from openai import OpenAI

DEFAULT_BASE_URL = "https://api.openai.com/v1"


def main() -> int:
    parser = argparse.ArgumentParser(description="audio-openai healthcheck")
    mode = parser.add_mutually_exclusive_group()
    mode.add_argument("--dry-run", action="store_true", default=True)
    mode.add_argument("--live", action="store_true")
    args = parser.parse_args()

    import _common
    key = _common.require_env("OPENAI_API_KEY")
    base_url = _common.optional_env("OPENAI_BASE_URL", DEFAULT_BASE_URL)
    print(f"OPENAI_API_KEY is set (len={len(key)})")
    print(f"base_url: {base_url}")
    if not args.live:
        print("dry-run: network request skipped")
        return 0
    client = OpenAI(api_key=key, base_url=base_url)
    try:
        client.models.retrieve("whisper-1")
    except Exception as exc:  # noqa: BLE001
        print(f"network check failed: {exc}", flush=True)
        return 1
    print("OK: reached OpenAI")
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

- [ ] **Step 2: Write `example_call.py` (TTS + STT in one file, `--mode tts|stt`)**

```python
#!/usr/bin/env python3
"""audio-openai example: TTS (text->mp3) or STT (audio->text). Defaults to dry-run."""
from __future__ import annotations

import argparse

from openai import OpenAI

DEFAULT_BASE_URL = "https://api.openai.com/v1"
TTS_MODEL = "gpt-4o-mini-tts"
STT_MODEL = "whisper-1"
DEFAULT_TEXT = "Hello from the ep skill pack."
DEFAULT_VOICE = "alloy"


def run_tts(client, text, voice) -> int:
    import _common
    print(f"TTS model={TTS_MODEL} voice={voice}")
    print(f"text: {text}")
    resp = client.audio.speech.create(model=TTS_MODEL, voice=voice, input=text, response_format="mp3")
    path = _common.save_bytes(resp.content, ".mp3")
    print(f"saved: {path}")
    return 0


def run_stt(client, audio_path) -> int:
    from pathlib import Path
    p = Path(audio_path)
    if not p.exists():
        print(f"error: audio file not found: {audio_path}", flush=True)
        return 1
    mime = "audio/mpeg" if p.suffix.lower() in (".mp3", ".mpeg") else "audio/wav"
    print(f"STT model={STT_MODEL} file={audio_path} mime={mime}")
    with p.open("rb") as fh:
        transcript = client.audio.transcriptions.create(model=STT_MODEL, file=(p.name, fh, mime))
    print("transcript: " + (transcript.text or ""))
    return 0


def main() -> int:
    parser = argparse.ArgumentParser(description="audio-openai example call")
    mode = parser.add_mutually_exclusive_group()
    mode.add_argument("--dry-run", action="store_true", default=True)
    mode.add_argument("--live", action="store_true")
    parser.add_argument("--mode", choices=["tts", "stt"], default="tts")
    parser.add_argument("--text", default=DEFAULT_TEXT)
    parser.add_argument("--voice", default=DEFAULT_VOICE)
    parser.add_argument("--audio", default="input.mp3")
    args = parser.parse_args()

    import _common
    key = _common.require_env("OPENAI_API_KEY")
    base_url = _common.optional_env("OPENAI_BASE_URL", DEFAULT_BASE_URL)

    print("LIVE RUN" if args.live else "DRY RUN")
    print(f"base_url: {base_url}")
    if args.mode == "tts":
        print(f"TTS: model={TTS_MODEL} voice={args.voice} text={args.text}")
    else:
        print(f"STT: model={STT_MODEL} file={args.audio}")
    if not args.live:
        print("dry-run: network request skipped")
        return 0

    client = OpenAI(api_key=key, base_url=base_url)
    if args.mode == "tts":
        return run_tts(client, args.text, args.voice)
    return run_stt(client, args.audio)


if __name__ == "__main__":
    raise SystemExit(main())
```

- [ ] **Step 3: Compile + dry-run check**

Run:
```bash
cd E:/test--/ep-skill-pack
python -m py_compile audio-openai/scripts/healthcheck.py audio-openai/scripts/example_call.py
python audio-openai/scripts/example_call.py --dry-run --mode tts
python audio-openai/scripts/example_call.py --dry-run --mode stt
```
Expected: compile exits 0; both dry-runs exit 0.

- [ ] **Step 4: Write `SKILL.md`**

```markdown
---
name: audio-openai
description: Use when the user wants text-to-speech (TTS narration) or speech-to-text (transcription) via the official OpenAI API.
version: 0.1.0
license: MIT
metadata:
  provider: OpenAI (official)
  base_url: https://api.openai.com/v1
  category: audio
  required_env:
    - OPENAI_API_KEY
  models:
    - gpt-4o-mini-tts
    - tts-1
    - whisper-1
---

# OpenAI Audio (TTS + Whisper)

## Overview
TTS (text→speech) and STT (speech→text) via official OpenAI API. Base `https://api.openai.com/v1` (override `OPENAI_BASE_URL`). Auth: Bearer `$OPENAI_API_KEY`.

## When to Use
- TTS: turn text into an MP3 narration / voiceover.
- STT: transcribe an audio file (mp3/wav) to text.

## Endpoints
| Method | Path | Models | Returns |
|---|---|---|---|
| POST | `/v1/audio/speech` | gpt-4o-mini-tts, tts-1 | mp3 bytes |
| POST | `/v1/audio/transcriptions` | whisper-1 | text |

## TTS voices
alloy, echo, fable, onyx, nova, shimmer, coral, sage, ash, ballad. `gpt-4o-mini-tts` also accepts `instructions` for speaking style.

## Workflow
1. TTS: confirm text + voice → `python scripts/example_call.py --live --mode tts --text "..." --voice alloy` → reports the saved MP3 path.
2. STT: place an audio file, then `python scripts/example_call.py --live --mode stt --audio path.mp3` → prints the transcript.
3. **Report the saved audio path (TTS) or the transcript (STT) to the user.**

## Errors
| Code | Meaning | Recovery |
|---|---|---|
| 401 | bad/missing key | set OPENAI_API_KEY |
| 413 | audio file too large | split/trim (<25MB) |
| 429 | rate limit | back off |

## Verify
- `python scripts/healthcheck.py --dry-run`
- `python scripts/healthcheck.py --live`
```

- [ ] **Step 5: Write references**

`references/api-summary.md`:
```markdown
# audio-openai API summary
- Provider: OpenAI (official), base https://api.openai.com/v1
- Auth: Bearer $OPENAI_API_KEY
- TTS: POST /v1/audio/speech, models gpt-4o-mini-tts / tts-1, response_format mp3
- STT: POST /v1/audio/transcriptions, model whisper-1, multipart file
- Env override: OPENAI_BASE_URL
```

`references/endpoint-index.md`:
```markdown
# audio-openai endpoints

## POST /v1/audio/speech
Body: {"model":"gpt-4o-mini-tts","voice":"alloy","input":"...","response_format":"mp3"}
Resp: binary mp3

## POST /v1/audio/transcriptions
Multipart: model=whisper-1, file=<audio>
Resp: {"text":"..."}
```

- [ ] **Step 6: Live verify + commit**

Run:
```bash
cd E:/test--/ep-skill-pack
python audio-openai/scripts/healthcheck.py --live
python audio-openai/scripts/example_call.py --live --mode tts
ls audio-openai/outputs/
```
Expected: tts saves an MP3 under outputs/; healthcheck OK.
```bash
git add audio-openai/SKILL.md audio-openai/references audio-openai/scripts/healthcheck.py audio-openai/scripts/example_call.py
git commit -m "feat: audio-openai skill (TTS + Whisper)" -m "Co-Authored-By: Claude <noreply@anthropic.com>"
```

---

### Task 4: `image-gemini` skill (Nano Banana via Interactions API)

**Files:**
- Create: `image-gemini/SKILL.md`
- Create: `image-gemini/references/api-summary.md`, `image-gemini/references/endpoint-index.md`
- Create: `image-gemini/scripts/healthcheck.py`, `image-gemini/scripts/example_call.py`

**Interfaces:**
- Consumes: `_common.require_env`, `_common.optional_env`, `_common.save_b64`.
- Produces: runnable Gemini image generation (PNG).

- [ ] **Step 1: Write `healthcheck.py`**

```python
#!/usr/bin/env python3
"""image-gemini healthcheck. Defaults to dry-run."""
from __future__ import annotations

import argparse

from google import genai
from google.genai import types

DEFAULT_BASE_URL = "https://generativelanguage.googleapis.com"


def _client():
    import _common
    api_key = _common.require_env("GEMINI_API_KEY")
    base_url = _common.optional_env("GEMINI_BASE_URL", DEFAULT_BASE_URL)
    return genai.Client(api_key=api_key, http_options=types.HttpOptions(base_url=base_url)), base_url


def main() -> int:
    parser = argparse.ArgumentParser(description="image-gemini healthcheck")
    mode = parser.add_mutually_exclusive_group()
    mode.add_argument("--dry-run", action="store_true", default=True)
    mode.add_argument("--live", action="store_true")
    args = parser.parse_args()

    client, base_url = _client()
    print("GEMINI_API_KEY is set")
    print(f"base_url: {base_url}")
    if not args.live:
        print("dry-run: network request skipped")
        return 0
    try:
        client.models.get(model="gemini-3.1-flash-image")
    except Exception as exc:  # noqa: BLE001
        print(f"network check failed: {exc}", flush=True)
        return 1
    print("OK: reached Google Gemini")
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

- [ ] **Step 2: Write `example_call.py`**

```python
#!/usr/bin/env python3
"""image-gemini example. Defaults to dry-run; --live generates a PNG."""
from __future__ import annotations

import argparse

from google import genai
from google.genai import types

DEFAULT_BASE_URL = "https://generativelanguage.googleapis.com"
MODEL = "gemini-3.1-flash-image"
PROMPT = "A clean minimal logo mark for 'ep', deep blue and white, flat vector"
ASPECT = "1:1"
IMAGE_SIZE = "1K"


def main() -> int:
    parser = argparse.ArgumentParser(description="image-gemini example call")
    mode = parser.add_mutually_exclusive_group()
    mode.add_argument("--dry-run", action="store_true", default=True)
    mode.add_argument("--live", action="store_true")
    parser.add_argument("--model", default=MODEL)
    parser.add_argument("--prompt", default=PROMPT)
    parser.add_argument("--aspect", default=ASPECT)
    parser.add_argument("--image-size", default=IMAGE_SIZE, choices=["1K", "2K", "4K"])
    args = parser.parse_args()

    import _common
    api_key = _common.require_env("GEMINI_API_KEY")
    base_url = _common.optional_env("GEMINI_BASE_URL", DEFAULT_BASE_URL)
    client = genai.Client(api_key=api_key, http_options=types.HttpOptions(base_url=base_url))

    print("LIVE RUN" if args.live else "DRY RUN")
    print(f"base_url: {base_url}")
    print(f"model: {args.model} | aspect: {args.aspect} | image_size: {args.image_size}")
    print(f"prompt: {args.prompt}")
    if not args.live:
        print("dry-run: network request skipped")
        return 0

    interaction = client.interactions.create(
        model=args.model,
        input=args.prompt,
        response_format={"type": "image", "aspect_ratio": args.aspect, "image_size": args.image_size},
    )
    img = getattr(interaction, "output_image", None)
    if img is None or not getattr(img, "data", None):
        print("error: interaction produced no image", flush=True)
        return 1
    path = _common.save_b64(img.data, ".png")
    print(f"saved: {path}")
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

- [ ] **Step 3: Compile + dry-run check**

Run:
```bash
cd E:/test--/ep-skill-pack
python -m py_compile image-gemini/scripts/healthcheck.py image-gemini/scripts/example_call.py
python image-gemini/scripts/example_call.py --dry-run
```
Expected: compile exits 0; dry-run exits 0.

- [ ] **Step 4: Write `SKILL.md`**

```markdown
---
name: image-gemini
description: Use when the user wants to generate or edit an image with Google's Nano Banana models via the official Gemini API.
version: 0.1.0
license: MIT
metadata:
  provider: Google Gemini (official)
  base_url: https://generativelanguage.googleapis.com
  category: image
  required_env:
    - GEMINI_API_KEY
  models:
    - gemini-3.1-flash-image
    - gemini-3-pro-image
---

# Gemini Image (Nano Banana)

## Overview
Generate/edit images with Google's Nano Banana models via the **Interactions API**. Base `https://generativelanguage.googleapis.com` (override `GEMINI_BASE_URL`). Auth: `x-goog-api-key: $GEMINI_API_KEY` (SDK handles this).

## When to Use
- Text-to-image generation with strong text rendering and multi-reference editing.
- Image editing (pass an image + text instructions).

## Models
- `gemini-3.1-flash-image` (Nano Banana 2) — default, best balance.
- `gemini-3-pro-image` (Nano Banana Pro) — premium, complex/pro assets.

## Parameters
- `response_format.aspect_ratio`: 1:1, 16:9, 9:16, 3:2, 2:3, 4:3, 3:4, 4:5, 5:4, 21:9
- `response_format.image_size`: 1K (default), 2K, 4K (uppercase K)

## Workflow
1. Confirm prompt + aspect ratio.
2. `python scripts/example_call.py --dry-run`
3. `python scripts/example_call.py --live --prompt "..." --aspect 16:9 --image-size 2K`
4. **Report the saved PNG path to the user.**

For editing, pass an image in `input` (list of text + image parts); see endpoint-index.

## Errors
| Signal | Meaning | Recovery |
|---|---|---|
| 401/403 | bad/missing key or no model access | set GEMINI_API_KEY; enable the model in AI Studio |
| 400 | bad aspect/image_size | use valid values |
| 429 | quota | back off |

## Verify
- `python scripts/healthcheck.py --dry-run`
- `python scripts/healthcheck.py --live`
```

- [ ] **Step 5: Write references**

`references/api-summary.md`:
```markdown
# image-gemini API summary
- Provider: Google Gemini (official), base https://generativelanguage.googleapis.com
- Auth: x-goog-api-key (GEMINI_API_KEY), via SDK
- API: Interactions API (client.interactions.create)
- Models: gemini-3.1-flash-image (default), gemini-3-pro-image
- Image via response_format {type:image, aspect_ratio, image_size}
- Env override: GEMINI_BASE_URL
```

`references/endpoint-index.md`:
```markdown
# image-gemini endpoints

## Interactions create (text-to-image)
client.interactions.create(
  model="gemini-3.1-flash-image",
  input="a cat in space",
  response_format={"type":"image","aspect_ratio":"16:9","image_size":"2K"})
Image bytes: interaction.output_image.data (base64)

## Interactions create (edit)
client.interactions.create(
  model="gemini-3.1-flash-image",
  input=[{"type":"image","data":<b64>,"mime_type":"image/png"}, {"type":"text","text":"add a hat"}])
```

- [ ] **Step 6: Live verify + commit**

Run:
```bash
cd E:/test--/ep-skill-pack
python image-gemini/scripts/healthcheck.py --live
python image-gemini/scripts/example_call.py --live
ls image-gemini/outputs/
```
Expected: a PNG saved under outputs/.
```bash
git add image-gemini/SKILL.md image-gemini/references image-gemini/scripts/healthcheck.py image-gemini/scripts/example_call.py
git commit -m "feat: image-gemini skill (Nano Banana via Interactions API)" -m "Co-Authored-By: Claude <noreply@anthropic.com>"
```

---

### Task 5: `video-veo` skill (Veo generate + poll)

> **Note:** The exact Veo response shape is the least-verified part of this plan. Step 6 runs it live; if `generate_videos` / `operations.get` / the video-bytes access differ, fix the code to the actual shape and re-run before committing.

**Files:**
- Create: `video-veo/SKILL.md`
- Create: `video-veo/references/api-summary.md`, `video-veo/references/endpoint-index.md`
- Create: `video-veo/scripts/healthcheck.py`, `video-veo/scripts/example_call.py`, `video-veo/scripts/poll_task.py`

**Interfaces:**
- Consumes: `_common.require_env`, `_common.optional_env`, `_common.save_bytes`.
- Produces: submit→poll→download video pipeline writing an MP4 to `outputs/`.

- [ ] **Step 1: Write `healthcheck.py`**

```python
#!/usr/bin/env python3
"""video-veo healthcheck. Defaults to dry-run."""
from __future__ import annotations

import argparse

from google import genai
from google.genai import types

DEFAULT_BASE_URL = "https://generativelanguage.googleapis.com"


def _client():
    import _common
    api_key = _common.require_env("GEMINI_API_KEY")
    base_url = _common.optional_env("GEMINI_BASE_URL", DEFAULT_BASE_URL)
    return genai.Client(api_key=api_key, http_options=types.HttpOptions(base_url=base_url)), base_url


def main() -> int:
    parser = argparse.ArgumentParser(description="video-veo healthcheck")
    mode = parser.add_mutually_exclusive_group()
    mode.add_argument("--dry-run", action="store_true", default=True)
    mode.add_argument("--live", action="store_true")
    args = parser.parse_args()

    client, base_url = _client()
    print("GEMINI_API_KEY is set")
    print(f"base_url: {base_url}")
    if not args.live:
        print("dry-run: network request skipped")
        return 0
    try:
        client.models.get(model="veo-3.0-generate-001")
    except Exception as exc:  # noqa: BLE001
        print(f"network check failed: {exc}", flush=True)
        return 1
    print("OK: reached Google Veo")
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

- [ ] **Step 2: Write `poll_task.py` (poll a long-running operation)**

```python
#!/usr/bin/env python3
"""video-veo poll task: wait for a Veo operation, download the MP4. Defaults to dry-run."""
from __future__ import annotations

import argparse
import time

from google import genai
from google.genai import types

DEFAULT_BASE_URL = "https://generativelanguage.googleapis.com"


def _client():
    import _common
    api_key = _common.require_env("GEMINI_API_KEY")
    base_url = _common.optional_env("GEMINI_BASE_URL", DEFAULT_BASE_URL)
    return genai.Client(api_key=api_key, http_options=types.HttpOptions(base_url=base_url))


def _extract_video_bytes(operation) -> bytes:
    """Best-effort extraction of video bytes from a completed operation.

    Veo response shapes vary across SDK versions; try the known fields in order.
    """
    resp = getattr(operation, "response", None)
    # Shape A: operation.response.generated_videos[0].video.video_bytes
    try:
        vids = getattr(resp, "generated_videos", None)
        if vids:
            vid = vids[0]
            video = getattr(vid, "video", None)
            b = getattr(video, "video_bytes", None)
            if b:
                return b
    except Exception:  # noqa: BLE001
        pass
    raise RuntimeError(
        "could not locate video bytes on the operation response; "
        "inspect operation.response and update _extract_video_bytes"
    )


def main() -> int:
    parser = argparse.ArgumentParser(description="video-veo poll task")
    mode = parser.add_mutually_exclusive_group()
    mode.add_argument("--dry-run", action="store_true", default=True)
    mode.add_argument("--live", action="store_true")
    parser.add_argument("--operation", required=True, help="operation name/id to poll")
    parser.add_argument("--interval", type=int, default=15)
    parser.add_argument("--timeout", type=int, default=600)
    args = parser.parse_args()

    import _common
    print("LIVE RUN" if args.live else "DRY RUN")
    print(f"polling operation: {args.operation}")
    if not args.live:
        print("dry-run: network request skipped")
        return 0

    client = _client()
    operation = client.operations.get(args.operation)
    deadline = time.time() + args.timeout
    while not getattr(operation, "done", True):
        if time.time() > deadline:
            print("error: poll timed out", flush=True)
            return 1
        print(f"status: running... (sleep {args.interval}s)")
        time.sleep(args.interval)
        operation = client.operations.get(args.operation)

    if getattr(operation, "error", None):
        print(f"error: operation failed: {operation.error}", flush=True)
        return 1

    data = _extract_video_bytes(operation)
    path = _common.save_bytes(data, ".mp4")
    print(f"saved: {path}")
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

- [ ] **Step 3: Write `example_call.py` (submit a video job)**

```python
#!/usr/bin/env python3
"""video-veo example: submit a text-to-video job. Defaults to dry-run; --live returns an operation id."""
from __future__ import annotations

import argparse

from google import genai
from google.genai import types

DEFAULT_BASE_URL = "https://generativelanguage.googleapis.com"
MODEL = "veo-3.0-generate-001"
PROMPT = "A calm drone shot over a misty mountain lake at dawn, cinematic, 8 seconds"


def main() -> int:
    parser = argparse.ArgumentParser(description="video-veo example call")
    mode = parser.add_mutually_exclusive_group()
    mode.add_argument("--dry-run", action="store_true", default=True)
    mode.add_argument("--live", action="store_true")
    parser.add_argument("--model", default=MODEL)
    parser.add_argument("--prompt", default=PROMPT)
    args = parser.parse_args()

    import _common
    api_key = _common.require_env("GEMINI_API_KEY")
    base_url = _common.optional_env("GEMINI_BASE_URL", DEFAULT_BASE_URL)
    client = genai.Client(api_key=api_key, http_options=types.HttpOptions(base_url=base_url))

    print("LIVE RUN" if args.live else "DRY RUN")
    print(f"base_url: {base_url}")
    print(f"model: {args.model}")
    print(f"prompt: {args.prompt}")
    if not args.live:
        print("dry-run: network request skipped")
        return 0

    operation = client.models.generate_videos(model=args.model, prompt=args.prompt)
    op_name = getattr(operation, "name", None) or str(operation)
    print(f"operation: {op_name}")
    print("next: python scripts/poll_task.py --live --operation <name>")
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

- [ ] **Step 4: Compile + dry-run checks**

Run:
```bash
cd E:/test--/ep-skill-pack
python -m py_compile video-veo/scripts/healthcheck.py video-veo/scripts/example_call.py video-veo/scripts/poll_task.py
python video-veo/scripts/example_call.py --dry-run
python video-veo/scripts/poll_task.py --dry-run --operation test-op
```
Expected: compile exits 0; both dry-runs exit 0.

- [ ] **Step 5: Write `SKILL.md`**

```markdown
---
name: video-veo
description: Use when the user wants to generate a video with Google Veo 3 via the official Gemini API (submit, poll, download).
version: 0.1.0
license: MIT
metadata:
  provider: Google Veo (official)
  base_url: https://generativelanguage.googleapis.com
  category: video
  required_env:
    - GEMINI_API_KEY
  models:
    - veo-3.0-generate-001
    - veo-3.1
---

# Google Veo Video

## Overview
Generate video with Veo 3 via the official Gemini API. This is an **async** flow: submit → poll a long-running operation → download the MP4. Base `https://generativelanguage.googleapis.com` (override `GEMINI_BASE_URL`). Auth: `GEMINI_API_KEY`.

## When to Use
- Text-to-video or image-to-video generation.

## Workflow
1. Confirm the prompt with the user (video is slow and costly).
2. Submit: `python scripts/example_call.py --live --prompt "..."` → prints an `operation` id.
3. Poll: `python scripts/poll_task.py --live --operation <id>` → writes the MP4 to `outputs/`.
4. **Report the saved MP4 path to the user.**

## Errors
| Signal | Meaning | Recovery |
|---|---|---|
| 401/403 | bad key / no Veo access | enable Veo in AI Studio |
| timeout | generation still running | raise --timeout, re-poll same operation |
| extract error | response shape changed | inspect operation.response, update poll_task._extract_video_bytes |

## Verify
- `python scripts/healthcheck.py --dry-run`
- `python scripts/healthcheck.py --live`
```

- [ ] **Step 6: Write references**

`references/api-summary.md`:
```markdown
# video-veo API summary
- Provider: Google Veo (official), base https://generativelanguage.googleapis.com
- Auth: x-goog-api-key (GEMINI_API_KEY), via SDK
- Flow: client.models.generate_videos -> operation -> client.operations.get (poll) -> video bytes
- Models: veo-3.0-generate-001, veo-3.1
- Env override: GEMINI_BASE_URL
- NOTE: Veo response shape varies by SDK version; verify _extract_video_bytes.
```

`references/endpoint-index.md`:
```markdown
# video-veo endpoints

## Submit
client.models.generate_videos(model="veo-3.0-generate-001", prompt="...")
Returns a long-running operation; use operation.name to poll.

## Poll
client.operations.get(<operation name>) until operation.done
Video bytes: operation.response.generated_videos[0].video.video_bytes (verify actual shape)
```

- [ ] **Step 7: Live verify + commit**

Run:
```bash
cd E:/test--/ep-skill-pack
python video-veo/scripts/healthcheck.py --live
OP=$(python video-veo/scripts/example_call.py --live | sed -n 's/^operation: //p')
echo "operation: $OP"
python video-veo/scripts/poll_task.py --live --operation "$OP" --timeout 600
ls video-veo/outputs/
```
Expected: an MP4 saved under outputs/. If `_extract_video_bytes` raises, inspect the actual `operation.response` shape, update the function, re-run, then commit.
```bash
git add video-veo/SKILL.md video-veo/references video-veo/scripts/healthcheck.py video-veo/scripts/example_call.py video-veo/scripts/poll_task.py
git commit -m "feat: video-veo skill (submit + poll + download)" -m "Co-Authored-By: Claude <noreply@anthropic.com>"
```

---

### Task 6: Install to `~/.claude/skills/` and end-to-end verify

**Files:**
- Create: `scripts/install.py` (copies the 4 skill dirs into `~/.claude/skills/`, excluding `outputs/`)

**Interfaces:**
- Consumes: the 4 completed skill trees from Tasks 2–5.

- [ ] **Step 1: Write `scripts/install.py`**

```python
#!/usr/bin/env python3
"""Install the 4 ep-skill-pack skills into ~/.claude/skills/."""
from __future__ import annotations

import shutil
from pathlib import Path

ROOT = Path(__file__).resolve().parent.parent
SKILLS = ["image-openai", "audio-openai", "image-gemini", "video-veo"]
DEST_ROOT = Path.home() / ".claude" / "skills"


def main() -> int:
    DEST_ROOT.mkdir(parents=True, exist_ok=True)
    for skill in SKILLS:
        src = ROOT / skill
        dst = DEST_ROOT / skill
        if dst.exists():
            shutil.rmtree(dst)
        shutil.copytree(src, dst, ignore=shutil.ignore_patterns("outputs", "__pycache__"))
        print(f"installed -> {dst}")
    print("done. restart Claude Code to load the skills.")
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

- [ ] **Step 2: Run install**

Run:
```bash
cd E:/test--/ep-skill-pack
python scripts/install.py
ls ~/.claude/skills/
```
Expected: prints 4 `installed ->` lines; `~/.claude/skills/` contains `image-openai`, `audio-openai`, `image-gemini`, `video-veo`.

- [ ] **Step 3: End-to-end verify each installed skill**

Run:
```bash
cd ~/.claude/skills/image-openai && python scripts/example_call.py --live && ls outputs/
cd ~/.claude/skills/audio-openai && python scripts/example_call.py --live --mode tts && ls outputs/
cd ~/.claude/skills/image-gemini && python scripts/example_call.py --live && ls outputs/
```
Expected: each writes a file to its `outputs/`.

- [ ] **Step 4: Commit installer + final commit**

```bash
cd E:/test--/ep-skill-pack
git add scripts/install.py
git commit -m "feat: installer for ~/.claude/skills" -m "Co-Authored-By: Claude <noreply@anthropic.com>"
git push origin main
```

---

## Acceptance (matches spec §8)

- [ ] `python -m pytest tests/test_common.py -v` — all green
- [ ] `python -m py_compile $(find . -path '*/scripts/*.py')` — exits 0
- [ ] Each of the 4 skills: `example_call.py --live` runs and writes a correct artifact to `outputs/`
- [ ] Skills installed under `~/.claude/skills/`; from Claude Code, a natural-language request (e.g. "generate an image with gpt-image-1") triggers the right skill and returns a local file path

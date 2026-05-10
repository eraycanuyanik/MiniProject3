# RoboMunch

A minimal artist chatbot with two studios:

- **Art Studio** — type a prompt, hit the paint button, get an image (Stable Diffusion / FLUX via Hugging Face Inference API).
- **Chat Studio** — speak (browser STT) or type, send, and chat with RoboMunch (SmolLM2-360M-Instruct via HF Inference API).

## Setup

```bash
python -m venv .venv
source .venv/bin/activate           # Windows: .venv\Scripts\activate
pip install -r requirements.txt

cp .env.example .env
# open .env and put your Hugging Face token (free at https://huggingface.co/settings/tokens)
```

`.env` keys:

| Key           | Default                                 |
|---------------|-----------------------------------------|
| `HF_TOKEN`    | _required_                              |
| `IMAGE_MODEL` | `black-forest-labs/FLUX.1-schnell`      |
| `TEXT_MODEL`  | `HuggingFaceTB/SmolLM2-360M-Instruct`   |

## Run

```bash
python app.py
```

Open `http://127.0.0.1:5000`.

## Demo flow (matches the spec)

1. Type in the **Chat Studio**: _"Hello Edvard! Generate me a prompt to draw a digital art image. Keep it within 20 words."_ → press send.
2. Copy MUNCH's reply, paste it into the **Art Studio** prompt box, press the paint button.
3. Continue chatting (at least 4 exchanges total) using either the keyboard or the mic button.

## Notes

- **Chat runs locally** via `transformers` (SmolLM2-360M-Instruct on CPU). The first message after server start triggers a model download (~720 MB) and load — be patient on the first turn, subsequent replies are fast.
- **Image generation uses HF Inference API** (FLUX/SD models are too large for CPU). Needs `HF_TOKEN` in `.env`.
- Voice input uses the browser's Web Speech API (best in Chrome / Edge).
- Installing `torch` on Apple Silicon: `pip install -r requirements.txt` is enough — it ships CPU + MPS wheels.

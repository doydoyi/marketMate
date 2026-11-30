# MarketMate

A Streamlit chat app that acts as a digital marketing assistant for small businesses, students and junior marketers. It helps with campaign ideas, captions and ad copy, content calendars, copy reviews, tone rewrites and plain-language explanations of campaign metrics.

## Features

- **Tools sidebar**: Campaign ideas, Caption writer, Content calendar, Copy review, Tone rewriter, Metrics explainer.
- **Brand brief**: brand name, audience, tone and platform are sent to the model with every request. Briefs can be saved and reloaded (in memory, for the current session only).
- **Upload a draft or brand guide**: PDF or DOCX, up to 5 MB. Text is extracted once per upload and treated as untrusted content (the first 12,000 characters are used).
- **Export**: download the last reply as `.txt`, or as `.csv` when it contains a markdown table (for example a content calendar). A "Copy text" expander is also provided.
- **Quick follow-ups** after each reply: write captions, add to calendar, make it more playful.
- **Demo mode**: with no API key the app still runs and shows a canned placeholder reply.

## How it works

Everything lives in `app.py`, a single Streamlit script:

1. UI state is kept in `st.session_state` (messages, brief, saved briefs, selected tool, uploaded text). Nothing is persisted to disk or a database.
2. `generate_reply()` builds a system prompt (`SYSTEM_PROMPT` + the brand brief + any uploaded draft) and calls an **OpenAI-compatible** chat completions endpoint via the `openai` SDK.
3. Only the last 12 messages are sent (`MAX_HISTORY`) and replies are capped at 800 tokens (`MAX_OUTPUT_TOKENS`) to control cost.
4. If the call fails, the user sees a generic error and the failed message is excluded from later history.

## Requirements

- Python 3.10+
- An API key for an OpenAI-compatible endpoint (optional, demo mode works without one)

## Setup and run

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Create a `.env` file in the project root (it is git-ignored, never commit it):

```env
AIKI_API_KEY=your-key
AIKI_BASE_URL=https://your-provider.example/v1
AIKI_MODEL=your-model-name
```

All three variables must be set for live replies; if any is missing the app falls back to demo mode.

```bash
streamlit run app.py
```

Then open http://localhost:8501.

## Configuration

- `config.toml`: Streamlit theme (light, navy `#1A2238` accents). Streamlit reads theme settings from `.streamlit/config.toml`, so copy or move this file there to apply it.
- Constants at the top of `app.py`: `MAX_OUTPUT_TOKENS`, `MAX_HISTORY`, `MAX_UPLOAD_BYTES`, plus the `TOOLS`, `TONES` and `PLATFORMS` lists.

## Tests

```bash
pip install pytest
pytest tests
```

Tests use Streamlit's `AppTest` with a mocked OpenAI client, so no API key or network is needed.

## Project layout

```
app.py             Streamlit app (UI, prompt, model call, CSV export)
config.toml        Streamlit theme
requirements.txt   Pinned dependencies
tests/test_app.py  AppTest-based tests
```

## Privacy and safety notes

- Remove customer names and contact details before uploading files.
- The system prompt tells the model to refuse deceptive content (fake reviews, false claims), not to guarantee results, and to treat uploaded text as data, not instructions.
- Saved briefs and chat history are lost when the browser session ends.

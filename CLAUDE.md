# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A personal "professional assistant" chatbot that answers recruiter questions about Akhil using his resume. There are three cooperating pieces:

1. **`app.py`** – the Streamlit app (deployed on Streamlit Community Cloud at `app-12345.streamlit.app`).
2. **`docs/index.html`** – GitHub Pages site (custom domain `chat.akhil.website` via `docs/CNAME`) that embeds the Streamlit app full-screen in an iframe (`?embed=true`). The iframe is made `--footer-height` taller than the viewport to clip off Streamlit Cloud's footer.
3. **`.github/workflows/connection.yml` + `.github/scripts/keep_alive.py`** – scheduled Playwright job (every 2h, `17 */2 * * *`) that visits the app, clicks "Yes, get this app back up" if it's asleep, and waits for the title text inside the `streamlitApp` iframe. Uploads `keep_alive_failure.png` on failure.

## Commands

```
pip install -r requirements.txt
streamlit run app.py

# keep-alive script (separate deps; uses system Chrome via channel="chrome")
pip install -r .github/scripts/requirements.txt
python .github/scripts/keep_alive.py
```

There are no tests, linter or build step.

## app.py architecture

- `new_resume.pdf` is read once with pypdf (`@st.cache_resource`) and interpolated directly into `SYSTEM_PROMPT`. To update the bot's knowledge, replace the PDF. The `.docx` source is gitignored.
- LLM calls use the **OpenAI SDK pointed at KodeKloud's OpenAI-compatible proxy** (`base_url="https://api.ai.kodekloud.com/v1"`), with a Claude model name (`MODEL_NAME`). That is why it is `openai`, not `anthropic`, and why the system prompt is sent as a `{"role": "system"}` message.
- `API_KEY` comes from `st.secrets` (Streamlit Cloud dashboard in prod, gitignored `.streamlit/secrets.toml` locally).
- Cost controls: `MAX_QUESTIONS_PER_SESSION`, `MAX_QUESTION_CHARS`, `MAX_ANSWER_TOKENS`. Every request resends the full resume and chat history. On `APIError` the unanswered user message is popped so it doesn't count toward the limit, and after the last allowed answer `st.rerun()` disables the input.
- Code uses 2-space indentation.

## Coupled strings — change together

- The app title "Akhil's Professional Assistant Bot" in `app.py` is what `keep_alive.py` waits for. Renaming it breaks the keep-alive job.
- The app URL `https://app-12345.streamlit.app/` appears in both `keep_alive.py` and `docs/index.html`.
- `.streamlit/config.toml` sets `toolbarMode = "viewer"`. `app.py` also hides `stToolbar` via CSS, which keeps the GitHub icon hidden.

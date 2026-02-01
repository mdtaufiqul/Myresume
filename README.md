---
title: Taufiqul
app_file: app.py
sdk: gradio
sdk_version: 5.49.1
---
# MD. Taufiqul Islam - AI Agent Developer Chat

A Gradio chat interface that represents MD. Taufiqul Islam, an AI Agent Developer and LLM Engineer.

## Setup

This app requires the following environment variables:
- `OPENAI_API_KEY`: **REQUIRED** - Your OpenAI API key (must be set for the app to work)
- `PUSHOVER_TOKEN`: Pushover API token (optional, for notifications)
- `PUSHOVER_USER`: Pushover user key (optional, for notifications)

**Important:** After deploying to Hugging Face Spaces, you MUST set the `OPENAI_API_KEY` environment variable in your Space settings:
1. Go to your Space settings
2. Navigate to "Variables and secrets"
3. Add a new variable: `OPENAI_API_KEY` with your OpenAI API key value
4. The Space will automatically restart with the new variable

## Files

- `app.py`: Main Gradio application
- `me/linkedin.pdf`: LinkedIn profile PDF
- `me/summary.txt`: Professional summary

## Run Locally

```bash
uv run python app.py
```

## Deploy to Hugging Face Spaces

```bash
uv run gradio deploy --app-file app.py --title "MD. Taufiqul Islam - AI Agent Developer"
```

Make sure to set the environment variables in your Hugging Face Space settings after deployment.

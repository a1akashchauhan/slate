# Slate · make it stick

Turn any lecture, chapter or video into a worksheet you solve by hand.

Slate is part of a small family of learning tools: **Litmus** (check what you read), **Slate** (work it out on paper) and **Dais** (teach it to an AI student).

## How it works

- `index.html` is the whole app: the form, the worksheet renderer, PDF / LaTeX / Overleaf exports.
- `api/generate.js` is a Vercel function that holds the API keys (Mistral, Gemini or Claude, tried in the order you choose) and streams the model's reply back to the page. The key never reaches the browser.

## Deploy on Vercel

1. Import this repo at vercel.com/new (framework preset: **Other**, no build command).
2. In **Settings → Environment Variables**, add:
   - `PROVIDER` = `mistral,gemini` (the order to try; the next one answers if one is busy or out of credit)
   - `MISTRAL_API_KEY` from [console.mistral.ai](https://console.mistral.ai)
   - `GEMINI_API_KEY` from [aistudio.google.com](https://aistudio.google.com) (free tier, used as the backup)
   - `ALLOWED_ORIGINS` = your site's URL, e.g. `https://slate-worksheet.vercel.app`
3. Redeploy.

Any one provider is enough: `PROVIDER=gemini` alone runs on the free tier. Claude works too with `anthropic` and `ANTHROPIC_API_KEY`. See `.env.example` for model settings.

## Run locally

```bash
npm i -g vercel
vercel dev
```

with `GEMINI_API_KEY` in a local `.env` file (see `.env.example`).

# Almanac – a wealth manager for everyone else

Wealthy people pay someone to check every bill, plan for bad months and make every pound work.
**Almanac** tries to do that for everyone else, using their own bank transactions and plain English.

Built at **GreatUniHack 2026** (University of Manchester) for the **NatWest financial resilience
challenge**, as a team project. The team's original repo is
[Middeiy/Almanac](https://github.com/Middeiy/Almanac). This repo is my version of it, which I set
up to deploy on **Google Cloud Run** and to use **Claude** (Anthropic API) for the chat instead of a
model running locally.

**Tech:** React 19 · TypeScript · Vite · Tailwind CSS · Python · Claude API · Docker · Nginx · Google Cloud Run

## What it does

- **Resilience score (0–100)** – based on overdraft risk, emergency fund, expensive debt, room to save and money being wasted
- **90-day forecast** – simulates 400 possible futures of your balance and shows the chance of going below £0
- **"Should I spend this?"** – e.g. *"I want to spend £100 tonight"* re-runs the forecast with that spend and gives a verdict (go / careful / hold off)
- **What-if tests** – lose your shifts, a £400 repair, a rent rise... does your emergency fund cover it?
- **Savings ideas** – finds bills you're overpaying and gives you the exact script to say when you phone them
- **Chat** – an AI assistant that answers questions about your money using the app's numbers
- **Accessibility** – simple view, larger text, read aloud, keyboard navigation

The data is a made-up person ("Sam") in the same format as UK Open Banking, so no real bank data is used.

## How the AI part works

The main idea: **the AI never does the maths.** The forecast engine (TypeScript) works out all the
numbers, and the language model only turns them into a friendly reply.

```
"Can I spend £100 tonight?"
      │
      ▼  /api/intent   model works out: spend £100, category = going out, today
      ▼  whatif.ts     forecast re-run with the £100 added → risk goes from 23% to 41%
      ▼  /api/chat     model writes the reply using only those numbers
      ▼  guards.py     reply is rejected if it mentions any £ or % that the engine didn't produce
```

If the AI server is off, slow, or its answer fails the check, the app falls back to a built-in reply
written from the same numbers, so the demo always works.

## Project structure

```
src/engine/    forecasting (Monte Carlo), resilience score, savings + card optimisers
src/ai/        chat logic and the "should I spend this?" tool
src/views/     the app's pages (overview, time machine, savings, cards, ...)
src/data/      the synthetic Open Banking transactions
llm/           Python server for the AI chat (Claude adapter, prompts, guards, tests)
Dockerfile     builds the web app and serves it with Nginx (Cloud Run)
llm/Dockerfile container for the AI server (Cloud Run)
```

## Running it locally

```bash
npm install
npm run dev                 # http://localhost:5173
```

The app works on its own with built-in replies. To turn on the AI chat, in a second terminal:

```bash
pip install -r llm/requirements.txt
set ANTHROPIC_API_KEY=your-key       # Mac/Linux: export ANTHROPIC_API_KEY=your-key
python llm/server.py                 # runs on :8787, Vite forwards /api to it
```

Tests:

```bash
npm run check        # checks the what-if maths against the forecast engine
npm run test:llm     # tests the AI guards, prompts and endpoints (model is stubbed)
```

## Deploying to Cloud Run

Two services: the web app (root `Dockerfile`, Nginx forwards `/api/` to the URL in `API_URL`) and the
AI server (`llm/Dockerfile`, needs `ANTHROPIC_API_KEY`).

## Known issues / next steps

- Some UI text still says the AI is "Qwen3 on this laptop" from the original local-model version – needs updating to say it uses Claude
- The AI server should be locked down before a public deployment (restrict CORS to the web app and add rate limiting)
- The forecast hasn't been tested against real outcomes yet, and the resilience score weights aren't calibrated
- Add a CI workflow to run the tests on every push

# GOLDMIND AI — Business Operations Command Centre

A portfolio project demonstrating business-first AI operations: workflow discovery, deterministic controls, model-assisted analysis, human review and explicit limits on autonomous actions.

## What's included

- `site/index.html` — interactive command-centre dashboard (fictional Northstar Home & Supply sample data).
- `site/workflow.html` — working exception-intake UI. It calls the backend, displays rule-based control findings and AI analysis, and submits a human-review receipt.
- `backend/main.py` — FastAPI service with deterministic business controls and optional OpenAI Responses API analysis using Structured Outputs.
- `render.yaml` — starter Render deployment blueprint.
- `.github/workflows/pages.yml` — GitHub Pages deployment workflow.

## Architecture

1. Intake validates a typed business exception.
2. Deterministic controls check value mismatches, low gross margin, supplier delivery slippage and low stock cover.
3. If `OPENAI_API_KEY` is configured, the backend sends the case and rule findings to the OpenAI Responses API. The model must return a constrained JSON schema.
4. The application displays findings, root-cause assessment, questions, recommended actions and an optional communication draft.
5. A human reviewer can submit accept / reject / request-information. This starter returns a review receipt but does not yet persist an audit ledger.

The model is advisory. The deterministic control findings remain visible. The system does not send emails, issue purchase orders, post invoices, change prices or commit to delivery dates.

## Run locally

Requirements: Python 3.11+.

```bash
cd backend
python -m venv .venv
# Windows: .venv\\Scripts\\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
# Set OPENAI_API_KEY in your shell to enable model analysis; omit it for rules-only mode.
uvicorn main:app --reload --port 8000
```

Open `site/workflow.html` in a browser, enter `http://127.0.0.1:8000` as the Workflow API URL and run the sample case. If `GOLDMIND_ACCESS_TOKEN` is set, enter the same value in the UI. The API key must remain on the backend.

## Publish with GitHub Pages

1. In GitHub, open **Settings → Pages** and set the source to **GitHub Actions**.
2. Open **Actions** and confirm `Deploy GOLDMIND AI to GitHub Pages` completes successfully.
3. The public site will be `https://YOUR-GITHUB-USERNAME.github.io/goldmind-ai/`.

The command centre is static and can run on GitHub Pages. The AI workflow backend cannot run on GitHub Pages; it must be hosted separately.

## Deploy the workflow backend on Render

1. Create a new **Blueprint** in Render and select this repository.
2. Add `OPENAI_API_KEY` as a secret environment variable in Render. Set `OPENAI_MODEL` if required.
3. Set `CORS_ORIGINS` to the exact GitHub Pages origin, e.g. `https://YOUR-GITHUB-USERNAME.github.io`.
4. Set `GOLDMIND_ACCESS_TOKEN` to a long random value if you want to restrict API access. Keep it out of GitHub.
5. Deploy and copy the Render service URL into the Workflow API URL field on `workflow.html`.
6. Test `/` using **Test connection**, then run a sample case.

Never put an OpenAI API key in HTML, JavaScript, GitHub, screenshots or an application form. A public demo endpoint with an unrestricted paid API key can be abused. Use a strong access token, provider spending limits and monitoring.

## Limitations / next production steps

This is a portfolio MVP, not a production deployment. The review endpoint currently returns a receipt but does not store it. Before production, add authenticated accounts, persistent database-backed audit logs, request rate limiting, structured logs, retention controls, monitoring, evaluations, client-specific policy configuration and a security review. Do not enter real customer or supplier confidential data into the portfolio demo.

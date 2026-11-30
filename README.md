# Mana Rythu 🌾
<p align="center">
  <img src="assets/branding/github-banner.svg"
       alt="Mana Rythu"
       width="100%">
</p>

**మీ వ్యవసాయానికి మీ స్వరం — Your voice for your farming**

Mana Rythu is a Telugu-first agricultural information assistant prototype for farmers in Andhra Pradesh and Telangana. It combines a React web interface, a FastAPI backend, optional cloud AI, and a rule-based offline fallback.

> **Important status notice:** This repository is a prototype, not a validated agricultural advisory service. Weather and mandi endpoints currently return clearly labelled demo data. Photo upload is currently a preview workflow, not verified crop-disease diagnosis. Do not use generated output alone to make pesticide, fertilizer, irrigation, financial, or crop-protection decisions. Confirm important decisions with the local Agriculture Officer, KVK, soil-testing laboratory, or relevant official source.

## Features currently in the repository

- Telugu / English interface
- Text chat with optional cloud AI provider
- Provider priority: Groq when `GROQ_API_KEY` is set, otherwise Gemini when `GEMINI_API_KEY` is set, otherwise offline fallback
- Local browser storage for profile, saved advice and conversation history
- Browser speech recognition and speech playback where supported
- Photo selection and preview (not image diagnosis)
- Weather, market and scheme demo panels with status labels
- Docker Compose deployment for local testing

## Technology

- Frontend: React 18 + Vite
- Backend: Python, FastAPI
- Deployment for local development: Docker Compose
- Storage: SQLite volume for backend persistence (current prototype)

## Quick start on Windows 11

### Requirements
1. Install Docker Desktop and start it.
2. Download this repository as a ZIP or clone it with Git.
3. Copy `.env.example` to `.env`.
4. Add a cloud AI key only if you have one. Never commit `.env`.

### Configure cloud AI
Groq is the preferred provider in this starter because its API uses a standard chat-completions interface. Create an account and API key in [Groq Console](https://console.groq.com/), and check the current free-tier eligibility, rate limits and model availability before relying on it. Free access is not guaranteed and may change.

In `.env`, set:
```env
GROQ_API_KEY=your_private_key
GROQ_MODEL=llama-3.3-70b-versatile
```

If you are not using Groq, you may optionally configure Gemini instead:
```env
GEMINI_API_KEY=your_private_key
GEMINI_MODEL=gemini-2.5-flash
```

The backend selects Groq first if both keys are present. If neither key is configured, chat uses the offline fallback. If a cloud request fails, the backend returns the fallback and includes a diagnostic `fallback_reason`. Do not publish logs containing private data.

### Run
Open Command Prompt in the repository root (the folder containing `docker-compose.yml`) and run:
```cmd
docker compose up --build -d
docker compose ps
```
Open [http://localhost:8081](http://localhost:8081).

View backend logs:
```cmd
docker compose logs --tail=100 api
```
Stop:
```cmd
docker compose down
```
The named Docker volume `mana_data` is retained by `docker compose down`. Do not use `docker compose down -v` unless you intentionally want to delete persisted backend data.

## Verify which AI answered

Check:
```text
http://localhost:8081/api/health
```
`ai_mode` reports the configured provider (`groq`, `gemini`, or `offline_fallback`); it does not prove a live request succeeded.

Send a chat request:
```cmd
curl -X POST http://localhost:8081/api/chat -H "Content-Type: application/json" -d "{\"question\":\"Reply with the code CLOUD-TEST-739\",\"language\":\"en\"}"
```
Inspect the JSON `source` field. A successful cloud response reports `groq` or `gemini`; `offline_fallback` means the provider request failed or no key is configured.

## GitHub publishing checklist

1. Create a new **Public** or **Private** repository on GitHub named `mana-rythu`.
2. Do not initialize it with another README, license or `.gitignore` if you are uploading this complete project.
3. Extract this ZIP. Open the inner `mana-rythu` folder (the one containing `docker-compose.yml`).
4. Confirm `.env` is not present. Commit `.env.example`, never your real `.env`.
5. Upload the project files using GitHub's **Add file → Upload files**, or use Git:
   ```cmd
   git init
   git add .
   git commit -m "Initial Mana Rythu project"
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/mana-rythu.git
   git push -u origin main
   ```
6. Replace `YOUR-USERNAME` with your GitHub username and use the repository URL GitHub gives you.
7. In GitHub, open **Settings → Secrets and variables → Actions** if you later add automated deployment. Store keys as secrets; never place keys in source files, README screenshots, issues or commits.

For a first-time Git setup, install [Git for Windows](https://git-scm.com/download/win). GitHub's browser uploader also works for a small project, but Git is more reliable for future updates.

## Repository structure

```text
mana-rythu/
├── backend/
│   ├── app/
│   │   ├── main.py
│   │   └── knowledge.py
│   ├── tests/
│   ├── Dockerfile
│   └── requirements.txt
├── frontend/
│   ├── src/
│   ├── Dockerfile
│   ├── nginx.conf
│   └── package.json
├── docs/
├── .github/
│   ├── ISSUE_TEMPLATE/
│   └── workflows/
├── assets/
├── docker-compose.yml
├── .env.example
├── .gitignore
├── LICENSE
└── README.md
```

## Roadmap before real-world launch

- [ ] Verify cloud provider account, quota, model and Telugu quality
- [ ] Add proper image upload endpoint and evaluate a vision model on locally relevant crop images
- [ ] Integrate weather using a documented provider and display coordinates, source and update time
- [ ] Integrate official AGMARKNET/e-NAM market data; display market, commodity, unit, date and source
- [ ] Maintain an official-source registry for central and state schemes; show verification date and application links
- [ ] Add reviewed agronomy knowledge for major crops and districts
- [ ] Add authentication, authorization, database migrations, backups and privacy controls before storing identifiable farmer data
- [ ] Add rate limiting, abuse protection, monitoring and deployment secrets
- [ ] Conduct field testing with farmers and local agricultural experts
- [ ] Complete accessibility, mobile and security testing

## Contributing

Please read `CONTRIBUTING.md` before submitting changes. Report bugs through GitHub Issues. Do not include API keys, phone numbers, personal farmer records or other sensitive information in issues.

## License

MIT. See `LICENSE`.

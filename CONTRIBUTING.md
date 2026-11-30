# Contributing to Mana Rythu

Thank you for helping improve Mana Rythu.

## Before submitting
- Open an issue describing the change or bug.
- Keep Telugu and English user experiences consistent.
- Never commit `.env`, API keys, passwords, personal farmer records or private datasets.
- Clearly label simulated data. Never present sample weather, mandi prices or scheme information as live.
- Agricultural recommendations must be reviewed against reliable local sources and must communicate uncertainty.

## Local checks
Backend:
```bash
cd backend
python -m pytest
```
Frontend:
```bash
cd frontend
npm install
npm run build
```
Full application:
```bash
docker compose up --build
```

## Pull requests
Include a concise description, testing performed, screenshots for UI changes, data-source references for live-data changes, and any known limitations.

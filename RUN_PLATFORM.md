# Launch the platform

```bash
cd /Users/hagar/Documents/Repos/Testing/ai-qa-testing-platform/backend && source ../.venv/bin/activate && uvicorn main:app --reload --port 8000
```

Open: http://localhost:8000

First-time setup (only if the venv is missing deps):

```bash
cd /Users/hagar/Documents/Repos/Testing/ai-qa-testing-platform && source .venv/bin/activate && pip install -r backend/requirements.txt
```

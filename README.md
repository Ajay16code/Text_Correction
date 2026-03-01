# SmartWrite AI (Full Project)

SmartWrite AI includes:

- `backend/` FastAPI API (SymSpell + T5-small + Firebase token verification)
- `frontend/` Next.js app (Firebase auth, editor, correction history)
- `ml/` notebook for fine-tuning T5-small
- `extension/` Chrome extension (Manifest V3)

## 1) Backend setup (Windows PowerShell)

```powershell
cd backend
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
Copy-Item .env.example .env
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

## 2) Frontend setup (Windows PowerShell)

```powershell
cd frontend
npm install
Copy-Item .env.example .env.local
npm run dev
```

## 3) Run tests

```powershell
cd backend
pytest

cd ..\frontend
npm run test
```

## 4) Chrome extension

1. Open Chrome `chrome://extensions`
2. Enable Developer Mode
3. Load unpacked extension from `extension/`
4. Set backend URL in extension popup

## Firebase Firestore structure

- Collection: `users/{uid}/correctionSessions/{sessionId}`
  - `originalText`
  - `correctedText`
  - `corrections[]`
  - `createdAt`
# Text_Correction

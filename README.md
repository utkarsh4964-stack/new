# LeadPilot AI — Complete Deployment & Revenue Guide

## What is this?
LeadPilot AI is a SaaS product that helps Indian SMBs (real estate agents, coaches,
freelancers, CA firms) never lose a lead due to poor follow-up. The AI analyzes leads
and writes ready-to-send WhatsApp/Email follow-up messages.

---

## Project Structure
```
leadpilot/
├── backend/
│   ├── main.py           ← FastAPI backend (Python)
│   ├── requirements.txt  ← Python dependencies
│   └── render.yaml       ← Render.com deployment config
└── frontend/
    └── index.html        ← Complete single-file React-style frontend
```

---

## STEP 1 — Local Setup (15 minutes)

### Backend
```bash
cd backend
python -m venv venv
source venv/bin/activate      # Windows: venv\Scripts\activate
pip install -r requirements.txt
export ANTHROPIC_API_KEY=sk-ant-your-key-here
uvicorn main:app --reload --port 8000
```
API is now live at http://localhost:8000

### Frontend
```bash
cd frontend
# Just open index.html in your browser — no build step needed
```

---

## STEP 2 — Deploy Backend to Render (free, 10 minutes)

1. Push the `backend/` folder to a new GitHub repo
2. Go to https://render.com → New → Web Service
3. Connect your GitHub repo
4. Set:
   - Build Command: `pip install -r requirements.txt`
   - Start Command: `uvicorn main:app --host 0.0.0.0 --port $PORT`
5. Add environment variable: `ANTHROPIC_API_KEY = sk-ant-your-key`
6. Deploy — your API will be at: `https://your-app.onrender.com`

---

## STEP 3 — Deploy Frontend to Netlify (free, 5 minutes)

1. Open `frontend/index.html`
2. Find this line and update it:
   ```js
   const API_BASE = 'http://localhost:8000';
   ```
   Change to:
   ```js
   const API_BASE = 'https://your-app.onrender.com';
   ```
3. Go to https://app.netlify.com
4. Drag and drop `index.html` into Netlify → Done!
5. Optional: Add custom domain (leadpilot.in, ~₹800/year on Namecheap)

---

## STEP 4 — Set Up Payments (Razorpay, 2 hours)

1. Sign up at https://razorpay.com (free)
2. Complete KYC with your Aadhaar + PAN
3. Create subscription plans:
   - Starter: ₹999/month
   - Growth: ₹2,499/month
   - Agency: ₹7,999/month
4. Get your payment page links from Razorpay Dashboard
5. Replace the pricing buttons in index.html with Razorpay links

---

## STEP 5 — Get First 10 Customers (This Week)

### Target customers
- Real estate agents (search IndiaMart, JustDial)
- Insurance agents (LinkedIn: "LIC agent Delhi")
- Coaching institutes (Instagram: search "#coachingclasses")
- CA/tax firms (Sulekha.com)
- Digital marketing agencies (Facebook groups)

### WhatsApp outreach script (copy-paste)
```
Hi [Name], I noticed you're in [industry].

I built an AI tool called LeadPilot that automatically writes follow-up 
messages for your leads — so you never lose a client to silence again.

Would you like a FREE 7-day trial? Takes 5 min to set up.

Reply "YES" and I'll send you the link 🙏
```

### Revenue targets
| Week 1 | Month 1 | Month 3 | Month 12 |
|--------|---------|---------|----------|
| ₹5,000 | ₹25,000 | ₹1,50,000 | ₹10,00,000+ |
| 5 users | 25 users | 60 users | 400 users |

---

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | /register | Create new user account |
| GET | /me | Get current user info |
| GET | /leads | List all leads |
| POST | /leads | Create new lead |
| DELETE | /leads/{id} | Delete a lead |
| POST | /analyze | AI analyze a lead |
| GET | /dashboard | Dashboard metrics |
| GET | /health | Health check |

### Example API call
```bash
curl -X POST https://your-app.onrender.com/analyze \
  -H "Content-Type: application/json" \
  -H "x-api-key: demo_key_leadpilot_2024" \
  -d '{"lead_text": "Ravi from TechCorp, requested demo 3 days ago, no reply"}'
```

---

## Environment Variables

| Variable | Description |
|----------|-------------|
| ANTHROPIC_API_KEY | Your Anthropic API key (required) |

---

## Tech Stack
- Backend: Python 3.11 + FastAPI + SQLite + Anthropic SDK
- Frontend: Vanilla HTML/CSS/JS (no build step)
- AI: Claude claude-opus-4-5 via Anthropic API
- Database: SQLite (upgrade to PostgreSQL for production)
- Hosting: Render (backend) + Netlify (frontend)
- Payments: Razorpay

---

Built with Claude AI. Good luck — you've got this!

# Critiqon

**AI-powered career preparation platform**

Critiqon is an AI-powered career preparation platform that helps users improve their resumes, optimize ATS scores, discover relevant job opportunities, generate tailored cover letters, and prepare for interviews.

## Live Demo

🌐 **Website:** https://critiqon.com/

## Screenshots

### Dashboard
![Critiqon Dashboard](screenshots/dashboard.webp)

### AI Resume Analysis
![AI Resume Analysis](screenshots/resume-analysis.webp)

### Pricing Plans
![Critiqon Pricing Plans](screenshots/pricing-plans.webp)

### Sign In
![Critiqon Sign In](screenshots/sign-in.webp)

## Features

- AI-powered resume analysis
- ATS readiness scoring
- Resume feedback and improvement suggestions
- AI-based job matching
- Tailored cover letter generation
- AI interview preparation
- Interview history
- Career reports
- Free and paid subscription plans

## Technology Stack

- **Frontend:** TypeScript, CSS, JavaScript
- **Backend:** Python
- **Other:** HTML, Docker

## Local Development

### Backend

```bash
cd backend
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload
```

Backend: http://127.0.0.1:8000

API Documentation: http://127.0.0.1:8000/docs

### Frontend

Open a second terminal:

```bash
cd frontend
npm install
npm run dev
```

Frontend: http://localhost:5173

## License

See the [LICENSE](LICENSE) file for details.

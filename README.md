# Critiqon
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

**AI-powered career preparation platform**

Critiqon is an AI-powered career preparation platform that helps users improve their resumes, optimize ATS scores, discover relevant job opportunities, generate tailored cover letters, and prepare for interviews.

## Live Demo

🌐 **Website:** https://critiqon.com/

## Screenshots

### Dashboard
![Critiqon Dashboard](DashBoard.jpg)

### AI Resume Analysis
![AI Resume Analysis](ResumeAnalysis.jpg)

### Pricing Plans
![Critiqon Pricing Plans](Plans.jpg)

### Sign In
![Critiqon Sign In](SIGNIN_PAGE.jpg)

### Features
![Features](Features.png)

### Google Search
![Google Search](GoogleSearch.jpg)

### Home Page
![Home Page](Home_Page.jpg)

### Payment Page
![Payment Page](Payment_Page.jpg)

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
## Getting Started

### Prerequisites

Make sure you have installed:

- Python 3
- Node.js and npm
- Git
- A code editor (VS Code recommended)

### 1. Clone the Repository

git clone https://github.com/rohhannn/Critiqon.git

cd Critiqon

### 2. Backend Setup

cd backend

python3 -m venv venv

# macOS / Linux
source venv/bin/activate

# Windows
# venv\Scripts\activate

pip install -r requirements.txt

### 3. Configure Environment Variables

Create your own local environment configuration
using the environment variables required by the project.

You will need to provide your own API credentials
and service configuration.

Never commit API keys, passwords, tokens, or other
sensitive credentials to GitHub.

### 4. Start the Backend

uvicorn app.main:app --reload

Backend: http://127.0.0.1:8000

API Documentation: http://127.0.0.1:8000/docs

### 5. Start the Frontend

Open a second terminal:

cd frontend

npm install

npm run dev

Frontend: http://localhost:5173

## Contributing

Contributions, suggestions, and bug reports are welcome.

If you would like to contribute:

1. Fork this repository.
2. Create a new branch.
3. Make your changes.
4. Submit a pull request.

## License

This project is licensed under the MIT License.
See the [LICENSE](LICENSE) file for details.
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

# Critiqon

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

**AI-Powered Career Preparation Platform**

Critiqon is an AI-powered career preparation platform that helps users improve their resumes, optimize ATS scores, discover relevant job opportunities, generate tailored cover letters, and prepare for interviews.

## Live Demo

🌐 **Website:** https://critiqon.com/

## Screenshots

### 1. Dashboard
![Critiqon Dashboard](DashBoard.jpg)

### 2. AI Resume Analysis
![AI Resume Analysis](ResumeAnalysis.jpg)

### 3. Pricing Plans
![Critiqon Pricing Plans](Plans.jpg)

### 4. Sign In
![Critiqon Sign In](SIGNIN_PAGE.jpg)

### 5. Features
![Critiqon Features](Features.png)

### 6. Google Search
![Google Search](GoogleSearch.jpg)

### 7. Home Page
![Critiqon Home Page](Home_Page.jpg)

### 8. Payment Page
![Critiqon Payment Page](Payment_Page.jpg)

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
- Google authentication
- Online payment integration

## Technology Stack

- **Frontend:** React, TypeScript, JavaScript, CSS
- **Backend:** Python, FastAPI
- **Database:** SQL database (configured through DATABASE_URL)
- **Build Tool:** Vite
- **Authentication:** JWT and Google OAuth
- **AI Integration:** OpenAI API
- **Payments:** Razorpay
- **Storage:** Local Storage / Cloudinary
- **Email Service:** Resend
- **Other:** HTML, Docker

## Getting Started

Follow these instructions to download, configure, and run Critiqon locally.

### Prerequisites

Make sure you have installed:

- Python 3
- Node.js and npm
- Git
- VS Code or another code editor

### 1. Clone the Repository

```bash
git clone https://github.com/rohhannn/Critiqon.git
cd Critiqon
```

### 2. Backend Setup

Navigate to the backend directory:

```bash
cd backend
```

Create a Python virtual environment:

```bash
python3 -m venv venv
```

Activate the virtual environment.

**macOS / Linux**

```bash
source venv/bin/activate
```

**Windows**

```bash
venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

### 3. Configure Backend Environment Variables

Create a `.env` file inside the `backend` directory.

Configure the following variables using your own credentials:

```env
# Database
DATABASE_URL=your_database_connection_url

# Authentication
SECRET_KEY=your_secure_random_secret
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30

# OpenAI
OPENAI_API_KEY=your_openai_api_key
OPENAI_MODEL=gpt-4.1-mini

# Google Authentication
GOOGLE_CLIENT_ID=your_google_client_id

# Razorpay Payments
RAZORPAY_KEY_ID=your_razorpay_key_id
RAZORPAY_KEY_SECRET=your_razorpay_key_secret
RAZORPAY_WEBHOOK_SECRET=your_razorpay_webhook_secret

# Cloudinary Storage
CLOUDINARY_CLOUD_NAME=your_cloudinary_cloud_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_API_SECRET=your_cloudinary_api_secret
STORAGE_PROVIDER=local

# Email
RESEND_API_KEY=your_resend_api_key
EMAIL_FROM=your_verified_sender_email

# Application
APP_NAME=Critiqon
FRONTEND_URL=http://localhost:5173
AUTO_CREATE_TABLES=false
CORS_ORIGINS=http://localhost:5173
```

Generate a secure authentication secret:

```bash
python3 -c "import secrets; print(secrets.token_urlsafe(48))"
```

Replace all placeholders with your own credentials.

**Security:** Never upload `.env` files, API keys, passwords, or private credentials to GitHub.

### 4. Start the Backend

From the backend directory:

```bash
uvicorn app.main:app --reload
```

Backend URL:

http://127.0.0.1:8000

API Documentation:

http://127.0.0.1:8000/docs

### 5. Configure Frontend Environment Variables

Open a second terminal from the project root.

Create a `.env` file inside the `frontend` directory.

Add:

```env
VITE_API_URL=http://127.0.0.1:8000
VITE_GOOGLE_CLIENT_ID=your_google_client_id
```

Use your own Google OAuth Client ID.

### 6. Start the Frontend

Navigate to the frontend directory:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Frontend URL:

http://localhost:5173

## Contributing

Contributions, suggestions, bug reports, and improvements are welcome!

If you would like to contribute:

1. Fork this repository.
2. Create a new branch.
3. Make your changes.
4. Test your changes.
5. Submit a pull request.

## Security

- Never expose API keys or private credentials.
- Keep backend secrets in environment variables.
- Never commit `.env` files.
- Use your own API credentials and service accounts.
- Keep frontend variables limited to values safe for public browser access.

## License

Copyright (c) 2026 Rohan Sanjay Ranga.

Critiqon is licensed under the **MIT License**.

You are free to use, copy, modify, merge, publish, distribute, sublicense, and sell copies of the software, subject to the conditions in the MIT License.

See the [LICENSE](LICENSE) file for the complete license terms.

---

**Developed independently by Rohan Sanjay Ranga.**

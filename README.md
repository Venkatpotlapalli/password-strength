# 🔐 Password Strength Analyzer & Breach Detector

A cybersecurity-focused web application that evaluates password strength
and checks whether passwords have appeared in known data breaches.
Designed with privacy-first principles and real-time analysis.

## Project Overview

This project delivers a modern, professional password security web app with:

- Real-time password strength scoring (Weak, Medium, Strong)
- Criteria checks: length, uppercase, lowercase, numbers, and symbols
- Color-based strength meter with actionable suggestions
- Breach detection using a hash-based, k-anonymity style lookup
- Client-side SHA-256 hashing (no plaintext password storage)
- Clean, responsive, accessibility-friendly cybersecurity UI/UX
- Multi-page experience: Home, Breach Check, Security Tips, About Project

## Tech Stack

- Backend: Python (Flask)
- Frontend: HTML5, CSS3, Vanilla JavaScript

## Security Model

- Passwords are never stored in the browser or backend.
- Raw passwords are hashed client-side with SHA-256.
- Only a short hash prefix is queried from the backend endpoint.
- Breach data is a mock dataset for demonstration (safe for local testing).

## Folder Structure

```text
.
├── app.py
├── requirements.txt
├── README.md
├── templates/
│   ├── base.html
│   ├── index.html
│   ├── breach.html
│   ├── tips.html
│   └── about.html
└── static/
    ├── css/
    │   └── styles.css
    └── js/
        ├── main.js
        ├── analyzer.js
        └── breach.js
```

## Run Locally

1. Create and activate a virtual environment.
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Run the app:
   ```bash
   python app.py
   ```
4. Open `http://127.0.0.1:5000`.

## Notes

- The breach checker currently uses a mock corpus. You can replace it with a production source in `app.py`.
- For production deployment, run Flask behind a WSGI server (for example, `gunicorn`).

# Personal Portfolio — Streamlit

An interactive personal portfolio web app built with **Streamlit**, featuring animated sections, a light/dark theme toggle, and a downloadable resume. Deployed live on Streamlit Community Cloud.

**Live App:** https://edytmjczhyuemtuwzwxlwq.streamlit.app/

## Use Case

A self-contained data science portfolio that showcases projects, skills, and contact information — all in a Python-native web app without any HTML/CSS/JavaScript frontend work. Demonstrates Streamlit for rapid web UI development.

## Features

- Five navigable sections: Home, About, Projects, Skills, Contact
- Light / dark theme toggle (persisted in session state)
- Lottie animations on each page (loaded from LottieFiles CDN)
- Skill progress bars with badge labels (Expert / Advanced / Intermediate)
- Project cards with GitHub source code badges
- Contact form with validation
- Sidebar with phone, email, LinkedIn, GitHub links
- One-click resume download (PDF)

## Sections

| Section | Content |
|---|---|
| Home | Introduction, passion and journey expandable cards |
| About | Education history, certifications, key highlights, professional attributes |
| Projects | Data Analysis Tool, Sales Dashboard, DSA Evaluation Tool — with descriptions and tech tags |
| Skills | Programming, Visualisation, Data Analysis, Cloud & Big Data — with progress bars |
| Contact | Name / email / message form |

## Tech Stack

| Layer | Tools |
|---|---|
| Language | Python 3 |
| Web Framework | Streamlit |
| Animations | streamlit-lottie, requests (LottieFiles CDN) |
| Deployment | Streamlit Community Cloud |

## Prerequisites

- Python 3.7 or higher

## Installation

```bash
pip install streamlit streamlit-lottie requests
```

## Running

```bash
streamlit run "personal portfolio.py"
```

The app opens at `http://localhost:8501` by default.

## Project Structure

```
personal-portfolio-streamlit/
├── personal portfolio.py           # Main Streamlit app (run this)
├── Resume.pdf                      # Downloadable resume (must be present)
└── streamlit personal portfolio link.txt   # Live deployment URL
```

## Output & Results

A fully functional portfolio web app with animated pages, interactive navigation, and a contact form. Deployed and publicly accessible via Streamlit Community Cloud.

## Notes

- `Resume.pdf` must be in the same directory as the script — the sidebar download button reads it at runtime
- Lottie animations load from the LottieFiles CDN; they will silently skip if the URLs are unavailable or rate-limited
- The theme toggle uses `st._config.set_option()` which triggers a page rerun to apply the new theme
- To deploy to Streamlit Community Cloud, push the repo to GitHub and connect it at share.streamlit.io

# 🌈 Moodify

Moodify is an AI-powered mood companion built with Flask. It detects the emotion behind what you type, then responds through a matching AI persona with empathetic conversation, mood-based activities, motivational quotes, and relaxing mini-games — all backed by a personal mood history and analytics dashboard.

## ✨ Features

- **Emotion Detection** – Classifies text into 7 emotions (joy, sadness, anger, fear, surprise, love, neutral) using a Hugging Face transformer model (`j-hartmann/emotion-english-distilroberta-base`), with a keyword-based fallback if the model is unavailable.
- **AI Mood Personas** – Each emotion is paired with its own character (name, avatar, personality, and tone), so chat responses feel personal rather than generic.
- **AI-Generated Chat Responses** – Supports response generation via a locally-hosted Llama 3.2 model (through [Ollama](https://ollama.com)), with a built-in fallback response system when Llama isn't available.
- **Mood History & Analytics** – Every entry is logged per user, with a dashboard to track emotional trends over time.
- **Relaxing Mini-Games** – Includes built-in games (e.g. calm breathing exercise, Flappy-style game) to help users de-stress.
- **Motivational Quotes** – Mood-specific quotes pulled from `quotes.json` to match how you're feeling.
- **User Accounts** – Signup/login system with hashed passwords (Flask-SQLAlchemy + Werkzeug security).

## 🛠️ Tech Stack

- **Backend:** Flask, Flask-SQLAlchemy
- **AI/NLP:** Hugging Face Transformers (emotion classification), Llama 3.2 via Ollama (optional, for richer chat responses)
- **Database:** SQLite
- **Frontend:** HTML, CSS, vanilla JavaScript

## 📂 Project Structure

```
Moodify/
├── app.py                 # Main Flask app: routes, models, emotion detection, personas
├── ai_test.py              # Standalone DB migration script (adds missing columns to an existing DB)
├── quotes.json             # Mood-based motivational quotes
├── requirements.txt         # Python dependencies
├── static/
│   ├── main.js
│   ├── styles.css
│   └── games/               # Mini-games (calm breathing, flappy)
└── templates/
    ├── index.html           # Main app UI
    ├── login.html           # Login/signup page
    └── index2.html
```

## 🚀 Getting Started

### Prerequisites
- Python 3.9+
- [Ollama](https://ollama.com) with the `llama3.2` model pulled (optional — only needed for AI-generated chat replies; the app falls back gracefully without it)

### Installation

```bash
# Clone the repo
git clone https://github.com/<your-username>/moodify.git
cd moodify

# Create a virtual environment
python -m venv venv
source venv/bin/activate    # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

### Environment Variables

Create a `.env` file in the project root (this is git-ignored):

```
SECRET_KEY=your-own-secret-key
DATABASE_URL=sqlite:///mood_app.db
```

### Run the App

```bash
python app.py
```

The app will be available at `http://127.0.0.1:5000`.

> Note: On first run, Flask-SQLAlchemy will create the SQLite database automatically inside an `instance/` folder.

## 🎮 Mini-Games

Calming and distracting games are served from `static/games/` and can be played directly from within the app when you need a mental break.

## 📊 Roadmap Ideas

- [ ] Add more mini-games
- [ ] Deploy a hosted demo
- [ ] Mobile-responsive UI polish
- [ ] Mood trend export (CSV/PDF)

## 🤝 Contributing

This was built as a college software group project. Contributions, issues, and feature requests are welcome — feel free to open a pull request.

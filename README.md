# ByteNewz

ByteNewz is a news web app that scrapes headlines from Hindustan Times, summarizes them with a DistilBART model, and builds a personalized feed from each user's likes and dislikes. It can also read summaries aloud.

## Features

- **News scraping:** a Python scraper covering 18 categories, from national and world news to individual states and cities
- **Summaries:** the `sshleifer/distilbart-cnn-12-6` model from Hugging Face
- **Personalized feed:** each user has category weights that change with every like and dislike
- **Text-to-speech:** summaries read aloud with the browser's Web Speech API
- **Accounts:** sign-up and sign-in with bcrypt password hashing and JWT

## Tech stack

| Part | Technology |
|---|---|
| Client | React, React Router, Vite, Axios |
| Server | Node.js, Express |
| Database | MongoDB with Mongoose |
| Scraping | Python, Requests, Beautiful Soup |
| Summaries | Hugging Face Transformers (DistilBART) |

## Project structure

```
Client/                     React app
Server/index.js             REST API
Server/models/              Mongoose models
Server/news-scraper.py      Scrapes and summarizes articles
Server/personalize_news.py  Builds a user's feed from their category weights
Server/weight_processsor.py Updates category weights after a like or dislike
Server/news.json            Latest scraped articles
```

## Run it locally

You need Node.js 20 or later, Python 3, and MongoDB on port 27017.

**1. Start the server:**

```bash
cd Server
npm install
cp .env.example .env
```

Set `JWT_SECRET` in `.env`. You can generate one with `openssl rand -hex 32`. Then run:

```bash
npm start
```

The API runs on <http://localhost:5000>. On macOS, AirPlay Receiver may already be using port 5000. If so, turn it off in System Settings, because the client expects this port.

**2. Start the client in a second terminal:**

```bash
cd Client
npm install
npm run dev
```

Open <http://localhost:5173>.

**3. Refresh the news (optional).** The repository includes scraped sample articles, so the app works without this step. The first run downloads the DistilBART model. On Windows, use `python` instead of `python3`.

```bash
cd Server
python3 -m pip install -r requirements.txt
python3 news-scraper.py
```

## Team

| Name | Role |
|---|---|
| Sameeth | Frontend development |
| Ajay | Frontend development |
| Tejkiran | Backend development |
| Raviteja | Web scraping, personalization, frontend |
| Aasish | Web scraping, personalization, frontend |
| Rahul | UI/UX design |

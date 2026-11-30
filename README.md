# Islam Guide — API

Express API behind **Islam Guide / نور الحق**, a multilingual Islamic reference and community platform. It serves curated content (Quran verses, hadiths, articles, prophets, scholars, history, myths, contributions, demographics) and powers an AI assistant, a public Q&A feed and visitor testimonies.

[![Node.js](https://img.shields.io/badge/Node.js-18%2B-339933?logo=node.js&logoColor=white)](https://nodejs.org)
[![Express](https://img.shields.io/badge/Express-4.x-000000?logo=express&logoColor=white)](https://expressjs.com)
[![MongoDB](https://img.shields.io/badge/MongoDB-Atlas-47A248?logo=mongodb&logoColor=white)](https://www.mongodb.com)
[![Gemini](https://img.shields.io/badge/Google-Gemini-4285F4?logo=google&logoColor=white)](https://aistudio.google.com)

---

## Features

- **Sheikh AI chat** — conversational assistant in English, Arabic or French, with conversation history persisted per session.
- **Community questions** — visitors post a question; the API stores it and generates an AI answer automatically. Answers and likes are supported.
- **Testimonies** — moderated stories with like counters.
- **Reference content** exposed as JSON:
  - Quran verses with translation and context,
  - hadiths with source and narrator,
  - articles, myths and the five pillars,
  - prophets, scholars and historical events,
  - Muslim contributions to civilisation,
  - population statistics and projections.
- Health endpoint for uptime checks.

---

## Stack

| Layer | Technology |
|---|---|
| Runtime | Node.js 18+ |
| HTTP | Express 4 |
| Database | MongoDB + Mongoose 7 |
| AI | Google Gemini (`gemini-2.5-flash`) |
| Deployment | Render (`render.yaml`) |

---

## Endpoints

### AI and community

| Method | Route | Description |
|---|---|---|
| `POST` | `/api/chat` | Chat with Sheikh AI (`message`, `sessionId`, `history`) |
| `GET` | `/api/questions` | Latest 100 questions with answers |
| `POST` | `/api/questions` | Create a question and trigger an AI answer |
| `POST` | `/api/questions/:id/answer` | Add a community answer |
| `POST` | `/api/questions/:id/like` | Like a question |
| `GET` | `/api/testimonies` | Approved testimonies |
| `POST` | `/api/testimonies` | Submit a testimony |
| `POST` | `/api/testimonies/:id/like` | Like a testimony |

### Reference content

| Method | Route | Description |
|---|---|---|
| `GET` | `/api/quran-verses` | Quran verses |
| `GET` | `/api/hadiths` | Hadith collection |
| `GET` | `/api/articles` | Articles |
| `GET` | `/api/myths` | Common misconceptions |
| `GET` | `/api/pillars` | Five pillars |
| `GET` | `/api/prophets` | Prophets |
| `GET` | `/api/scholars` | Scholars and scientists |
| `GET` | `/api/events` | Historical timeline |
| `GET` | `/api/contributions` | Contributions to civilisation |
| `GET` | `/api/population` | Demographics and projections |
| `GET` | `/api/health` | Health check |

---

## Getting started

### Prerequisites

- Node.js 18+
- MongoDB (local or Atlas)
- A Gemini API key from [Google AI Studio](https://aistudio.google.com)

### Install

```bash
git clone https://github.com/mouhibbenzina/islam-guide.git
cd islam-guide
npm install
cp .env.example .env
```

`.env`:

| Variable | Description | Required |
|---|---|---|
| `MONGODB_URI` | MongoDB connection string | Yes |
| `GEMINI_API_KEY` | Google Gemini API key | Yes |
| `FRONTEND_URL` | Allowed frontend origin | No |
| `PORT` | HTTP port (default `5000`) | No |

### Run

```bash
npm start          # http://localhost:5000
```

Then start the [frontend](https://github.com/mouhibbenzina/islam-guide-frontend) and point `REACT_APP_API_URL` to this server.

---

## Deployment

`render.yaml` describes a Render web service. Configure the environment variables in the dashboard; `.env` is intentionally excluded from version control.

---

## Notes

- AI answers are generated automatically and can contain mistakes: they are a study aid, not a religious ruling. Always verify with qualified scholars.
- The API has no authentication or rate limiting on community endpoints; add both before exposing it at scale.
- CORS is restricted by `FRONTEND_URL` when set.

Part of **Islam Guide** — see the [React frontend](https://github.com/mouhibbenzina/islam-guide-frontend).

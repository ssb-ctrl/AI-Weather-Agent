# AI Weather Agent

A weather assistant I built with **Node.js**, **Google Gemini API**, and **WeatherAPI**, with a **React + Vite** chat frontend.

You type a weather question in plain language (or Hinglish), Gemini works out which cities and dates you mean, the backend pulls live data from WeatherAPI, and Gemini turns the raw data into a readable answer with weather cards in the UI.

## 🚀 Features

* Ask about the weather in natural language
* Check multiple cities in a single query
* Current weather plus future forecasts
* Gemini extracts city and date from your message
* JSON-based routing between the AI and the weather API
* React chat UI with weather cards
* Local development with `.env` support

## 🛠️ Tech Stack

* Node.js
* Google Gemini API (`@google/genai`)
* WeatherAPI
* dotenv
* Express
* React
* Vite
* Axios

## ⚙️ Installation

Install backend dependencies:

```bash
cd backend
npm install
```

Create `backend/.env`:

```env
GEMINI_API_KEY=YOUR_GEMINI_API_KEY
WEATHER_API_KEY=YOUR_WEATHER_API_KEY
```

Start the backend (from the `backend` directory):

```bash
npm start
```

Install frontend dependencies, create `frontend/.env` with the backend URL, and start the React app (from another terminal):

```bash
cd frontend
npm install
```

```env
VITE_API_URL=http://localhost:5000
```

```bash
npm run dev
```

Open the Vite URL shown in the terminal (usually `http://localhost:5173`).

## 💡 Example Queries

```text
Weather in Kolkata today
Weather in Delhi today and Mumbai tomorrow
Is it going to rain in Bengaluru on 2026-12-25?
Weather in Chennai right now
```

## 🔄 Agent Workflow

1. You send a query from the chat UI.
2. Gemini reads it and returns JSON with the cities and dates to look up.
3. The backend calls WeatherAPI for each location.
4. Gemini summarizes the returned weather data in plain English.
5. The chat UI shows the reply along with weather cards for each city.

## 📸 Sample Interaction

```text
Ask me about the weather anywhere.
> Weather in Delhi today

Delhi is around 24°C with clear skies and low humidity.
```

## 🎯 What I Learned

Through this project, I learned:

* Integrating external APIs (Gemini and WeatherAPI)
* Prompt engineering for reliable structured JSON output
* Keeping secrets out of source control with `.env`
* Designing a multi-step AI agent flow
* Handling LLM responses safely and parsing them
* Building a full-stack app with Express and React + Vite

## 📌 Future Improvements

* Location auto-detection from the browser
* Weather charts and multi-day forecast views
* Severe weather alerts
* Per-user conversation history
* Support for more AI providers and tools

## 👨‍💻 Author

Satya

GitHub: [@ssb-ctrl](https://github.com/ssb-ctrl)

# Exam Cracker AI

A production-level, AI-powered study assistant built with Next.js, TypeScript, Tailwind CSS, and Framer Motion.

## 🚀 Quick Start

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000)

## ✨ Features

| Feature | Description |
|---|---|
| 📤 PDF Upload | Upload PDF/TXT files with drag-and-drop |
| 🤖 AI Chat | ChatGPT-like chat about your material |
| 🧠 Summarization | Short & detailed AI summaries |
| 📝 Quiz Generator | MCQ quizzes with scoring |
| 🎯 Topic Predictor | Predicted exam topics with confidence % |
| ⚡ Last Night Revision | Ultra-condensed bullet-point notes |
| 📊 Analytics | Week area charts, score trends, radar |

## 🔑 OpenAI Integration (Optional)

Copy `.env.local.example` → `.env.local` and add your OpenAI API key:

```env
OPENAI_API_KEY=sk-...your-key-here...
```

Without a key, the app uses smart mock AI that reads from your actual document content.

## 🛠️ Tech Stack

- **Framework**: Next.js 15 (App Router) + TypeScript
- **Styling**: Tailwind CSS + Custom CSS (glassmorphism)
- **Animations**: Framer Motion
- **Charts**: Recharts  
- **State**: Zustand (persisted to localStorage)
- **PDF Parsing**: pdf-parse
- **Icons**: Lucide React
- **AI**: OpenAI GPT-3.5 / Smart Mock AI

## 📂 Project Structure

```
src/
├── app/
│   ├── api/          # API routes (upload, chat, quiz, summarize, predict)
│   ├── upload/       # PDF upload page
│   ├── chat/         # AI chat page
│   ├── summarize/    # Summarization page
│   ├── quiz/         # Quiz generator page
│   ├── topics/       # Topic prediction & revision page
│   ├── analytics/    # Analytics & weak area detection page
│   └── page.tsx      # Dashboard
├── components/
│   └── Sidebar.tsx   # Animated sidebar navigation
├── lib/
│   └── mockAI.ts     # Smart mock AI service
└── store/
    └── appStore.ts   # Zustand global state
```

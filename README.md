# Meeting AI — Frontend Dashboard

An interactive web interface for the **AI Meeting Intelligence Platform**. This dashboard allows users to upload meeting recordings, view automated transcriptions with speaker identification, analyze key takeaways, and interact with meetings through an AI-powered RAG chatbot.

---

## 🛠️ Tech Stack

- **Framework:** Next.js (React)
- **Styling:** Tailwind CSS
- **UI Components:** Shadcn UI / Lucide Icons
- **Charts & Analytics:** Recharts / Chart.js
- **API Client:** Axios

---

## ✨ Features

- 🎙️ Upload meeting audio/video
- 📝 Automated meeting transcription
- 👥 Speaker identification
- 📌 Meeting summaries
- ✅ Action items and decisions
- 📊 Meeting analytics
- 🤖 AI-powered RAG chatbot
- 🔊 Audio player synchronized with transcript
- 📱 Responsive dashboard

---

## 📂 Project Structure

```text
meeting-ai-frontend/
├── src/
│   ├── app/
│   │   ├── dashboard/       # Main meeting dashboard
│   │   ├── meeting/[id]/    # Meeting viewer
│   │   └── upload/          # Audio/Video uploader
│   │
│   ├── components/          # Reusable UI components
│   │   ├── AudioPlayer.tsx  # Transcript-synced player
│   │   ├── SummaryCard.tsx  # Summary, actions & decisions
│   │   ├── ChatWidget.tsx   # RAG AI chatbot
│   │   └── Analytics.tsx    # Participation & sentiment charts
│   │
│   └── lib/                 # API helpers and utilities
│
├── public/                  # Static assets and icons
├── package.json
└── README.md

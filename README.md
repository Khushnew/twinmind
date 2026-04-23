# TwinMind — Live Suggestions App

TwinMind is a real-time AI-powered conversation assistant that listens, transcribes, and generates contextual suggestions to help you respond smarter in live conversations.

It runs entirely in the browser — no backend required.

---

## 🚀 Features

### 🎤 Real-Time Audio Processing
- Uses the MediaRecorder API for continuous recording  
- Automatically chunks audio every configurable interval  
- Supports multiple codecs (webm/opus → ogg → mp4 fallback)  
- Each chunk is sent to Whisper for transcription  
- Clean async pipeline prevents timing drift  

---

### 🧠 Context-Aware Suggestions (Core Feature)

TwinMind doesn’t just generate random responses — it understands the conversation state first.

The model:
- Analyzes the full transcript (topic awareness)
- Focuses on recent chunks (recency)
- Avoids repetition using previous suggestions (last 9)

It then decides what kind of help you actually need:
- If multiple questions are unanswered → generates multiple ANSWERs
- If a claim seems weak → triggers FACT_CHECK
- If conversation stalls → suggests TALKING_POINT or QUESTION_TO_ASK

All prompt logic is fully customizable in settings.

---

### 🎯 Suggestion Types

Each suggestion is visually distinct:

| Type              | Color   | Purpose |
|------------------|--------|--------|
| ANSWER           | Green  | Direct response to a question |
| FACT_CHECK       | Yellow | Verify or challenge claims |
| TALKING_POINT    | Purple | Add value or direction |
| QUESTION_TO_ASK  | Blue   | Keep conversation flowing |
| CLARIFICATION    | Teal   | Resolve ambiguity |

UI behavior:
- New suggestions slide to the top  
- Older suggestions fade to 45% opacity  
- Clear visual badges + left-border accents  

---

### 💬 Interactive Chat (Streaming)

- Click any suggestion to expand it into a full response  
- Uses streaming LLM output (token-by-token)  
- Shows a live cursor indicator  
- Maintains 12-turn conversation history per session  
- Display text and model prompt are decoupled for better responses  

---

### 📦 Export for Evaluation

Export your session as a structured JSON:

```json
{
  "transcript": [...],
  "suggestionBatches": [...],
  "chat": [...]
}
⚙️ Fully Customizable Settings

Everything is editable:

Model name
Prompt templates
Chunk duration
Context window size

Includes:

Sensible defaults
One-click reset to original config
🏗️ Architecture

Frontend-only (no backend required)

All API calls go directly from the browser to Groq
API key is stored in localStorage
No server, no database

This means:

Instant deployment
Zero hosting cost
Full control on client side
🛠️ Tech Stack
HTML / CSS / JavaScript (Vanilla)
MediaRecorder API
Whisper (speech-to-text via Groq)
Groq LLM API (for suggestions + chat)
🚀 Deployment
Copy the HTML file into your project
Push to GitHub
Deploy using Vercel or Netlify
Open the app in your browser
Paste your Groq API key in the Settings panel

Done.

🔐 Security Note
Your API key is stored in localStorage
This is fine for personal/demo use
For production, consider a proxy backend to protect keys
🧪 Use Cases
Interviews
Sales calls
Meetings
Debates
Presentations
Language practice
⚠️ Limitations
Depends on browser support for MediaRecorder
Requires microphone permissions
API key exposed client-side
Latency depends on network + model speed
💡 Future Improvements
Speaker diarization
Multi-language support
Mobile optimization
Secure backend proxy
Real-time collaboration

# TwinMind — Live Suggestions App

TwinMind is a real-time AI-powered conversation assistant that listens, transcribes, and generates contextual suggestions to help you respond smarter in live conversations.

It runs entirely in the browser with no backend required.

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

TwinMind understands the conversation before generating suggestions.

The model:
- Analyzes the full transcript (topic awareness)
- Focuses on recent chunks (recency)
- Avoids repetition using previous suggestions (last 9)

It dynamically decides what you need:
- Multiple unanswered questions → multiple ANSWERs  
- Weak or questionable claims → FACT_CHECK  
- Stalled conversation → TALKING_POINT or QUESTION_TO_ASK  

All prompt logic is fully customizable.

---

### 🎯 Suggestion Types

| Type              | Color   | Purpose |
|------------------|--------|--------|
| ANSWER           | Green  | Direct response |
| FACT_CHECK       | Yellow | Verify claims |
| TALKING_POINT    | Purple | Add insight |
| QUESTION_TO_ASK  | Blue   | Drive conversation |
| CLARIFICATION    | Teal   | Resolve ambiguity |

UI behavior:
- New suggestions appear at the top  
- Older suggestions fade to 45% opacity  
- Clear visual hierarchy with badges and borders  

---

### 💬 Interactive Chat (Streaming)

- Click a suggestion to expand it into a full response  
- Token-by-token streaming output  
- Live cursor indicator  
- Maintains 12-turn conversation history  
- Display text and model prompt are decoupled  

---

### 📦 Export

Export a full session as structured JSON:

```json
{
  "transcript": [...],
  "suggestionBatches": [...],
  "chat": [...]
}

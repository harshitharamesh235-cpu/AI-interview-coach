# AI Interview Coach — Tailored Mock Interviews

An interactive, full-stack mock interview platform powered by AI. It helps candidates practice answering realistic questions tailormade for their target roles under timed conditions, giving real-time qualitative and quantitative feedback.

---

## 🌟 Key Features

- **Tailored Mock Question Bank**: Generates exactly 5 realistic, role-specific questions using the Anthropic Claude API based on target job title, focus (Technical, Behavioral, or Mixed), and difficulty (Easy, Medium, Hard).
- **Dual Response Modes**: 
  - **Type Answer**: Candidates write their response directly.
  - **Speak Answer**: Live audio capture directly from the microphone (using browser MediaRecorder API), or drag-and-drop file upload.
- **Deep Performance Metrics**:
  - **STAR Structure**: Analyzes Situation, Task, Action, and Result coverage for behavioral answers.
  - **Technical Depth**: Validates factual accuracy and domain depth.
  - **Grammar & Spell Checks**: Flags typos and phrasing issues.
  - **Speech Delivery Metrics**: Calculates speaking pace (WPM), voice expressiveness (pitch variance), hesitations (silence ratio), and projection stability (volume consistency).
- **Suggested Model Answers**: Displays an AI-written optimal response (100-150 words) for each mock question.
- **Session Dashboard**: Aggregates grades and displays a performance category breakdown bar chart on session completion.

---

## 🛠️ System Requirements

### 1. FFmpeg Installation (Mandatory for Local Audio Processing)
To run transcription and speech analytics locally, **FFmpeg** must be installed and added to your system path.

- **Windows**:
  1. Download the static build ZIP from [Gyan.dev FFmpeg Builds](https://www.gyan.dev/ffmpeg/builds/).
  2. Extract the folder (e.g. to `C:\ffmpeg`).
  3. Search for "Edit the system environment variables" in your Windows search bar, click "Environment Variables", locate `Path` under System variables, click Edit, and add `C:\ffmpeg\bin`.
  4. Verify installation by running in a new PowerShell window:
     ```powershell
     ffmpeg -version
     ```
- **macOS**:
  ```bash
  brew install ffmpeg
  ```
- **Linux (Ubuntu/Debian)**:
  ```bash
  sudo apt update
  sudo apt install ffmpeg
  ```

*Note: If FFmpeg or machine learning libraries are missing from your environment, the backend automatically falls back to its built-in Mock engines, ensuring full app testability.*

---

## 🚀 Quick Start Guide

### 1. Setup Backend
1. Clone the project and navigate to the backend folder:
   ```bash
   cd backend
   ```
2. Create and activate a virtual environment:
   ```bash
   python -m venv venv
   # On Windows (PowerShell):
   .\venv\Scripts\Activate.ps1
   # On macOS/Linux:
   source venv/bin/activate
   ```
3. Install Python requirements:
   ```bash
   pip install -r requirements.txt
   ```
4. Create a `.env` file in the project root:
   ```env
   ANTHROPIC_API_KEY=your_key_here
   WHISPER_MODEL=base
   DATABASE_URL=sqlite:///./storage/sessions.db
   FRONTEND_ORIGIN=http://localhost:5173
   MOCK_SERVICES=true
   ```
   *(Set `MOCK_SERVICES=false` to use live Anthropic Claude API evaluation calls once you have filled in your `ANTHROPIC_API_KEY`).*

5. Start the FastAPI server:
   ```bash
   python -m uvicorn main:app --reload --port 8000
   ```

### 2. Setup Frontend
1. Open a new terminal window and navigate to the frontend folder:
   ```bash
   cd frontend
   ```
2. Install Node packages:
   ```bash
   npm install
   ```
3. Start the Vite development server:
   ```bash
   npm run dev
   ```
4. Open your browser and navigate to `http://localhost:5173`.

---

## 🧪 Running Automated Tests

Run E2E backend routing unit tests using pytest:
```bash
cd backend
.\venv\Scripts\python -m pytest tests/ -s
```

---

## 🎤 Microphone & Browser Support

- **Browser Permission**: When switching to **Speak Answer**, click Allow when the browser prompts for microphone permissions. If denied, a helpful error message is rendered inline and you can fall back to the File Upload tab.
- **File Upload Fallback**: If you prefer or are running on a browser with restricted microphone access, you can drag-and-drop or select any pre-recorded audio file (`.wav`, `.mp3`, `.webm`, or `.m4a`) directly under the "Upload Audio" tab.

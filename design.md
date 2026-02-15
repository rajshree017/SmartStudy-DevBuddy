# System Design Document

## Project Architecture
SmartStudy Dev Buddy follows a modular AI-based architecture:

- Frontend: React Web App
- Backend: FastAPI
- AI Engine: OpenAI/Gemini API
- Database: Firebase/MongoDB

---

## Core Modules

### 1. Learning Assistant
Explains any topic in simple language with examples.

### 2. Notes Summarizer
Converts long notes/PDF/text into short summaries instantly.

### 3. Quiz Generator
Creates MCQs and practice questions from user notes.

### 4. Code Debugging Assistant
Detects errors in code and provides fixes with explanation.

### 5. Personalized Roadmap Builder
Builds a step-by-step learning roadmap based on user goals.

---

## User Flow

1. User logs in
2. Selects feature (Explain / Summarize / Quiz / Debug)
3. AI processes request via API
4. Output displayed instantly
5. User can save results for later

---

## Future Enhancements

- Regional language support for Bharat users
- Voice-based learning assistant
- Mobile app version using React Native
- Offline study mode

---

## Goal

To make learning + coding easier, faster, and accessible for every student in Bharat.

# 📚 Ask My Notes – AI-Powered Study Assistant

**An intelligent study companion that transforms your notes into an interactive learning experience using AI, autonomous agents, and voice interaction.**

## 🚀 About the Project

Ask My Notes is an AI-powered study assistant designed to help students learn more efficiently by interacting with their own study materials.

Instead of manually searching through lengthy PDF documents, students can upload their notes, ask questions, and receive relevant answers based on their learning materials.

The application also integrates AI agents to support personalized learning through study plans, quizzes, and intelligent assistance. Voice interaction makes learning more natural and accessible.

## ✨ Features

- **AI-Powered Question Answering:** Ask questions and receive answers based on uploaded study materials.
- **PDF Processing:** Extract and process information from PDF documents.
- **Intelligent Notes Retrieval:** Retrieve relevant information from stored study materials.
- **AI Study Assistant:** Get assistance with understanding and revising academic topics.
- **Multi-Agent Study Support:** Use specialized AI agents for researching notes and generating study plans.
- **Automatic Study Planning:** Generate structured study plans based on selected topics.
- **Quiz Generation:** Create practice questions to test your understanding.
- **Live Voice Interaction:** Interact with the AI study assistant through real-time voice conversations.
- **User-Friendly Interface:** Access study assistance through an interactive web application.

## 🛠️ Technologies Used

### Frontend
- React.js
- Vite
- HTML
- CSS
- JavaScript

### Backend
- Python
- FastAPI
- ChromaDB

### AI and Agent Integration
- Gemini API
- CrewAI
- Groq API (if used in the configured application)

### Development Tools
- Visual Studio Code
- Git
- GitHub

## 📂 Project Structure

```text
ask-my-notes/
│
├── backend/
│   ├── docs/
│   ├── main.py
│   ├── ingest.py
│   ├── voice.py
│   ├── voice_agent.py
│   ├── live_config.py
│   ├── requirements.txt
│   └── .env
│
├── frontend/
│   ├── public/
│   ├── src/
│   ├── package.json
│   └── vite.config.js
│
├── crew/
│   ├── study_crew.py
│   └── study_plan.md
│
└── .gitignore
```

*Note: The structure above highlights the main project components. Additional files and folders may be present.*

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/kavya670/ask-my-notes.git
cd ask-my-notes
```

### 2. Backend Setup

Navigate to the backend directory:

```bash
cd backend
```

Create a Python virtual environment:

```bash
python -m venv venv
```

Activate the virtual environment on Windows PowerShell:

```powershell
.\venv\Scripts\Activate.ps1
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

### 3. Configure Environment Variables

Create a `.env` file inside the `backend` directory.

Add the required API credentials:

```env
GROQ_API_KEY=your_groq_api_key
GEMINI_API_KEY=your_gemini_api_key
```

Use only the API keys required by your configured application. Never upload your actual API keys to GitHub.

### 4. Run the Backend

From the backend directory, execute:

```bash
uvicorn main:app --reload
```

The backend will be available at:

`http://127.0.0.1:8000`

FastAPI documentation:

`http://127.0.0.1:8000/docs`

### 5. Frontend Setup

Open a new terminal and navigate to the frontend directory:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Open the local URL displayed in the terminal to access the application.

### 6. Run the CrewAI Study Assistant

Open another terminal and navigate to the CrewAI directory:

```bash
cd crew
```

Create and activate a virtual environment if one has not already been created:

```bash
python -m venv venv
```

```powershell
.\venv\Scripts\Activate.ps1
```

Install the required dependencies and run the study assistant:

```bash
pip install "crewai[litellm]" python-dotenv
python study_crew.py
```

The study assistant can generate a study plan and practice quiz for the selected topic.

## 🎯 Project Goal

The goal of Ask My Notes is to make learning smarter, more interactive, and more personalized.

By combining document retrieval, AI-powered question answering, autonomous agents, and voice interaction, the application aims to provide students with a convenient platform for understanding, revising, and organizing their study materials.

## 👩‍💻 Developer

**Kavya Suresh**

GitHub: [@kavya670](https://github.com/kavya670)

**Repository:** [Ask My Notes](https://github.com/kavya670/ask-my-notes)

---

*Ask My Notes – Making learning smarter, one question at a time!*

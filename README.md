# AI Task Manager 🤖📝

An intelligent, conversational **Todo Manager AI Assistant** built using **LangChain**, **LangGraph**, **Groq LLM**, **SQLAlchemy**, and **Streamlit**. This application allows users to manage their daily tasks seamlessly using natural language processing, backed by a robust SQLite database and clean web interface.

---

## 🌟 Features

- **Conversational Task Management:** Interact naturally with an AI assistant to create, view, update, and delete tasks.
- **Persistent Memory:** Utilizes LangGraph's checkpointer to maintain conversational context across sessions.
- **Structured Database Integration:** Powered by SQLAlchemy and SQLite for reliable and efficient local data storage.
- **Interactive Web UI:** Clean, responsive chat interface built with **Streamlit**.
- **Status & Priority Tracking:** Organize tasks using priority levels (`low`, `medium`, `high`) and statuses (`pending`, `in_progress`, `done`) with visual status indicators.

---

## 🏗️ Project Architecture & File Structure

```text
├── app.py           # Streamlit Web UI & Chat Interface
├── agent.py         # LangChain Agent, Groq LLM configuration & System Prompt
├── tools.py         # Custom LangChain Tools for Database CRUD Operations
├── database.py      # SQLAlchemy Models, Session Management & DB Initialization
├── requirements.txt # Project Dependencies
└── .env             # Environment Variables (Groq API Key)
```

---

## 🛠️ Tech Stack

- **Orchestration:** LangChain, LangGraph (`InMemorySaver`)
- **LLM Provider:** Groq (`openai/gpt-oss-20b`)
- **Frontend UI:** Streamlit
- **Database & ORM:** SQLite, SQLAlchemy
- **Environment Management:** python-dotenv

---

## 🚀 Getting Started

### Prerequisites

Make sure you have **Python 3.10+** installed on your system.

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/ai-task-manager.git
cd ai-task-manager
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Configure Environment Variables

Create a `.env` file in the root directory and add your Groq API key:

```env
GROQ_API_KEY="your_groq_api_key_here"
```

### 4. Run the Application

Launch the Streamlit app:

```bash
streamlit run app.py
```

---

## 💡 Usage Examples

Once the app is running in your browser, you can type natural language commands such as:
- *"Create a high priority task to finish the presentation by tomorrow."*
- *"Show all my pending tasks."*
- *"Mark task #1 as done."*
- *"Start working on the database migration task."*

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).

# AI-Powered-GitHub-Issue-Assistant
 📦 Download (Latest Release)
https://github.com/Rohitha-Chowdary/AI-Powered-GitHub-Issue-Assistant/releases/download/v1.0.0/ai-github-issue-assistant.zip

# 🧠 AI-Powered GitHub Issue Assistant

A lightweight, agentic AI web application that analyzes GitHub issues and generates a structured, actionable summary. This project demonstrates **"Agentic Thinking in a Box"** by integrating data fetching, reasoning (via a mocked LLM), and a clean UI to solve a real developer workflow problem.

---

## ✨ What This Project Does

Given:

* A **public GitHub repository URL**
* A **GitHub issue number**

The system:

1. Fetches the issue title, body, and comments from GitHub
2. Analyzes the issue using a **mocked AI reasoning engine**
3. Produces a **structured JSON analysis** including summary, type, priority, labels, and impact
4. Displays the result in a clean web UI

---

## 🧩 Architecture Overview

```
Streamlit UI
     ↓
FastAPI Backend
     ↓
GitHub REST API
     ↓
Mock LLM Analyzer (Heuristic-based)
     ↓
Structured JSON Output
```

This modular design mirrors real-world AI agents and allows easy replacement of the mock analyzer with a real LLM in the future.

---

## 🛠 Tech Stack

* **Backend**: FastAPI (Python)
* **Frontend**: Streamlit
* **AI Core**: Mock LLM (rule-based heuristic analyzer)
* **APIs**: GitHub REST API

---

## 🚀 Getting Started (Run in Under 5 Minutes)

### 1️⃣ Clone the Repository

```bash
git clone <your-github-repo-url>
cd ai-github-issue-assistant
```

### 2️⃣ Create & Activate Virtual Environment

```bash
python -m venv venv
```

**Windows**

```bash
venv\Scripts\activate
```

**Mac/Linux**

```bash
source venv/bin/activate
```

### 3️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

### 4️⃣ Run the Backend (FastAPI)

```bash
uvicorn backend.main:app --reload
```

Verify backend is running:

```
http://127.0.0.1:8000/docs
```

### 5️⃣ Run the Frontend (Streamlit)

Open a new terminal (keep backend running):

```bash
streamlit run frontend/app.py
```

The app will open at:

```
http://localhost:8501
```

---

## 📥 Example Input

* **Repository URL**: `https://github.com/facebook/react`
* **Issue Number**: `1`

## 📤 Example Output (JSON)

```json
{
  "summary": "Run each test in its own <iframe>",
  "type": "other",
  "priority_score": "2 - Heuristic-based analysis",
  "suggested_labels": ["triage", "other"],
  "potential_impact": "Minimal user impact."
}
```


## 📁 Project Structure

```
ai-github-issue-assistant/
│
├── backend/
│   ├── __init__.py
│   ├── main.py
│   ├── github_client.py
│   ├── mock_llm.py
│   └── schemas.py
│
├── frontend/
│   └── app.py
│
├── requirements.txt
└── README.md
```

---

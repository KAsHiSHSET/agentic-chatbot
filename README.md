# 🤖 Agentic AI Chatbot using LangGraph

An AI-powered chatbot built using **LangGraph**, **LangChain**, **Groq LLMs**, and **Streamlit**. The project demonstrates how graph-based workflows can be used to build stateful conversational AI applications with support for multiple large language models.

The chatbot provides an interactive interface where users can select different LLMs and interact with them through a LangGraph-powered execution pipeline.



Deployed link - [Click here](https://agentic-chatbot-kashish-project.streamlit.app/)
---

## 🚀 Features

- 🔗 Built using LangGraph for workflow orchestration
- 🤖 Supports multiple Groq-hosted LLMs
- 💬 Interactive chatbot interface using Streamlit
- ⚡ Fast inference with Groq APIs
- 🧠 Stateful conversational workflow
- 🔄 Dynamic model selection
- 📦 Modular and extensible architecture
- 🎯 Beginner-friendly implementation of Agentic AI concepts

---

## 🛠️ Tech Stack

### Frontend
- Streamlit

### AI Frameworks
- LangGraph
- LangChain

### LLM Provider
- Groq

### Programming Language
- Python

---
## Snapshots 
<img width="1919" height="808" alt="image" src="https://github.com/user-attachments/assets/d9ea5efe-07eb-44a5-979e-ec474d68aabb" />

<img width="522" height="721" alt="image" src="https://github.com/user-attachments/assets/291f5f42-4b65-497e-bf85-48d14cd93d11" />


## 📊 Supported Models

- Llama 3.1 8B Instant
- Llama 3.3 70B Versatile
- GPT OSS 20B
- Qwen 3 32B

---

## 🏗️ Architecture

```text
User Query
    │
    ▼
Streamlit Frontend
    │
    ▼
LangGraph Workflow
    │
    ▼
LLM Node (Groq)
    │
    ▼
Generated Response
```

LangGraph manages the execution flow between different nodes while maintaining application state throughout the conversation.

---

## 📂 Project Structure

```bash
agentic-chatbot/
│
├── src/
│   ├── graph_builder/
│   ├── nodes/
│   ├── llm/
│   ├── usecases/
│   └── utils/
│
├── app.py
├── requirements.txt
├── .env
└── README.md
```

---

## ⚙️ Installation

### Clone the Repository

```bash
git clone https://github.com/KAsHiSHSET/agentic-chatbot.git
cd agentic-chatbot
```

### Create Virtual Environment

```bash
python -m venv venv
```

### Activate Environment

Windows:

```bash
venv\Scripts\activate
```

Linux/Mac:

```bash
source venv/bin/activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Configure Environment Variables

Create a `.env` file and add:

```env
GROQ_API_KEY=your_api_key_here
```

### Run the Application

```bash
streamlit run app.py
```

---

## 🎯 What I Learned

- Building Agentic AI applications
- LangGraph workflow design
- Integrating Groq LLMs with LangChain
- State management in conversational AI
- Streamlit application development
- Modular AI system architecture

---

## 🔮 Future Enhancements

- Retrieval-Augmented Generation (RAG)
- PDF Question Answering
- Vector Database Integration (FAISS/ChromaDB)
- Memory-enabled Conversations
- Tool Calling Agents
- Multi-Agent Systems
- Web Search Integration

---

## 👨‍💻 Author

**Kashish Seth**

GitHub: https://github.com/KAsHiSHSET

---

## ⭐ Star the Repository

If you found this project useful, consider giving it a star ⭐ on GitHub.

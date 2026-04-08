# 🎓 EduMentor AI — Intelligent Tutoring Assistant (RAG + LLM)

EduMentor AI is a fully local AI-powered educational tutoring system built using Retrieval-Augmented Generation (RAG). It helps students learn concepts, understand topics step-by-step, and practice questions using their own study materials (PDFs or web content).

Instead of generic answers, the system retrieves relevant academic context and generates teacher-like explanations, making learning more interactive and personalized.

---

## 🧠 Tech Stack

- LangChain — RAG pipeline orchestration  
- FAISS — vector similarity search  
- Ollama — local LLM runtime (Mistral)  
- Streamlit — chat UI  
- HuggingFace — embeddings (MiniLM)  

---

## ✨ Features

- 📄 Upload academic PDFs or study materials  
- 🧠 Convert content into vector embeddings  
- 🔍 Semantic search for relevant concepts  
- 💬 Context-aware answers using LLM  
- 👨‍🏫 Step-by-step explanations like a tutor  
- 📝 Basic quiz/question generation  
- 💻 Runs 100% locally (no paid API required)  

---

## 🚀 Getting Started

### 1. Install Ollama & Run Model

```bash
curl -fsSL https://ollama.com/install.sh | sh
```

Download model:
```bash
ollama pull mistral
```

Run model:
```bash
ollama run mistral
```

---

### 2. Clone Repository

```bash
git clone https://github.com/yourname/edu-mentor-ai.git
cd edu-mentor-ai
```

---

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

---

### 4. Run Application

```bash
streamlit run app.py
```

---

## 📂 How It Works

```text
User uploads PDF / documents
        ↓
Text is split into smaller chunks
        ↓
Chunks converted into embeddings (HuggingFace)
        ↓
Stored in FAISS vector database
        ↓
User asks a question
        ↓
Relevant chunks retrieved (semantic search)
        ↓
Context + question sent to LLM (Mistral)
        ↓
LLM generates final answer
```

---

## ⚙️ Architecture

```text
          ┌──────────────────────┐
          │      User (UI)       │
          │    Streamlit Chat    │
          └─────────┬────────────┘
                    │
                    ▼
          ┌──────────────────────┐
          │   RAG Pipeline       │
          │  (LangChain Core)    │
          └─────────┬────────────┘
                    │
      ┌─────────────┴─────────────┐
      ▼                           ▼
┌───────────────┐        ┌────────────────┐
│ Vector Store  │        │      LLM       │
│   (FAISS)     │        │  (Mistral via  │
│               │        │    Ollama)     │
└───────────────┘        └────────────────┘
      ▲                           │
      └────────── Context ────────┘
                    │
                    ▼
          ┌──────────────────────┐
          │   Final Response     │
          └──────────────────────┘
```

---

## 🎯 Key Improvements

- Educational-focused chatbot  
- Teacher-style explanations  
- Quiz/question generation  
- Subject-specific knowledge retrieval  
- Improved prompt engineering  

---

## ⚠️ Limitations

- Large PDFs take time to process  
- Performance depends on local hardware  
- No evaluation metrics implemented  
- Limited reasoning vs large cloud models  

---

## 💡 Future Enhancements

- Multi-agent tutoring system  
- Progress tracking dashboard  
- Cloud deployment (AWS/GCP)  
- Integration with Google Drive / Notion  
- Voice-based tutoring assistant  

---

## 📄 License

MIT License

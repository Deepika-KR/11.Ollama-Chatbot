# 🤖 Ollama Chatbot: Local AI Chat with Llama 3.2

A simple AI chatbot that runs **100% on your own computer** using **[Ollama](https://ollama.com/)** and Meta's **Llama 3.2** model, with a clean **Streamlit** chat interface.

No API keys, no cloud, no usage costs. Your conversations never leave your machine. 🔒

---

## ✨ Features

- 🦙 **Runs locally**: powered by Llama 3.2 through Ollama
- 🔐 **Private**: nothing is sent to external servers
- 💸 **Free**: no API keys or paid subscriptions needed
- 💬 **Chat-style interface** using Streamlit's `st.chat_message` and `st.chat_input`
- ⏳ **Loading spinner** while the model is thinking
- 🔄 **Easy to switch models**: change one line to use any Ollama model

---

## 🏗️ How It Works

```
┌──────────────┐      ┌──────────────────┐      ┌──────────────────┐      ┌──────────────┐
│     User     │ ───► │  Streamlit UI    │ ───► │  ask_ollama()    │ ───► │   Ollama     │
│  (question)  │      │  (app.py)        │      │  (main.py)       │      │  Llama 3.2   │
│              │ ◄─── │                  │ ◄─── │                  │ ◄─── │  (local)     │
└──────────────┘      └──────────────────┘      └──────────────────┘      └──────────────┘
```

1. The user types a question in the chat box.
2. `app.py` passes it to `ask_ollama()` in `main.py`.
3. `ask_ollama()` sends it to the local Ollama server using the `ollama` Python library.
4. Llama 3.2 writes a response, which is shown in the chat.

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| [Python](https://www.python.org/) | Programming language |
| [Ollama](https://ollama.com/) | Runs large language models locally |
| [Llama 3.2](https://ollama.com/library/llama3.2) | The AI model |
| [ollama-python](https://pypi.org/project/ollama/) | Python client for Ollama |
| [Streamlit](https://streamlit.io/) | Web interface |

---

## 📁 Project Structure

```
Ollama-Chatbot/
├── app.py              # Streamlit chat interface
├── main.py             # ask_ollama() function that talks to the model
└── requirements.txt    # Python dependencies
```

---

## 🚀 Getting Started

### Prerequisites

- Python 3.9+
- [Ollama](https://ollama.com/download) installed (Windows, macOS, or Linux)
- About **2 GB** of free disk space for the Llama 3.2 model

### 1. Install Ollama and download the model

Download Ollama from [ollama.com/download](https://ollama.com/download), then pull Llama 3.2:

```bash
ollama pull llama3.2
```

Check that it works:

```bash
ollama run llama3.2 "Hello!"
```

> Ollama runs in the background after installation. If it isn't running, start it with `ollama serve`.

### 2. Clone the repository

```bash
git clone https://github.com/<your-username>/Ollama-Chatbot.git
cd Ollama-Chatbot
```

### 3. Create and activate a virtual environment

```bash
python -m venv venv

# Windows
venv\Scripts\activate

# macOS / Linux
source venv/bin/activate
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

### 5. Run the app

```bash
streamlit run app.py
```

The chatbot opens at **http://localhost:8501**. 🎉

---

## 💡 Example Questions

```
Explain machine learning in simple terms.
Write a Python function to reverse a string.
Give me 5 tips for a job interview.
What is the difference between a list and a tuple in Python?
```

---

## ⚙️ Using a Different Model

You can use any model from the [Ollama library](https://ollama.com/library). Pull it first:

```bash
ollama pull mistral
```

Then change `MODEL_NAME` in `main.py`:

```python
MODEL_NAME = "mistral:latest"
```

| Model | Size | Good for |
|-------|------|----------|
| `llama3.2` | ~2 GB | Fast, general chat (default) |
| `llama3.2:1b` | ~1.3 GB | Very fast, lower-end machines |
| `mistral` | ~4 GB | Strong general-purpose model |
| `qwen2.5-coder` | ~4.7 GB | Coding help |

> 💡 Remember to update the caption in `app.py` (`"Powered by Llama 3.2"`) if you change the model.

---

## 🛠️ Troubleshooting

| Problem | Solution |
|---------|----------|
| `ConnectionError` / connection refused | Ollama isn't running. Start it with `ollama serve` |
| `model "llama3.2:latest" not found` | Run `ollama pull llama3.2` |
| Responses are slow | Try a smaller model such as `llama3.2:1b`, or close other heavy apps |

---

## 🔮 Ideas for Improvement

- Keep **chat history** so the bot remembers earlier messages (using `st.session_state`)
- **Stream** responses word by word with `ollama.chat(..., stream=True)`
- Add a **model picker** in the sidebar
- Add a **system prompt** to give the bot a personality or role
- Add a **"Clear chat"** button

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to fork the repo and open a pull request.

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

⭐ If you found this project helpful, give it a star!

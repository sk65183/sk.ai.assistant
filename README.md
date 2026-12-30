# Sameer AI Assistant 🤖

An AI chatbot that answers questions from a PDF manual, and general questions too.

**Live app: https://sameeraiassistant.streamlit.app/**

## Features

- Finds the relevant parts of the PDF manual and uses them to answer
- Answers general questions when the manual has nothing relevant
- Remembers recent messages in the conversation
- Clear Chat button to start again

## How it works

1. `pdfplumber` extracts the text of the manual, which is split into small chunks.
2. The chunks sharing the most words with your question are selected.
3. Those chunks and your question go to the `openai/gpt-oss-20b` model through the Groq API, which writes the answer.

The interface is built with Streamlit.

## Run it locally

You need Python 3.11 and a [Groq API key](https://console.groq.com/keys).

```
git clone https://github.com/sk65183/sk.ai.assistant.git
cd sk.ai.assistant
pip install -r requirements.txt
```

Create the file `.streamlit/secrets.toml` with your key:

```toml
GROQ_API_KEY = "your_key_here"
```

Then start the app:

```
streamlit run app.py
```

It opens at http://localhost:8501. Never commit `secrets.toml`; it is already in `.gitignore`.

# 📝 Text Summarizer App

A fast, interactive web application for automatic text and dialogue summarization powered by **FastAPI** and a fine-tuned **T5 Transformer** model.

---

## 🚀 Features

* **AI-Powered Summarization:** Uses Hugging Face's T5 architecture (`T5ForConditionalGeneration`) to generate concise text summaries.
* **Fast API Backend:** Built with FastAPI for high-performance async processing and clear API endpoints.
* **Interactive Web UI:** Simple, responsive interface built with HTML/CSS and Jinja2 templates.
* **Hardware Acceleration Support:** Automatically detects and utilizes Apple Silicon GPU (`mps`), NVIDIA GPU (`cuda`), or fallback CPU.

---

## 🛠️ Project Structure

```text
TEXTSUMMARIZERAPP/
├── saved_summary_model/      # Fine-tuned T5 model weights and tokenizer
│   ├── config.json
│   ├── generation_config.json
│   ├── model.safetensors
│   ├── tokenizer_config.json
│   └── tokenizer.json
├── app.py                     # Main FastAPI application backend
├── index.html                 # Frontend user interface template
├── README.md                  # Project documentation
└── .gitignore                 # Files excluded from git

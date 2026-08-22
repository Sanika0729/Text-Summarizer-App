<<<<<<< HEAD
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
=======
⚙️ Prerequisites & Installation
Clone the Repository

Bash
git clone [https://github.com/Sanika0729/Text-Summarizer-App.git](https://github.com/Sanika0729/Text-Summarizer-App.git)
cd Text-Summarizer-App
Install Required Packages

Bash
pip install fastapi uvicorn torch transformers jinja2 sentencepiece pydantic
💻 Running the App
Start the development server using Uvicorn:

Bash
uvicorn app:app --reload
Once running, open your browser and navigate to:

Web Interface: http://127.0.0.1:8000

Swagger API Docs: http://127.0.0.1:8000/docs

📌 Usage
Open the web interface in your browser.

Enter or paste your text/dialogue into the input text area.

Click Summarize to view the generated summary in real time.


---
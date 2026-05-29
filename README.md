# ⚡ Groq AI Studio

A modern, premium AI assistant interface powered by **Groq Cloud LLMs** and **Gradio**. This application provides a high-performance chat experience with ultra-fast inference speeds and a sleek, glassmorphic UI.

## 🔗 Live Demo
You can try the live app here: [https://hassan121ahmad-ai-chatbot.hf.space](https://hassan121ahmad-ai-chatbot.hf.space)

## ✨ Features
- **Multiple Model Support**: Toggle between `Llama-3.1-8b` for speed and `Llama-3.3-70b` for complex reasoning.
- **Premium UI/UX**: Custom CSS with glassmorphism, radial gradients, and a professional dark theme.
- **Dynamic Parameters**: Real-time control over model temperature for creative vs. precise outputs.
- **Optimized History**: Efficient handling of conversation context for seamless interactions.

## 🛠️ Tech Stack
- **Frontend**: [Gradio](https://gradio.app/) (Python-based web UI framework)
- **LLM API**: [Groq Cloud SDK](https://console.groq.com/) (LPU™ Inference Engine)
- **Backend**: Python
- **Environment**: Google Colab / Local Python

## 🚀 Getting Started

### Prerequisites
- A Groq API Key (Get it from [Groq Console](https://console.groq.com/keys))
- Python 3.8+

### Installation
1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/groq-ai-studio.git
   cd groq-ai-studio
   ```
2. Install dependencies:
   ```bash
   pip install groq gradio
   ```
3. Set up your API key:
   - On Colab: Add `GROQ_API_KEY` to the Secrets tab (🔑).
   - Locally: Set an environment variable or edit the script directly.

### Running the App
```python
python app.py
```

## 🎨 UI Customization
The application uses a custom CSS injection to achieve its premium look, including:
- **Backdrop Filters**: For the frosted glass effect.
- **Inter Font**: For a clean, modern typography.
- **Responsive Design**: Optimized for different screen sizes.

---
Created with ❤️ using Groq and Gradio.
```

# Prompt Engineering with Local LLM (Streaming)

This project demonstrates **20 Prompt Engineering techniques** implemented using a **local Large Language Model (LLM)** instead of cloud APIs.

Instead of relying on services like Gemini or OpenAI, this project uses **Ollama + Granite 3.2 (8B)** to run everything locally with **real-time streaming output**.

---

## Features

- 20 Prompt Engineering Techniques implemented
- Real-time **streaming responses**
- No API key required
- Fully offline execution
- Modular Jupyter Notebook structure

---

## Techniques Implemented

### Basic Prompting (8)
- Zero-shot
- One-shot
- Few-shot
- Chain-of-Thought (CoT)
- Tree-of-Thought (ToT)
- Self-Consistency
- ReAct (Reason + Act)
- Role-based Prompting

---

### Advanced Prompting (12)
- Generated Knowledge Prompting
- Meta Prompting
- Prompt Chaining
- Decomposition Prompting
- Chain of Dictionary Prompting
- Graph Prompting
- Multimodal CoT Prompting
- Reflexion
- PAL (Program-Aided Language Models)
- Directional Stimulus Prompting
- Active Prompting
- Self-Criticism Prompting

---

## How It Works

The system uses **Ollama’s local inference API**:
[http://localhost:11434/api/generate](http://localhost:11434/api/generate)


Instead of waiting for the full response, the model streams output token-by-token using:

```python
stream=True
```
This creates a live typing effect, similar to ChatGPT.

---

## Installation and Setup

-  **Install Ollama**
  
   Download from: [Ollama](https://ollama.com)

- **Start Ollama Server**
  
  ```bash
  ollama serve
  ```

- **Pull the Model**

  ```bash
  ollama run granite3.2:8b
  ```

- **Create and Activate Virtual Environment**

   - **Create virtual environment:**
  
     ```bash
     python -m venv venv
     ```

     - Activate on Windows
       ```bash
       venv\Scripts\activate
       ```
       
     - Activate on macOS/Linux
       ```bash
       source venv/bin/activate
       ```
       
- **Install Python Dependencies**

  ```bash
  pip install requests
  ```

  
- **Running the Project**
  - Open the ```.ipynb``` file
  - Run cells sequentially
  - Each cell demonstrates a prompting technique

---

## Why Local LLM?

| Feature           | Local LLM    | API-based           |
|------------------|-------------|---------------------|
| Internet Required | ❌          | ✅                  |
| API Key Needed    | ❌          | ✅                  |
| Cost              | Free        | Paid               |
| Latency           | Low (local) | Depends on network |
| Control           | Full        | Limited            |

---

## Notes
- Ensure ollama serve is running before executing code
- First run may be slower due to model loading
- Streaming output is printed live in the terminal/notebook

---

## Limitations

One important limitation to note is that the model may produce incorrect or inconsistent answers for certain types of questions, particularly in domains like mathematics or precise logical reasoning. This is expected, as the model used (**Granite 3.2 – 8B parameters**) is relatively small compared to larger state-of-the-art models.

Inference speed (how quickly the model starts generating a response) depends on the local system's hardware, including CPU, GPU, RAM, and overall system performance. Systems with dedicated GPUs and higher memory typically produce faster responses, and using a GPU is recommended for optimal performance.

This project is not focused on achieving perfect accuracy. Instead, its primary objective is to demonstrate:

- How different **prompt engineering techniques** work in practice  
- How a **local LLM setup** can be used effectively  
- How streaming and structured prompting improve interaction  

The emphasis is on understanding **prompting strategies and system design**, rather than model performance.

# AI Document Generator

An AI-powered application that automatically generates professional project documents such as **BRDs**, **SRS**, **FRDs**, and **API Documentation** using **Hugging Face Transformers**, **LangChain**, and **Gradio**.

## Features

- Uses **Zephyr-7B-β** (a state-of-the-art large language model)
- Built with **LangChain** for structured prompt chaining
- Generates multiple document types:
- Business Requirements Document (BRD)
- Software Requirements Specification (SRS)
- Functional Requirements Document (FRD)
- API Documentation
- Exports results as a **.docx file**
- Simple and clean **Gradio web interface**

## Tech Stack

| Component | Description |
|------------|-------------|
| **Python** | Core programming language |
| **Transformers (Hugging Face)** | For LLM text generation |
| **LangChain** | For prompt management and chaining |
| **Gradio** | For creating the interactive UI |
| **python-docx** | For generating and saving Word documents |

## Installation

1. **Clone this repository**
   ```bash
   git clone https://github.com/Fatimshaikh/Saas-based-AI-Doc-Generator-Langchain.git
   cd ai-document-generator

## Install dependencies

pip install torch transformers langchain gradio python-docx
(If using a GPU, make sure your PyTorch installation supports CUDA.)

## Run the app

python app.py
(Replace app.py with your actual script filename if different.)

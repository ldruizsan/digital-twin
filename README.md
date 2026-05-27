# Digital Twin: AI Persona Chatbot

This project aims to develop a "Digital Twin"—a conversational AI that emulates my personal tone, communication style, and life experiences. It serves as an interactive proxy that can engage with users as if they were speaking directly to me.

## Features & Progress

### 1. Secure Infrastructure

- **API Management**: Integrated environment variable handling to ensure sensitive LLM API keys are managed securely and never hard-coded.
- **Environment Configuration**: Set up a robust local environment for seamless development and testing.
- **Rate limiting**: Implemented rate limiting to prevent infinite loops.
- **Request gap**: Added request gap protection to prevent repeated tool calls in rapid succession.

### 2. Model Evaluation & Testing

- **Comparative Analysis**: Tested and compared multiple Large Language Models (LLMs) to identify which architecture best captures nuance and tone.
- **Prompt Benchmarking**: Evaluated response quality across different models to ensure consistency in the "Me" persona.

### 3. Interactive Interface

- **Gradio Integration**: Implemented a web-based chat interface using Gradio for rapid prototyping and user interaction.
- **Real-time Feedback**: Used the interface to iterate on response latency and conversational flow.

### 4. Persona Engineering

- **Manual Context Injection**: Created a specialized system prompt and manual context window containing biographical data and linguistic traits.
- **Concept Validation**: Successfully tested the "Me" persona to ensure the AI responds accurately to personal history queries while maintaining my specific voice.

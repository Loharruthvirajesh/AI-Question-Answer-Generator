# AI Question Answer Generator

## 📌 Project Overview

AI Question Answer Generator is a lightweight Generative AI project that accepts a question from the user and generates a concise natural-language answer using a pre-trained sequence-to-sequence language model.

The project was built to understand the basic workflow of a Generative AI application without using a paid API or external commercial LLM API.

The application uses **Google FLAN-T5 Small** through the Hugging Face Transformers library and runs locally using PyTorch.

---

## 🎯 Problem Statement

Finding or generating simple answers to questions manually can be time-consuming, especially when users need quick responses to general questions.

The objective of this project was to build a simple AI-based question-answering system where:

- The user provides a question.
- The system converts the question into an instruction-based prompt.
- A pre-trained language model processes the prompt.
- The model generates a natural-language answer.
- The answer is displayed directly to the user.

---

## 💡 Solution

The project implements a simple Generative AI pipeline:

```text
User Question
      ↓
Input Validation
      ↓
Instruction-based Prompt
      ↓
Tokenization
      ↓
FLAN-T5 Small
      ↓
Text Generation
      ↓
Decoding
      ↓
AI Generated Answer



---
👩‍💻 Author

Ruthvi Lohar

Data Analytics | Machine Learning | NLP | AI

This project was developed as a hands-on machine learning project to demonstrate an end-to-end approach to solving a real-world recruitment and resume-screening problem.

# Evolution of Language Models (LM to LLM)

## 1. Language Model (LM)

A Language Model is an AI model that learns patterns in human language and predicts the probability of the next word/token.

Example:

Input:
"The capital of India is"

Output:
"New Delhi"

Uses:
- Text prediction
- Autocomplete
- Basic language understanding

---

# 2. Large Language Model (LLM)

A Large Language Model is an advanced language model trained on huge datasets with billions of parameters.

"Large" refers to:
- Large number of parameters
- Large training dataset

LLMs can perform:
- Text generation
- Translation
- Summarization
- Question answering
- Code generation

Examples:
- GPT
- BERT
- LLaMA
- Gemini

Example:

Input:
"Explain Artificial Intelligence"

Output:
"Artificial Intelligence is a field of computer science that enables machines to learn and perform tasks like humans."

---

# Evolution of LLMs

## 1. Transformer (2017)

Introduced in the paper "Attention Is All You Need".

Key idea:
- Uses self-attention to understand relationships between words.
- Processes text efficiently using parallel computation.

Architecture:
- Encoder → Understands input
- Decoder → Generates output

Example:

Input:
"The animal didn't cross the road because it was tired."

Transformer understands:
"it" refers to "animal".

---

## 2. BERT (2018)

BERT (Bidirectional Encoder Representations from Transformers) was developed by Google.

Architecture:
- Encoder-only Transformer

Purpose:
- Understand language meaning.

Features:
- Reads words from both left and right context.

Example:

Input:
"I deposited money in the bank."

Output:
"bank = financial institution"

Uses:
- Sentiment analysis
- Question answering
- Text classification

---

## 3. GPT (2018)

GPT (Generative Pre-trained Transformer) was developed by OpenAI.

Architecture:
- Decoder-only Transformer

Purpose:
- Generate text by predicting the next token.

Example:

Input:
"The capital of France is"

Output:
"Paris"

---

## 4. GPT-2 (2019)

GPT-2 is an improved version of GPT-1.

Features:
- 1.5 billion parameters.
- Better text generation.

Example:

Input:
"Write a story about a robot."

Output:
"A robot named Alex lived in a futuristic city..."

---

## 5. T5 (2019)

T5 (Text-To-Text Transfer Transformer) was developed by Google.

Architecture:
- Encoder + Decoder Transformer

Key idea:
- Converts every NLP task into text-to-text format.

Examples:

Translation:

Input:
"translate English to French: Hello"

Output:
"Bonjour"


Summarization:

Input:
"Summarize: AI is changing technology."

Output:
"AI is transforming technology."

---

## 6. GPT-3 (2020)

GPT-3 was developed by OpenAI.

Features:
- 175 billion parameters.
- Decoder-only Transformer.
- Introduced few-shot learning.

Examples:

Question Answering:

Input:
"What is photosynthesis?"

Output:
"Photosynthesis is the process by which plants convert sunlight into energy."


Code Generation:

Input:
"Write Python code to add two numbers."

Output:
```python
def add(a,b):
    return a+b

# Chapter 8: Complete Comparisons of Language Models

## Table of Contents

1. LM vs LLM
2. Encoder vs Decoder
3. BERT vs GPT
4. GPT Family Comparison
5. GPT-2 vs T5
6. GPT-3 vs PaLM vs OPT
7. ChatGPT vs Bard
8. Open Model vs Closed Model
9. Complete LLM Timeline
10. Summary

---

# 1. LM vs LLM

| Feature | Language Model (LM) | Large Language Model (LLM) |
|---------|----------------------|----------------------------|
| Meaning | Model that predicts words | Large-scale language model |
| Size | Small | Very large |
| Parameters | Millions | Billions |
| Training Data | Limited | Massive datasets |
| Ability | Basic prediction | Understanding, generation, reasoning |
| Tasks | Next word prediction | Chat, coding, translation, summarization |
| Example | Traditional NLP models | GPT, BERT, Gemini |

### Example

LM:

Input:
```
The sun rises in the
```

Output:
```
east
```

LLM:

Input:
```
Explain why the sun rises in the east.
```

Output:
```
The sun appears to rise in the east because Earth rotates from west to east.
```

---

# 2. Encoder vs Decoder

Transformers have three major architectures:

## Encoder

Purpose:

```
Understanding text
```

Example:

```
BERT
```

Working:

```
Input Text
     ↓
Encoder
     ↓
Meaning Representation
```

Applications:

- Classification
- Search
- Question answering

---

## Decoder

Purpose:

```
Generating text
```

Examples:

```
GPT
GPT-2
GPT-3
PaLM
OPT
```

Working:

```
Input Text
     ↓
Decoder
     ↓
New Text Generation
```

Applications:

- Chatbots
- Writing
- Code generation

---

## Encoder + Decoder

Purpose:

```
Understanding + Generation
```

Example:

```
T5
```

Working:

```
Input
 ↓
Encoder
 ↓
Decoder
 ↓
Output
```

Applications:

- Translation
- Summarization

---

# 3. BERT vs GPT

| Feature | BERT | GPT |
|---------|------|-----|
| Year | 2018 | 2018 |
| Developer | Google | OpenAI |
| Architecture | Encoder Only | Decoder Only |
| Main Purpose | Understanding | Generation |
| Reading Direction | Bidirectional | Left-to-right |
| Training Method | Masked Language Model | Next Token Prediction |
| Output | Text representation | New text |
| Example | Question answering | Writing stories |

---

## Example

### BERT

Input:

```
I deposited money in the bank.
```

Understands:

```
bank = financial institution
```

---

### GPT

Input:

```
The capital of France is
```

Generates:

```
Paris
```

---

# 4. GPT Family Comparison

| Model | Year | Parameters | Improvement |
|-------|------|------------|-------------|
| GPT | 2018 | 117M | First GPT model |
| GPT-2 | 2019 | 1.5B | Better text generation |
| GPT-3 | 2020 | 175B | Few-shot learning |

---

# GPT vs GPT-2 vs GPT-3

## GPT

Features:

- First GPT model
- Decoder-only Transformer
- Basic text generation

Example:

```
Complete a sentence.
```

---

## GPT-2

Improvements:

- Larger model
- Better writing ability
- More realistic text

Example:

```
Write a short story.
```

---

## GPT-3

Improvements:

- 175 billion parameters
- Zero-shot learning
- Few-shot learning
- Better reasoning

Example:

```
Write Python code for a calculator.
```

---

# 5. GPT-2 vs T5

| Feature | GPT-2 | T5 |
|---------|-------|----|
| Developer | OpenAI | Google |
| Architecture | Decoder Only | Encoder + Decoder |
| Purpose | Text generation | Text transformation |
| Training | Next token prediction | Text-to-text learning |
| Example | Story writing | Translation |

---

## Example

GPT-2:

Input:

```
Write a story about AI.
```

Output:

```
AI was created to help humans...
```

---

T5:

Input:

```
Translate English to French: Hello
```

Output:

```
Bonjour
```

---

# 6. GPT-3 vs PaLM vs OPT

| Feature | GPT-3 | PaLM | OPT |
|---------|-------|------|-----|
| Developer | OpenAI | Google | Meta |
| Year | 2020 | 2022 | 2022 |
| Architecture | Decoder | Decoder | Decoder |
| Parameters | 175B | 540B | 175B |
| Main Focus | General AI | Reasoning | Research |
| Open Model | No | No | Yes |

---

# 7. ChatGPT vs Bard

| Feature | ChatGPT | Bard |
|---------|---------|------|
| Developer | OpenAI | Google |
| Released | 2022 | 2023 |
| Base Model | GPT-3.5/GPT-4 | LaMDA/PaLM 2 |
| Type | AI chatbot | AI chatbot |
| Purpose | Conversation | Conversation + information |
| Training | Fine-tuning + RLHF | Human feedback training |
| Coding | Strong | Strong |
| Usage | Writing, coding, learning | Search, learning, coding |

---

# 8. Open Model vs Closed Model

## Open Model

Meaning:

Model weights and information are available publicly.

Examples:

```
OPT
LLaMA
```

Advantages:

- Research friendly
- Can modify models
- More transparency

Disadvantages:

- Requires technical knowledge
- May require powerful hardware

---

## Closed Model

Meaning:

Model is controlled by the company.

Examples:

```
GPT-3
GPT-4
PaLM
```

Advantages:

- Easy access
- Better support
- Managed infrastructure

Disadvantages:

- Limited customization
- Less transparency

---

# 9. Complete LLM Timeline

```
2017
│
└── Transformer
       │
2018
│
├── BERT (Google)
└── GPT (OpenAI)
       │
2019
│
├── GPT-2 (OpenAI)
└── T5 (Google)
       │
2020
│
└── GPT-3 (OpenAI)
       │
2022
│
├── PaLM (Google)
├── OPT (Meta)
└── ChatGPT (OpenAI)
       │
2023
│
└── Bard (Google)
```

---

# 10. Quick Revision Table

| Model | Year | Architecture | Main Ability |
|-------|------|--------------|--------------|
| Transformer | 2017 | Encoder + Decoder | Foundation |
| BERT | 2018 | Encoder | Understanding |
| GPT | 2018 | Decoder | Generation |
| GPT-2 | 2019 | Decoder | Better Generation |
| T5 | 2019 | Encoder + Decoder | Text-to-text |
| GPT-3 | 2020 | Decoder | Large-scale Generation |
| PaLM | 2022 | Decoder | Reasoning |
| OPT | 2022 | Decoder | Open Research |
| ChatGPT | 2022 | Decoder | Conversation |
| Bard | 2023 | Decoder | Conversation |

---

# Key Takeaways

- Encoder models understand text.
- Decoder models generate text.
- Encoder-decoder models perform transformation tasks.
- BERT is best for understanding.
- GPT models are best for generation.
- GPT-3 introduced powerful few-shot learning.
- ChatGPT made LLMs popular.
- Bard was Google's conversational AI.

---

# Summary

From Transformer in 2017 to Bard in 2023, language models evolved from simple text prediction systems into powerful AI assistants. Transformer architecture became the foundation of modern LLMs, while models like BERT, GPT, T5, GPT-3, ChatGPT, and Bard showed different capabilities in understanding and generating human language.

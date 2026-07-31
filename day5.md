# Chapter 5: GPT-3 (2020)

## Table of Contents

1. Introduction
2. What is GPT-3?
3. Developer
4. GPT-3 Architecture
5. How GPT-3 Works
6. Parameters and Scale
7. Learning Methods
8. Examples
9. Applications
10. Advantages
11. Limitations
12. GPT-2 vs GPT-3
13. Summary

---

# 1. Introduction

After GPT and GPT-2, OpenAI introduced **GPT-3 in 2020**.

GPT-3 was a major breakthrough because it showed that increasing the size of a language model greatly improves its ability to understand and generate human-like text.

It became one of the most powerful language models before ChatGPT.

---

# 2. What is GPT-3?

## Full Form

**GPT-3 = Generative Pre-trained Transformer 3**

GPT-3 is a Large Language Model developed by OpenAI that can generate human-like text, answer questions, write code, and perform many language tasks.

---

# 3. Developer

Developed by:

```
OpenAI
```

Released:

```
2020
```

---

# 4. GPT-3 Architecture

GPT-3 uses:

```
Decoder-only Transformer
```

Architecture:

```
Input Text
     ↓
Tokenization
     ↓
Transformer Decoder Layers
     ↓
Next Token Prediction
     ↓
Generated Output
```

GPT-3 does not use an encoder.

It only predicts the next token based on previous tokens.

---

# 5. How GPT-3 Works

GPT-3 follows:

```
Autoregressive Language Modeling
```

Meaning:

The model generates text one token at a time.

Example:

Input:

```
The capital of India is
```

Step 1:

Prediction:

```
New
```

Step 2:

Prediction:

```
Delhi
```

Final output:

```
The capital of India is New Delhi.
```

---

# 6. Parameters and Scale

GPT-3 contains:

```
175 Billion Parameters
```

Comparison:

| Model | Parameters |
|------|------------|
| GPT | 117 Million |
| GPT-2 | 1.5 Billion |
| GPT-3 | 175 Billion |

More parameters allow the model to learn:

- Complex language patterns
- Better reasoning
- More accurate text generation

---

# 7. Learning Methods in GPT-3

GPT-3 introduced powerful learning abilities:

---

## 1. Zero-Shot Learning

The model performs a task without seeing examples.

Example:

Prompt:

```
Translate English to French:

Hello
```

Output:

```
Bonjour
```

No example was provided.

---

## 2. One-Shot Learning

The model learns from one example.

Example:

Prompt:

```
English: Hello
French: Bonjour

English: Thank you
French:
```

Output:

```
Merci
```

---

## 3. Few-Shot Learning

The model learns from a few examples.

Example:

```
Input: 2 + 2
Output: 4

Input: 5 + 5
Output:
```

GPT-3 predicts:

```
10
```

---

# 8. GPT-3 Examples

## Example 1: Text Generation

Input:

```
Write a paragraph about Artificial Intelligence.
```

Output:

```
Artificial Intelligence is a field of computer science that enables machines to perform tasks that normally require human intelligence.
```

---

## Example 2: Coding

Input:

```
Write Python code to reverse a string.
```

Output:

```python
text = "hello"
print(text[::-1])
```

---

## Example 3: Question Answering

Input:

```
What is photosynthesis?
```

Output:

```
Photosynthesis is the process by which plants convert sunlight into energy.
```

---

## Example 4: Summarization

Input:

```
Summarize this article.
```

Output:

```
A short explanation of the main points.
```

---

# 9. Applications of GPT-3

## Content Creation

- Articles
- Blogs
- Stories
- Emails

## Programming

- Code generation
- Debugging
- Explanation of code

## Education

- Answering questions
- Creating notes
- Explaining concepts

## Business

- Customer support
- Report generation
- Data analysis

---

# 10. Advantages of GPT-3

- Very large-scale model
- Generates human-like text
- Performs many tasks without specific training
- Strong few-shot learning ability
- Good coding capability
- Better language understanding

---

# 11. Limitations of GPT-3

## 1. Can Generate Incorrect Information

GPT-3 may produce false but believable answers.

Example:

Creating a fake fact or reference.

---

## 2. Expensive

Training and running GPT-3 requires:

- Powerful GPUs
- Large memory
- High computing cost

---

## 3. No True Understanding

GPT-3 learns patterns from data but does not think like humans.

---

## 4. Limited Context

It cannot remember information outside its context window.

---

# 12. GPT-2 vs GPT-3

| Feature | GPT-2 | GPT-3 |
|---------|-------|-------|
| Year | 2019 | 2020 |
| Developer | OpenAI | OpenAI |
| Architecture | Decoder Only | Decoder Only |
| Parameters | 1.5 Billion | 175 Billion |
| Training Data | WebText | Larger internet dataset |
| Learning | Basic | Zero-shot, One-shot, Few-shot |
| Text Quality | Good | Much better |
| Reasoning | Limited | Improved |

---

# 13. GPT-3 vs Earlier Models

| Model | Main Ability |
|------|--------------|
| BERT | Understand text |
| GPT | Generate text |
| GPT-2 | Better generation |
| GPT-3 | Generate + perform many tasks with few examples |

---

# Key Takeaways

- GPT-3 was released in 2020 by OpenAI.
- It contains 175 billion parameters.
- It uses a decoder-only Transformer.
- It introduced powerful few-shot learning.
- It can generate text, answer questions, and write code.
- GPT-3 became the foundation for ChatGPT.

---

# Summary

GPT-3 was a major milestone in Large Language Models. With 175 billion parameters, it demonstrated that very large Transformer models can perform many tasks without task-specific training. Its ability for zero-shot, one-shot, and few-shot learning made it one of the most important steps toward modern AI assistants like ChatGPT.

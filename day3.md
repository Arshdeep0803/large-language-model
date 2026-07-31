# Chapter 3: BERT and GPT (2018)

## Table of Contents

1. Introduction
2. BERT (2018)
3. BERT Architecture
4. How BERT Works
5. BERT Training Methods
6. BERT Examples
7. Applications of BERT
8. Limitations of BERT
9. GPT (2018)
10. GPT Architecture
11. How GPT Works
12. GPT Training
13. GPT Examples
14. Applications of GPT
15. BERT vs GPT
16. Summary

---

# 1. Introduction

After the Transformer was introduced in 2017, researchers developed new models based on Transformer architecture.

Two important models released in 2018 were:

1. **BERT** by Google
2. **GPT** by OpenAI

Both use Transformers but have different goals:

- **BERT → Understand language**
- **GPT → Generate language**

---

# 2. BERT (2018)

## Full Form

**BERT = Bidirectional Encoder Representations from Transformers**

## Developed By

Google AI

## Architecture

BERT uses:

```
Encoder-only Transformer
```

It removes the decoder part of the original Transformer.

Architecture:

```
Input Text
    ↓
Tokenizer
    ↓
Transformer Encoder
    ↓
Understanding of Text
    ↓
Output
```

---

# 3. Purpose of BERT

BERT was designed to improve **language understanding**.

It helps machines understand:

- Meaning of words
- Context of sentences
- Relationships between words

Example:

Sentence:

```
I went to the bank to deposit money.
```

BERT understands:

```
bank = financial institution
```

Another sentence:

```
I sat near the river bank.
```

BERT understands:

```
bank = side of a river
```

The meaning changes based on context.

---

# 4. How BERT Works

## Bidirectional Learning

BERT reads a sentence in both directions:

```
Left → Right
Right → Left
```

Example:

```
The animal crossed the road because it was tired.
```

BERT looks at:

Before "it":

```
animal crossed the road because
```

After "it":

```
was tired
```

It understands:

```
it = animal
```

---

# 5. BERT Training Methods

## 1. Masked Language Model (MLM)

BERT randomly hides some words and predicts them.

Example:

Input:

```
The capital of France is [MASK].
```

BERT predicts:

```
Paris
```

---

## 2. Next Sentence Prediction (NSP)

BERT learns whether one sentence follows another.

Example:

Sentence A:

```
I went to the market.
```

Sentence B:

```
I bought vegetables.
```

Output:

```
True (related)
```

---

# 6. BERT Example

## Question Answering

Context:

```
Python was created by Guido van Rossum.
```

Question:

```
Who created Python?
```

BERT Output:

```
Guido van Rossum
```

---

## Sentiment Analysis

Input:

```
This movie was excellent.
```

Output:

```
Positive
```

---

# 7. Applications of BERT

- Search engines
- Sentiment analysis
- Question answering
- Text classification
- Named entity recognition

Example:

Google Search uses BERT-like models to understand search queries better.

---

# 8. Limitations of BERT

- Cannot generate long text
- Expensive to train
- Requires large computational resources
- Not suitable for open-ended conversation

---

# 9. GPT (2018)

## Full Form

**GPT = Generative Pre-trained Transformer**

## Developed By

OpenAI

## Architecture

GPT uses:

```
Decoder-only Transformer
```

Architecture:

```
Input Text
     ↓
Tokenizer
     ↓
Transformer Decoder
     ↓
Next Token Prediction
     ↓
Generated Text
```

---

# 10. Purpose of GPT

GPT was designed for:

- Text generation
- Language completion
- Creative writing
- Conversation

It predicts the next word based on previous words.

---

# 11. How GPT Works

GPT follows:

```
Left-to-right prediction
```

Example:

Input:

```
The capital of India is
```

GPT predicts:

```
New
```

Then:

```
New Delhi
```

It generates one token at a time.

---

# 12. GPT Training

GPT has two main stages:

## 1. Pre-training

The model learns from large amounts of text.

It learns:

- Grammar
- Facts
- Language patterns

Task:

```
Predict next token
```

---

## 2. Fine-tuning

The model is adjusted for specific tasks.

Example:

- Question answering
- Text generation

---

# 13. GPT Example

## Text Completion

Input:

```
Artificial Intelligence is
```

Output:

```
a field of computer science that enables machines to learn.
```

---

## Story Generation

Input:

```
Write a story about a robot.
```

Output:

```
A robot named Alex lived in a futuristic city...
```

---

# 14. Applications of GPT

- Chatbots
- Content generation
- Code generation
- Translation
- Email writing
- Summarization

---

# 15. BERT vs GPT

| Feature | BERT | GPT |
|---------|------|-----|
| Year | 2018 | 2018 |
| Developer | Google | OpenAI |
| Architecture | Encoder Only | Decoder Only |
| Main Goal | Understanding text | Generating text |
| Reading Style | Bidirectional | Left-to-right |
| Output | Meaning/representation | New text |
| Training | Masked words | Next word prediction |
| Example | Answer questions | Write stories |

---

# Encoder vs Decoder

| Encoder (BERT) | Decoder (GPT) |
|-----------------|---------------|
| Reads complete input | Reads previous tokens |
| Understands context | Generates text |
| Good for classification | Good for generation |
| Cannot create long text | Creates new content |

---

# Key Takeaways

- BERT and GPT were introduced in 2018.
- Both are based on Transformer architecture.
- BERT uses only the Encoder.
- GPT uses only the Decoder.
- BERT focuses on understanding language.
- GPT focuses on generating language.
- These models became the foundation of modern LLMs.

---

# Summary

BERT introduced bidirectional language understanding using the Transformer Encoder, making machines better at understanding context. GPT introduced decoder-based text generation by predicting the next token. Together, BERT and GPT started the modern era of Large Language Models.

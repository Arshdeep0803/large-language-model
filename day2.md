# Chapter 2: Transformer (2017)

## Table of Contents

1. Introduction
2. Why Was Transformer Introduced?
3. Problems with RNN and LSTM
4. What is a Transformer?
5. Transformer Architecture
6. Encoder
7. Decoder
8. Self-Attention
9. Scaled Dot-Product Attention
10. Multi-Head Attention
11. Positional Encoding
12. Feed Forward Neural Network (FFN)
13. Residual Connection
14. Layer Normalization
15. Working of Transformer
16. Advantages
17. Limitations
18. Applications
19. Examples
20. Summary

---

# 1. Introduction

The **Transformer** is a deep learning architecture introduced by Google researchers in **2017** in the paper:

> **"Attention Is All You Need"**

It became the foundation of modern Large Language Models (LLMs) such as **BERT, GPT, T5, PaLM, ChatGPT, Gemini, and LLaMA**.

---

# 2. Why Was Transformer Introduced?

Before Transformers, NLP models mainly used:

- Recurrent Neural Networks (RNN)
- Long Short-Term Memory (LSTM)

These models worked well but had several limitations.

---

# 3. Problems with RNN and LSTM

## Problem 1: Sequential Processing

RNN processes one word at a time.

Example:

```
I → love → learning → AI
```

The next word cannot be processed until the previous word is completed.

This makes training slow.

---

## Problem 2: Long-Term Dependencies

Example:

```
The boy who won the competition is very happy.
```

RNN may forget that **boy** is the subject because it appeared many words earlier.

---

## Problem 3: Difficult Parallel Processing

Since RNN processes words one by one, GPUs cannot efficiently process the entire sentence simultaneously.

---

# 4. What is a Transformer?

A Transformer is a neural network architecture that uses **Self-Attention** instead of recurrence to understand relationships between words.

Unlike RNN, the Transformer processes **all words at the same time**, making it much faster and more effective.

---

# 5. Transformer Architecture

```
             Input Sentence
                   │
          Positional Encoding
                   │
          ┌──────────────────┐
          │     Encoder      │
          └──────────────────┘
                   │
          Context Representation
                   │
          ┌──────────────────┐
          │     Decoder      │
          └──────────────────┘
                   │
             Output Sentence
```

The Transformer has two main parts:

- Encoder
- Decoder

---

# 6. Encoder

The Encoder reads and understands the input sentence.

Its job is to produce a meaningful representation of every word.

Example:

Input:

```
The cat sat on the mat.
```

The encoder understands:

- cat = animal
- sat = action
- mat = object

---

# 7. Decoder

The Decoder generates the output one word at a time.

Example:

Input:

```
Translate:
Hello
```

Output:

```
Bonjour
```

The decoder predicts each next word until the sentence is complete.

---

# 8. Self-Attention

Self-Attention is the most important idea in the Transformer.

It allows every word to look at every other word in the sentence to understand their relationships.

Example:

```
The animal didn't cross the road because it was tired.
```

Self-attention understands:

```
it → animal
```

instead of

```
it → road
```

---

# 9. Scaled Dot-Product Attention

The Transformer calculates how important each word is by comparing three vectors:

- Query (Q)
- Key (K)
- Value (V)

Formula:

```
Attention(Q,K,V)
=
Softmax(QKᵀ / √dk)V
```

Simple meaning:

The model assigns higher attention to more relevant words.

---

# 10. Multi-Head Attention

Instead of looking at only one relationship, the Transformer looks at several relationships simultaneously.

Each attention head learns different information.

Example:

Sentence:

```
The boy kicked the ball.
```

One head learns:

```
boy → kicked
```

Another head learns:

```
kicked → ball
```

Using multiple heads helps the model understand language more effectively.

---

# 11. Positional Encoding

Transformers process all words simultaneously, so they need information about word order.

Positional Encoding adds position information.

Example:

```
I love AI
```

Word positions:

```
I      → Position 1
love   → Position 2
AI     → Position 3
```

Without positional encoding, the model would not know the order of words.

---

# 12. Feed Forward Neural Network (FFN)

After attention, each token passes through a small neural network called the Feed Forward Network.

Its purpose is to learn more complex patterns and improve the representation of each word.

---

# 13. Residual Connection

Residual connections pass the original input directly to the output of a layer.

Benefits:

- Easier training
- Better gradient flow
- Prevents information loss

---

# 14. Layer Normalization

Layer Normalization normalizes values after each layer.

Benefits:

- Faster training
- Stable learning
- Better convergence

---

# 15. Working of Transformer

Step 1

Input sentence

```
I love AI
```

↓

Step 2

Tokenization

```
I
love
AI
```

↓

Step 3

Positional Encoding

↓

Step 4

Encoder processes all words simultaneously using Self-Attention.

↓

Step 5

Decoder predicts one word at a time.

↓

Step 6

Final Output

---

# 16. Advantages

- Parallel processing
- Faster training
- Better understanding of long sentences
- Captures long-range dependencies
- Highly scalable
- Foundation of modern LLMs

---

# 17. Limitations

- Requires large datasets
- High computational cost
- High memory usage
- Expensive to train

---

# 18. Applications

- Machine Translation
- Chatbots
- Text Summarization
- Question Answering
- Speech Recognition
- Code Generation
- Text Generation

---

# 19. Examples

## Example 1

Input

```
The capital of France is
```

Output

```
Paris
```

---

## Example 2

Translation

Input

```
Hello
```

Output

```
Bonjour
```

---

## Example 3

Question Answering

Input

```
Who invented Python?
```

Output

```
Guido van Rossum
```

---

# 20. Transformer vs RNN

| Feature | RNN | Transformer |
|----------|-----|-------------|
| Processing | Sequential | Parallel |
| Speed | Slow | Fast |
| Long-term Memory | Limited | Excellent |
| Self-Attention | No | Yes |
| Parallel Training | No | Yes |
| Used in Modern LLMs | No | Yes |

---

# Key Takeaways

- Introduced in **2017**.
- Based on the paper **Attention Is All You Need**.
- Uses **Self-Attention** instead of recurrence.
- Processes all words in parallel.
- Contains **Encoder** and **Decoder**.
- Foundation for BERT, GPT, T5, PaLM, ChatGPT, Gemini, and other modern LLMs.

---

# Summary

The Transformer revolutionized Natural Language Processing by replacing sequential processing with Self-Attention. It consists of an Encoder for understanding input and a Decoder for generating output. Its speed, scalability, and ability to capture long-range dependencies made it the foundation of modern Large Language Models.

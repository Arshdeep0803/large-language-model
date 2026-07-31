# Chapter 4: GPT-2 and T5 (2019)

## Table of Contents

1. Introduction
2. GPT-2 (2019)
3. GPT-2 Architecture
4. How GPT-2 Works
5. Improvements Over GPT
6. GPT-2 Examples
7. Applications of GPT-2
8. Limitations of GPT-2
9. T5 (2019)
10. T5 Architecture
11. Text-to-Text Framework
12. How T5 Works
13. T5 Examples
14. Applications of T5
15. GPT-2 vs T5
16. Summary

---

# 1. Introduction

After GPT and BERT were introduced in 2018, researchers focused on improving language models by increasing:

- Model size
- Training data
- Ability to understand and generate text

In 2019, two important models were introduced:

1. **GPT-2 by OpenAI**
2. **T5 by Google**

Both are based on the Transformer architecture but have different approaches.

---

# 2. GPT-2 (2019)

## Full Form

**GPT-2 = Generative Pre-trained Transformer 2**

## Developed By

OpenAI

## Architecture

GPT-2 uses:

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

# 3. Purpose of GPT-2

GPT-2 was developed to improve text generation.

It can:

- Complete sentences
- Write stories
- Generate articles
- Answer questions
- Create human-like text

---

# 4. GPT-2 Improvements Over GPT

## 1. Larger Model Size

GPT:

```
117 Million parameters
```

GPT-2:

```
1.5 Billion parameters
```

More parameters allowed GPT-2 to learn more complex language patterns.

---

## 2. Larger Training Dataset

GPT-2 was trained on:

```
WebText Dataset
```

It contained millions of web pages.

---

## 3. Better Text Generation

GPT-2 generated more natural and meaningful text compared to GPT.

---

# 5. How GPT-2 Works

GPT-2 uses:

```
Autoregressive Language Modeling
```

Meaning:

It predicts the next word based on previous words.

Example:

Input:

```
The sun rises in the
```

Prediction:

```
east
```

Then:

```
The sun rises in the east
```

---

# 6. GPT-2 Examples

## Example 1: Story Generation

Input:

```
Write a story about a robot.
```

Output:

```
A robot named Alex lived in a futuristic city where humans and machines worked together.
```

---

## Example 2: Text Completion

Input:

```
Artificial Intelligence is
```

Output:

```
changing the way humans interact with technology.
```

---

## Example 3: Question Answering

Input:

```
What is machine learning?
```

Output:

```
Machine learning is a method where computers learn patterns from data.
```

---

# 7. Applications of GPT-2

- Text generation
- Content writing
- Story creation
- Chatbots
- Text completion
- Language experiments

---

# 8. Limitations of GPT-2

- Limited reasoning ability
- Can generate incorrect information
- Smaller than modern LLMs
- No true understanding of facts
- Cannot handle very long context

---

# 9. T5 (2019)

## Full Form

**T5 = Text-To-Text Transfer Transformer**

## Developed By

Google Research

## Architecture

T5 uses:

```
Encoder + Decoder Transformer
```

Architecture:

```
Input Text
     ↓
Encoder
     ↓
Decoder
     ↓
Output Text
```

---

# 10. Purpose of T5

T5 introduced a new idea:

> Convert every NLP problem into a text-to-text problem.

Meaning:

Input is always text.

Output is always text.

---

# 11. Text-to-Text Framework

Different tasks are converted into the same format.

---

## Translation

Input:

```
translate English to French: Hello
```

Output:

```
Bonjour
```

---

## Summarization

Input:

```
summarize: Artificial Intelligence helps machines learn.
```

Output:

```
AI helps machines learn.
```

---

## Question Answering

Input:

```
question: Who created Python?
context: Python was created by Guido van Rossum.
```

Output:

```
Guido van Rossum
```

---

# 12. How T5 Works

Step 1:

Input task is converted into text format.

Example:

```
summarize: Long paragraph
```

↓

Step 2:

Encoder understands the input.

↓

Step 3:

Decoder generates the output.

↓

Final:

```
Short summary
```

---

# 13. T5 Examples

## Example 1: Translation

Input:

```
translate English to German: Good morning
```

Output:

```
Guten Morgen
```

---

## Example 2: Classification

Input:

```
sentiment: This movie is amazing.
```

Output:

```
Positive
```

---

## Example 3: Summarization

Input:

```
summarize: A long research article
```

Output:

```
Short summary of the article
```

---

# 14. Applications of T5

- Translation
- Summarization
- Question answering
- Text classification
- Information extraction

---

# 15. GPT-2 vs T5

| Feature | GPT-2 | T5 |
|---------|-------|----|
| Developer | OpenAI | Google |
| Year | 2019 | 2019 |
| Architecture | Decoder Only | Encoder + Decoder |
| Main Purpose | Text generation | Text transformation |
| Training | Next token prediction | Text-to-text learning |
| Example | Story writing | Translation |

---

# 16. GPT vs GPT-2

| Feature | GPT | GPT-2 |
|---------|-----|-------|
| Year | 2018 | 2019 |
| Parameters | 117M | 1.5B |
| Training Data | Smaller | Larger |
| Text Quality | Good | Better |
| Generation Ability | Basic | More realistic |

---

# Key Takeaways

- GPT-2 improved GPT by increasing model size and training data.
- GPT-2 uses a decoder-only Transformer.
- GPT-2 generates text by predicting the next token.
- T5 introduced the text-to-text approach.
- T5 uses both encoder and decoder.
- GPT-2 focuses on generation.
- T5 handles many NLP tasks using one framework.

---

# Summary

GPT-2 was a major improvement over GPT, showing that larger models with more data can generate better text. T5 introduced a universal text-to-text framework where every NLP task is converted into text input and text output. Both models became important steps toward modern Large Language Models.

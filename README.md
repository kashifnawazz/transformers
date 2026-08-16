# Learning Artificial Intelligence

A learning-focused repository for understanding **Artificial Intelligence from the ground up**, especially for developers coming from **web development**.

The goal is not to provide a collection of ready-made AI libraries or abstractions. Instead, this repository focuses on understanding the concepts, mathematics, architectures, and building blocks behind modern AI systems.

---

## 🧭 Learning Path

```text
Artificial Intelligence
└── Machine Learning
    └── Neural Networks
        ├── Feed-Forward Networks
        ├── CNNs (Convolutional Neural Networks)
        ├── RNNs (Recurrent Neural Networks)
        └── Transformers
            ├── BERT
            ├── GPT
            ├── Qwen
            ├── LLaMA
            └── T5
```

This hierarchy is a **learning map**, not a strict classification of every AI technique.

---

## 🤖 Artificial Intelligence

**Artificial Intelligence (AI)** is the broader field of building systems that can perform tasks that normally require some form of human intelligence.

Examples include:

- Understanding language
- Recognizing images
- Making predictions
- Planning and decision-making
- Generating text, images, audio, or code
- Learning patterns from data

AI is the broadest concept in this learning path.

---

## 📊 Machine Learning

**Machine Learning (ML)** is a major part of AI where systems learn patterns from data rather than being explicitly programmed with every rule.

A simplified idea is:

```text
Data
  ↓
Learning Algorithm
  ↓
Model
  ↓
Predictions
```

For example, instead of writing thousands of rules to identify spam emails, we can provide examples of spam and non-spam emails and allow a model to learn patterns from them.

---

## 🧠 Neural Networks

**Neural networks** are machine-learning models inspired loosely by the way biological neurons process information.

A simple neural network can look like:

```text
Input
  ↓
Hidden Layer
  ↓
Hidden Layer
  ↓
Output
```

Neural networks are built from interconnected mathematical operations called **neurons**.

As networks become deeper and more complex, they can learn increasingly complicated patterns.

---

# Neural Network Architectures

Different neural-network architectures are designed to handle different types of problems.

## 1. Feed-Forward Networks

A **Feed-Forward Neural Network** is one of the simplest neural-network architectures.

Information flows in one direction:

```text
Input
  ↓
Layer
  ↓
Layer
  ↓
Output
```

There is no recurrent memory or feedback loop.

They are useful for learning the fundamental ideas behind neural networks, such as:

- Neurons
- Weights
- Biases
- Activation functions
- Forward propagation
- Loss functions
- Backpropagation
- Gradient descent

---

## 2. CNNs — Convolutional Neural Networks

**Convolutional Neural Networks (CNNs)** are designed primarily for spatial data, especially images.

A CNN can learn increasingly complex visual patterns:

```text
Image
  ↓
Edges
  ↓
Shapes
  ↓
Parts
  ↓
Objects
```

For example:

```text
Pixels
  ↓
Edges
  ↓
Corners / Textures
  ↓
Eyes / Ears / Shapes
  ↓
Face
```

CNNs are commonly used for:

- Image classification
- Object detection
- Image segmentation
- Computer vision

---

## 3. RNNs — Recurrent Neural Networks

**Recurrent Neural Networks (RNNs)** are designed for sequential data.

Unlike a basic feed-forward network, an RNN maintains a hidden state that carries information from previous steps.

```text
x₁ → RNN → h₁
           ↓
x₂ → RNN → h₂
           ↓
x₃ → RNN → h₃
           ↓
x₄ → RNN → h₄
```

This makes RNNs useful for data where order matters:

- Text
- Speech
- Time series
- Sensor data

RNNs are also important historically because understanding their limitations helps explain why architectures such as Transformers became so important.

---

# Transformers

**Transformers** are neural-network architectures built around the idea of **attention**.

Instead of processing a sequence strictly one step at a time like a traditional RNN, Transformers can model relationships between different elements of a sequence using attention mechanisms.

A simplified Transformer looks like:

```text
Input Tokens
     ↓
Embeddings
     ↓
Positional Information
     ↓
Transformer Block
     ├── Self-Attention
     ├── Feed-Forward Network
     └── Normalization
     ↓
Transformer Block
     ↓
...
     ↓
Output
```

Transformers are the foundation of many modern AI systems.

Important concepts to learn here include:

- Tokenization
- Embeddings
- Positional encoding
- Self-attention
- Query, Key, Value
- Multi-head attention
- Feed-forward networks
- Residual connections
- Layer normalization
- Causal attention
- KV cache
- Autoregressive generation

---

# Transformer Models

The Transformer architecture can be used to build many different models.

Some important examples include:

### BERT

**BERT** is a Transformer-based model designed primarily for understanding language.

It became especially influential for tasks such as:

- Text classification
- Question answering
- Semantic understanding
- Text representation

---

### GPT

**GPT** stands for **Generative Pre-trained Transformer**.

GPT-style models are designed primarily for generating text one token at a time.

A simplified generation process looks like:

```text
Prompt
  ↓
Tokens
  ↓
Transformer
  ↓
Next-token prediction
  ↓
New token
  ↓
Transformer
  ↓
Next token
  ↓
...
```

Modern large language models build upon this general idea at much larger scales.

---

### Qwen

**Qwen** is a family of modern language models developed by Alibaba Cloud.

Studying Qwen is useful for understanding how contemporary LLMs are structured and deployed.

Topics worth exploring include:

- Transformer architecture
- Tokenization
- Model weights
- Quantization
- KV cache
- Inference
- Model formats
- CPU/GPU inference

---

### LLaMA

**LLaMA** is a family of large language models developed by Meta.

LLaMA models are widely used in research, experimentation, and open-source AI applications.

They are also useful examples for understanding modern decoder-only Transformer architectures.

---

### T5

**T5** stands for **Text-To-Text Transfer Transformer**.

T5 approaches many language tasks as text-to-text problems.

For example:

```text
Input:
translate English to German: Hello

Output:
Hallo
```

This makes T5 an interesting model for understanding how the same Transformer architecture can be applied to different language tasks.

---

# 🌐 For Web Developers

If you come from web development, AI can initially feel very different.

You may already understand concepts such as:

```text
HTTP
APIs
Databases
Servers
Frontend
Backend
Requests
Responses
```

AI introduces another layer:

```text
Data
  ↓
Mathematics
  ↓
Machine Learning
  ↓
Neural Networks
  ↓
Model Architecture
  ↓
Training
  ↓
Inference
  ↓
AI Application
```

The purpose of this repository is to connect these two worlds.

For example, a web developer might normally think:

```text
Frontend
   ↓
API
   ↓
Backend
   ↓
Database
```

AI systems add a model into that architecture:

```text
Frontend
   ↓
API
   ↓
AI Application
   ↓
Model
   ↓
Inference
   ↓
Response
```

The goal is to understand **what happens inside the model**, rather than treating the model as a black box.

---

# 🎯 Learning Philosophy

This repository follows a **learn by understanding and building** approach.

Instead of starting with:

```python
model = SomeLibrary.load(...)
```

the learning process should gradually answer questions such as:

- What is a neuron?
- What is a tensor?
- What are weights?
- What is a matrix multiplication?
- What is an activation function?
- What is a loss function?
- How does backpropagation work?
- What is gradient descent?
- How does attention work?
- What are Query, Key, and Value?
- How does a Transformer process tokens?
- How are model weights stored?
- What happens during inference?
- Where does the KV cache live?
- How does CPU/GPU inference work?

The objective is **understanding the machinery behind AI**, not just learning how to call an API.

---

# 🛠️ What This Repository Will Explore

The repository may gradually cover:

```text
Mathematics
   ↓
Linear Algebra
   ↓
Probability
   ↓
Calculus
   ↓
Machine Learning
   ↓
Neural Networks
   ↓
CNNs / RNNs
   ↓
Attention
   ↓
Transformers
   ↓
LLMs
   ↓
Training
   ↓
Inference
   ↓
Model Serving
```

The exact path can evolve as the learning progresses.

---

# 🚀 Goal

The long-term goal is to go from:

> "I can use an AI model."

to:

> "I understand how an AI model works."

And eventually:

> "I can build the important pieces myself."

This repository is therefore a **learning journey into Artificial Intelligence**, created with developers from web development in mind.

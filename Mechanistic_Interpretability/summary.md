#  Mechanistic Interpretability — A Beginner’s Guide

---

##  1. What Is Mechanistic Interpretability?

**Mechanistic interpretability** (often called *mech interp*) is the scientific effort to **reverse-engineer neural networks** — to understand *how* their internal components (neurons, weights, attention heads, etc.) implement specific algorithms or reasoning processes.

> Think of it like **neuroscience for AIs**, but with full access to every “neuron” and “synapse.”

It goes beyond asking *what* the model outputs, and instead asks *how* it produces that output internally.

---

##  2. Why It Matters

Mechanistic interpretability is a core part of **AI alignment and control**, because it provides:

1. **Transparency** — We can *see* what the model is doing inside.  
2. **Debugging** — We can detect harmful or deceptive internal processes.  
3. **Verification** — We can *prove* a model behaves as intended.  
4. **Trust** — Understanding “how it thinks” helps ensure its goals match ours.

Without interpretability, advanced AIs are *black boxes* — unpredictable and un-auditable.

---

##  3. The Core Idea: Circuits and Mechanisms

Neural networks are made of billions of parameters. Mechanistic interpretability aims to **map these to understandable algorithms**.

Researchers study:
- **Neurons** — what each represents  
- **Attention heads** — how they route information  
- **Circuits** — groups of components implementing functions  
- **Mechanisms** — causal chains of computation  

Example findings:
- **“Induction heads”** in transformers copy sequences forward in text (pattern completion).
- **“Name mover heads”** track entities like pronouns and names across sentences.

---

##  4. Levels of Interpretability

| Level | Focus | Example |
|--------|--------|---------|
| **Neuron-level** | Single neuron meanings | “This neuron activates for dog faces.” |
| **Feature-level** | Distributed representations | “This direction encodes gender.” |
| **Circuit-level** | Interaction of multiple components | “These heads handle subject–verb agreement.” |
| **System-level** | Whole-model computation | “Layers form a multi-step reasoning pipeline.” |

Mechanistic interpretability’s goal:  
> Build a **causal model** of how a network computes its outputs.

---

##  5. Mechanistic vs. Correlational Interpretability

Traditional interpretability (like saliency maps) shows *correlations*.  
Mechanistic interpretability seeks *causal understanding*.

> “If I disable this neuron, does the model’s behavior change as predicted?”

This makes it more like **experimental science** than visualization.

---

##  6. Foundational Work and Papers

| Area | Paper / Resource | Author / Organization |
|-------|------------------|-----------------------|
| **Intro** | *Zoom In: An Introduction to Circuits* | Olah et al., OpenAI (2020) |
| **Transformer Circuits** | *A Mathematical Framework for Transformer Circuits* | Elhage et al., Anthropic (2021) |
| **Superposition** | *Toy Models of Superposition* | Anthropic (2022) |
| **Feature Extraction** | *Sparse Autoencoders for Feature Extraction* | Anthropic (2024) |
| **Automation** | *Towards Monosemanticity* | Anthropic (2023) |
| **Tutorials** | *Mechanistic Interpretability, Explained* | Neel Nanda (Blog) |

---

##  7. Tools for Practicing

| Tool | Purpose | Link |
|------|----------|------|
| **TransformerLens** | Analyze transformers easily | [github.com/neelnanda-io/TransformerLens](https://github.com/neelnanda-io/TransformerLens) |
| **CircuitsVis** | Visualize neurons and attention | [circuitsvis.github.io](https://circuitsvis.github.io) |
| **NeuroScope** | Inspect activations across layers | [github.com/AlignmentResearch/NeuroScope](https://github.com/AlignmentResearch/NeuroScope) |
| **OpenAI Microscope** | Explore model internals visually | [microscope.openai.com](https://microscope.openai.com) |

---

##  8. What It Looks Like in Practice

A typical mechanistic interpretability workflow:

1. **Pick a model** — e.g. GPT-2 Small.  
2. **Identify a behavior** — e.g. predicting closing brackets.  
3. **Trace activations** — find which heads/layers activate.  
4. **Form a hypothesis** — e.g. “Head 7.1 tracks opening brackets.”  
5. **Test via intervention** — zero that head and observe changes.  
6. **Document the circuit** —

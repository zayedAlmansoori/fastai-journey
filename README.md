# fastai-journey

A system designer learning the modeling layer. Notebooks, deployments, and lessons from working through [fast.ai Practical Deep Learning for Coders](https://course.fast.ai/).

## About

This repo tracks my journey through fast.ai Part 1. Each lesson folder contains the notebook I built, what I learned, and notes on where the model surprised me. The goal isn't to "complete the course" — it's to build small things, break them on purpose, and understand why.

## Lessons

### Lesson 1 — Getting started

**Project:** AI vs Real image classifier — can a fine-tuned ResNet18 tell apart AI-generated images from real photographs?

**Dataset:** ~150 images per class, scraped via DuckDuckGo image search.
- AI portraits: Midjourney
- AI landscapes: DALL-E
- Real portraits: Unsplash beauty/portrait photography
- Real landscapes: stock landscape photography

Mapped down to two logical classes (`ai` and `real`) using a custom `get_y` function so the model would learn AI vs real rather than portrait vs landscape.

**Model:** `vision_learner` with `resnet18`, fine-tuned for 3 epochs. Reached low validation error quickly — which turned out to be misleading.

**Out-of-distribution tests:**

| Test | Image | Predicted | Confidence | Truth |
|------|-------|-----------|-----------:|-------|
| 1 | Midjourney v4/v5 portrait | ai | 90% | ai ✓ |
| 2 | DALL-E portrait | real | 86% | ai ✗ |
| 3 | Midjourney landscape | ai | 90% | ai ✓ |
| 4 | Midjourney v6 portrait | ai | 76% | ai ✓ |
| 5 | Unsplash beauty portrait | ai | 53% | real ✗ |

**What I actually learned:**

The model didn't learn "is this AI-generated?" — it learned **"does this look like a Midjourney aesthetic?"** That explains every result above:
- Strong on Midjourney inputs (its training signal).
- Confidently wrong on DALL-E portraits (different visual signature).
- Still correct on Midjourney landscapes (the style transfers across subjects).
- Softer on Midjourney v6 (the aesthetic is evolving).
- Coin-flip on glossy real photos (polished aesthetics look Midjourney-adjacent).

This is a classic **spurious correlation** — the model latched onto a feature that correlated with the label in training but isn't the real underlying concept. The fix is in the data, not the model: each AI generator needs to cover both portraits and landscapes, and the real photos need more variety beyond polished Unsplash shots.

The bigger takeaway: in production ML, the dataset teaches the model what to learn. Not the architecture, not the hyperparameters — the dataset.

### Lesson 2 — Deployment

In progress.

## Stack

- Python, PyTorch, fastai
- Hugging Face Transformers, Gradio
- Kaggle Notebooks (free GPU)
- `ddgs` for image search

## Roadmap

- [x] Lesson 1 — Getting started
- [ ] Lesson 2 — Deployment
- [ ] Lesson 3 — Neural net foundations
- [ ] Lesson 4 — Natural Language (NLP)
- [ ] Lesson 5 — From-scratch model
- [ ] Lesson 6 — Random forests
- [ ] Lesson 7 — Collaborative filtering
- [ ] Lesson 8 — Convolutions (CNNs)

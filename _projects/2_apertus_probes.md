---
layout: page
title: "Detection Is Not Early Warning: Evaluating Token-Level Alarms on Language Model Failures"
description: Linear probes on LLM hidden states that warn, token by token, before a model falls into a repetitive loop. Accepted at the NeurIPS 2026 Workshop on Interpretability as a Science.
importance: 2
category: research
related_publications: false
authors:
  - Marco De Negri
  - Luca Sartori
  - Lorenzo Baggi
  - Moritz Reihs
more_authors:
  - Eduard F. Ďurech
  - Mennatallah El-Assady
  - Valentina Pyatkin
  - Anna Hedström
group: ETH AI Center, Apertus Group
period: Spring 2026 – present
arxiv: 2611.16803
---

_This page is still a work in progress — for now it's just a quick summary of the project._

**ETH AI Center, Apertus group** (Dr. Anna Hedström, Dr. Valentina Pyatkin) — Spring 2026 – present · Accepted at the NeurIPS 2026 Workshop: Interpretability as a Science

Trained linear probes on the hidden states of Apertus-8B, Llama-3.1-8B and Mistral-7B to warn, token by token, that a model is about to fall into a repetitive loop, before it shows in the text.

Proposed PREWARN, which calibrates a token-level monitor to an error budget and scores its alarms against a human-verified failure onset. On repetitive degeneration, AUROC rates a rule that only reads the response length as near-perfect, while probes on Apertus-8B and Llama-3.1-8B warn before most loops (median 137–232 tokens early) and no untrained baseline beats random alarms. All experiments run on the Alps supercomputer (CSCS).

Also presented as a poster at the [Machine Intelligence Summit 2026](https://machine-intelligence.io/) in Zürich.

The paper is available on [arXiv](https://arxiv.org/abs/2611.16803).

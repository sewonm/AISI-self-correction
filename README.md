# Investigating Self-Correction in Reasoning Models

## Overview

This project investigates when and how reasoning models self-correct through mechanistic interpretability techniques. In particular, we aim to study whether language models can recover from errors induced through activation steering and potentially identify the mechanisms responsible for self-correction.

## Methodology

- Evaluate baseline model performance on true/false factual statements.
- Extract and analyze internal model activations.
- Construct activation directions associated with factually incorrect responses.
- Induce errors through activation steering.
- Investigate whether and under what conditions models self-correct.
- Potentially identify mechanisms responsible for self-correction through attribution patching.

## Tools and Models

- Qwen3
- NNsight
- PyTorch
- Hugging Face Transformers


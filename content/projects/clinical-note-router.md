---
title: "Clinical Note Router"
summary: "Routes medical transcription notes to 1 of 9 specialties with a fine-tuned Bio_ClinicalBERT (0.90 macro F1), served from an Elixir/Phoenix app."
weight: 5
---

A model that reads a medical transcription note and predicts which specialty should get it, plus a small web app that serves it. Built on the public MTSamples dataset (no real patient data).

- **Results:** macro F1 0.902 with Bio_ClinicalBERT, vs 0.856 for a TF-IDF + logistic regression baseline
- **Stack:** Python (pandas, scikit-learn, Hugging Face Transformers, PyTorch), Elixir/Phoenix LiveView, Bumblebee
- **Code:** [mtsamples-routing](https://github.com/paulsullivanjr/mtsamples-routing) (cleaning, baselines, fine-tuning) and [routing_demo](https://github.com/paulsullivanjr/routing_demo) (Phoenix demo app)
- **Model:** [paulSC70/bioclinicalbert-mtsamples-routing](https://huggingface.co/paulSC70/bioclinicalbert-mtsamples-routing) on the Hugging Face Hub

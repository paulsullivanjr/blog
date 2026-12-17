---
title: "Scholar (open source contributor)"
summary: "Merged contributions to Scholar, the traditional machine learning library in Elixir's Nx ecosystem (the project family behind Nx and Bumblebee)."
weight: 1
---

[Scholar](https://github.com/elixir-nx/scholar) brings traditional machine learning (regression, clustering, metrics and more) to Elixir, built on Nx. It's part of [elixir-nx](https://github.com/elixir-nx), the organization behind Elixir's numerical computing stack.

My merged pull requests add evaluation metrics, implemented as numerical definitions (`defn`) so they compile and run on any Nx backend:

- **[Matthews Correlation Coefficient](https://github.com/elixir-nx/scholar/pull/203)**: a balanced score for binary classifiers that stays meaningful when classes are imbalanced
- **[Discounted Cumulative Gain](https://github.com/elixir-nx/scholar/pull/188)**: a ranking metric that rewards putting the most relevant results first

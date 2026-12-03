# DecisionLab — Behavioral Choice Explorer

An interactive D3.js visualization for exploring human decision-making under risk, developed for CS475: Data Visualization.

## Live Demo

https://qhn2509.github.io/decisionlab-behavioral-explorer/

## Research Question

How closely do observed human choices align with expected value?

## Dataset and Findings

The Choices13k dataset contains 14,568 experimental condition rows representing 13,006 unique decision problems.

- Mean observed B-rate: 51.9%
- Expected-value alignment: 75.1%
- Expected-value mismatch: 24.9%
- Tied conditions excluded from alignment analysis: 502

These statistics describe aggregated experimental conditions rather than individual participants.

## Features

- Interactive scatter plot
- Brushing and linked histogram
- Feedback and ambiguity filters
- Individual decision problem exploration
- Automatic dataset loading
- Expected payoff comparison

## Run Locally

Clone or download the repository and run:

`python3 -m http.server 8000`

Open http://localhost:8000 in a web browser.

Alternatively, open index.html directly and manually select the bundled CSV file.

## Relationship to DecisionLab

This project is an independent visualization module complementing DecisionLab's existing machine-learning research. It does not modify the original research pipeline or display model predictions.

## Limitations

The analysis is descriptive rather than causal. Departures from expected value do not necessarily indicate irrational behavior.

## References

- Peterson et al. (2021). Using large-scale experiments and machine learning to discover theories of human decision-making. Science, 372, 1209–1214. https://doi.org/10.1126/science.abe2629
- Choices13k: https://github.com/jcpeterson/choices13k
- D3.js: https://d3js.org/

## AI Assistance

ChatGPT assisted with visualization design, implementation, debugging, and documentation.

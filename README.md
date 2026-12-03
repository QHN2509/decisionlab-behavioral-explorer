# DecisionLab — Behavioral Choice Explorer (CS475 prototype)

## Run
Open `index.html` in a current desktop browser. D3.js v3 is bundled, so the illustrative demonstration works offline. For real analysis, click **Load official CSV online**, or download `c13k_selections.csv` from https://github.com/jcpeterson/choices13k and select the file in the page. The original research repository and ML model are not modified. The prototype starts with 260 deterministic synthetic rows explicitly labeled as such. Do not report statistics from these rows as findings.

The official CSV was not downloaded in the development environment, so remote loading and the entire official dataset still need verification. Local CSV ingestion, filters, brushing, problem selection and reset were tested in Chromium with synthetic and small test data. For submission, include the actual dataset if its redistribution terms permit, confirm counts and excluded rows, verify the published site, and cite data and libraries. If required, check the instructor's policy on using earlier work and on D3 version. No existing DecisionLab code was reused in this prototype.

## Story and interactions
Question: How does observed majority choice relate to the expected-payoff advantage of Gamble B? The scatterplot uses zero EV difference and 50% B-rate reference lines. Color distinguishes agreement, disagreement and ties. Brush a quadrant or range to see the linked histogram and condition details. Filter feedback and ambiguity to explore descriptive subgroup differences; they are not causal effects. Use the dropdown for details without brushing. It lists the first 300 selected rows in source order.

EV(A) = pHa*Ha + (1-pHa)*La; EV(B) = pHb*Hb + (1-pHb)*Lb. Hb represents a lottery mean, not necessarily a single payoff. Each dot is a condition row, not one person. B-rate is an observed aggregate of repeated choices averaged across subjects. The displayed mean is unweighted across condition rows. Majority alignment excludes ties in either EV or B-rate. Actual payoff distribution and risk preferences are not modeled by the EV benchmark. No ML predictions or causal claims are made.

## Demo sequence (2 minutes)
1. Load real data. Introduce the two axes and the two reference lines.
2. Brush the upper-left quadrant: B has a lower EV, but observed B-rate is above 50%. The histogram and selection count update.
3. Reset, then compare feedback and ambiguity conditions, using descriptive language.
4. Select a decision problem to show the payoffs, probabilities and EV comparison.
5. Explain why this module is separate from DecisionLab's existing ML pipeline.

## Submission checklist
- Verify official data and results; no synthetic data in scientific findings.
- Host `index.html` using GitHub Pages or another static host and test from a separate machine.
- Include source/data and local instructions (or approved source link if allowed).
- Prepare ~750-word PDF with eight required headings and both personal reflection questions.
- State AI assistance and earlier DecisionLab work according to course policy.
- Cite Peterson, J. C., Bourgin, D. D., Agrawal, M., Reichman, D., & Griffiths, T. L. (2021). Using large-scale experiments and machine learning to discover theories of human decision-making. Science, 372, 1209–1214. https://doi.org/10.1126/science.abe2629; Choices13k repository https://github.com/jcpeterson/choices13k; D3.js https://d3js.org/ (bundled D3 version 3).

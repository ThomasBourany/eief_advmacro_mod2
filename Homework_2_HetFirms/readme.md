# Homework 2 -- Firm productivity, firm dynamics, and misallocation

This homework uses firm-level data on US listed firms (Compustat) to estimate firm productivity, revisit the facts on firm heterogeneity seen in Lecture 6, and measure misallocation in the spirit of Hsieh and Klenow (2009), seen in Lecture 7.

*Due* **Tuesday, December 22** (8:00 pm).

Notebook: [`Firm_Productivity_and_Wedge_Accounting.ipynb`](Firm_Productivity_and_Wedge_Accounting.ipynb)

Data: [`output/compustat_clean.csv`](output/compustat_clean.csv), a firm-year panel for 1987–2025 to which the sample selection and the construction of the capital stock have already been applied. The fields and the steps are described at the top of the notebook. Read `gvkey` as text.

## Part 1 -- Firm-level TFP with Compustat

- Describe the data and the sample selection, and construct the capital stock with the perpetual inventory method.
- Estimate firm-level TFP as the residual of a production function with firm and year fixed effects and sector-specific elasticities.
- Estimate the persistence of TFP and how its dispersion has changed; relate TFP and its innovations to hiring and investment.
- Revisit the facts seen in class: the firm size distribution and its power-law tail, firm growth and Gibrat's law, job reallocation over time, and (optional) lumpy investment.

## Part 2 -- Misallocation: wedges and reallocation

- Apply Hsieh and Klenow (2009) to manufacturing firms: compute TFPR, TFPQ, and the output and capital wedges relative to the industry.
- Trim outliers, plot the distributions of productivity and wedges, and decompose the dispersion of TFPR.
- Ask whether productive firms are more distorted, and whether the correlation between TFPQ and TFPR is mechanical.
- Compute the gains from reallocating inputs within industries, follow them over time, and find which firms and industries drive them.
- Check the robustness of the results to trimming, the demand elasticity, the capital shares, and the measure of capital.

## Software

Use **R** or **Python**, whichever you prefer, with the corresponding notebook kernel.

## Deliverables

- The notebook, run from top to bottom, with the requested tables and figures (labelled axes and units).
- A short written answer (3 to 5 lines) to each question, using numbers from your own results, and the number of observations behind each estimate.

Submit by email, with the subject line `Adv Macro Problem Set 2 [your name]`.

## Use of AI tools

If you use AI tools, state which models you used, for which questions, and for which kind of tasks. You must stay in the driver's seat:

1. understand each question at the economic, mathematical, and programming level;
2. understand the answers supplied, and write the intuitions and the answers to the high-level questions yourself.

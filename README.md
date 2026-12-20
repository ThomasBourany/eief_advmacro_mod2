# Advanced Macroeconomics - Part 2

## Fall 2026 - RoME and RED

This course studies macroeconomic frameworks with heterogeneous agents and market frictions. These models are central to the study of business cycles, inequality, shock transmission, and the design of fiscal and monetary policy.

| | |
|---|---|
| **Instructor** | [Thomas Bourany](https://thomasbourany.github.io/) |
| **Affiliation** | EIEF |
| **Email** | [thomas.bourany@eief.it](mailto:thomas.bourany@eief.it) |
| **Term** | Fall 2026 |
| **Programme** | RoME and RED |

To get to know you better, please fill [this survey](https://docs.google.com/forms/d/e/1FAIpQLSdjLK0sITIgqSm1rVTAFKzGOV15HE3dPRMG3QKmjwqLdx0IGg/viewform?usp=dialog) - so that we know your background and interests better. 

## Course schedule - 6 weeks - November 9 - December 16

**Mondays, Tuesdays, Wednesdays 11:00-12:30**

Exceptions:
- First 3 sessions November 9, 10, 11: on zoom (exceptional!)
- December 9: 14:45 instead of 11:00

**Exam:** January 15. 

| Week | Dates | Lectures |
|---|---|---|
| 1 | November 9–11 (on zoom) | Lecture 1: Business cycles and Business Cycle Accounting. Lecture 2: The New Keynesian model |
| 2 | November 16–18 | Lecture 2: The New Keynesian model (cont.) |
| 3 | November 23–25 | Lecture 2 (end). Lecture 3: Heterogeneous-agent models. Lecture 4: The dynamics of income and wealth inequality |
| 4 | November 30 – December 2 | Lecture 5: HANK models and monetary and fiscal policy |
| 5 | December 7–9 | Monday: Lecture 5 (end) and Homework 1. Tuesday: Lecture 6: Firm heterogeneity, facts and the Hopenhayn model. Wednesday (14:45): Quiz 5 and Lecture 6 (cont.) |
| 6 | December 14–16 | Lecture 7: Misallocation across firms. Lecture 8: Firms and macro trends: concentration, factor shares, and markups. Wednesday: Quiz 6 |

## Course goals

By the end of the course, students should be able to:

- work with an important class of business cycles and heterogeneous-agent macroeconomic models;
- solve these models numerically, calibrate/estimate them on real data, and use them in quantitative research
- engage critically with frontier macroeconomic research.

The course begins with business cycle facts and models: business cycle accounting and the New Keynesian model; introduces heterogeneous-agent models, their solution methods, and the dynamics of income and wealth inequality; combines the two in HANK (Heterogeneous-Agent New Keynesian) models to study monetary and fiscal policy; and ends with firm heterogeneity: firm dynamics, misallocation across firms, and the macro trends in concentration, factor shares, business dynamism, and markups.

## Readings and preparation

The slides are the primary course reference.

\* Required reading. Links point to the journal record when available, or otherwise to the official working-paper page.

- Lars Ljungqvist and Thomas Sargent, *Recursive Macroeconomic Theory* (latest edition).
- Nancy Stokey, Robert Lucas, and Edward Prescott, *Recursive Methods in Economic Dynamics* (1989).
- Marina Azzimonti, Per Krusell, Alisdair McKay, and Toshi Mukoyama, [*Macroeconomics: A Modern Dynamic Approach*](https://phdmacrobook.org/). We may use Chapters 10, 11, 21, and 22, with Chapters 6 and 9 as review. Students are expected to be familiar with Chapters 1-9.

Survey and review articles are strongly encouraged, especially for students preparing a master's thesis or considering PhD research.

## Assessment

| Component | Weight |
|---|---:|
| In-class participation | 10% |
| In-class quizzes | 15% |
| Problem sets and coding exercises | 15% |
| Research proposal or project | 10% |
| Referee report on a recent research article | 5% |
| Final exam | 45% |

### Coursework and submission

- **Participation.** Prepare the assigned readings and participate actively in class, including Wednesday assignment-review sessions.
- **Quizzes.** Short in-class quizzes cover lectures, previous homeworks, and required readings.
- **Problem sets and coding exercises.** Students may work alone or in pairs; pairs must identify both authors. Familiarity with a statistical package or programming language such as Matlab, Julia, or Python is expected. LLMs may be used as an aid, but students must remain responsible for the work and must not delegate the assignment to an AI tool. If you use AI tools, state which models you used, for which questions, and for which kind of tasks. You must stay in the driver's seat: understand each question at the economic, mathematical, and programming level, understand the answers supplied, and write the intuitions and answers to the high-level questions yourself.
- **Submission.** Email an individual copy of each problem set with the subject line `Adv Macro Problem Set [#] [your name]`. Late submissions receive a penalty. For a LaTeX-generated submission, include both the PDF and `.tex` source. Paper submissions may be handed in at the instructor's desk on the third floor of the EIEF main building.
- **Research project.** Develop an original idea that could inform a master's thesis or later research. It must set out a well-motivated question and include either an empirical strategy with the required data, a theoretical model and derivation, or a quantitative model to simulate, together with preliminary results.
- **Referee report.** Write a report on an article from a designated list. The report should explain the paper's main contribution and provide constructive criticism and suggestions. Choosing a paper related to the research project is encouraged.
- **Final exam.** The exam is individual and closed-book.

## Course outline


### Theme 1 - Weeks 1 to 3

#### Business cycles and the New Keynesian model

Slides: [Lectures_notes/Theme 1](Lectures_notes/Theme%201%20-%20Business%20Cycle%20%26%20NK%20model/)

**Lecture 1 - Business cycles and Business Cycle Accounting**

- A brief history of business cycle macro: from measurement and Keynes to the Lucas critique, Real Business Cycles, New Keynesian DSGE models, and business cycle accounting.
- Business cycle facts: trends and cycles; volatility, comovement, and persistence of output, consumption, investment, hours, and productivity in the US and in Europe (euro area country by country, labor adjustment in the Great Recession).
- The RBC model as a benchmark, and its fit to the data when fed with the measured Solow residual.
- Business Cycle Accounting: a prototype growth model with efficiency, labor, investment, and government-consumption wedges; equivalence results (input-financing frictions, sticky wages, financial frictions); measuring the wedges -- [Chari, Kehoe, McGrattan 2007](https://onlinelibrary.wiley.com/doi/abs/10.1111/j.1468-0262.2007.00768.x)
- Numerical methods: detrending, steady state, log-linearization, and solving the linear system.
- Results: the Great Depression, the postwar US (1948–2026), the Great Recession, and COVID-19.

**Lecture 2 - The New Keynesian model**

- From IS–LM and AS–AD to the three-equation New Keynesian model -- Galí (2015), Woodford (2003).
- Building the model: monopolistic competition, Calvo (and Rotemberg) pricing, the non-linear Phillips curve and price dispersion; log-linearization into the dynamic IS curve, the New Keynesian Phillips curve, and a Taylor rule.
- Transmission of monetary policy, technology, cost-push, and demand shocks.
- Determinacy of equilibria and the Taylor principle (interest-rate pegs, Clarida, Galí, and Gertler 2000).
- The aggregate demand externality: Blanchard and Kiyotaki (1987).
- Empirics of the building blocks: the Euler equation and the EIS (Hall; Hansen and Singleton; Campbell and Mankiw), price rigidity in micro data (Bils and Klenow 2004; Nakamura and Steinsson 2008), estimating the Phillips curve (Gagliardone, Gertler, Lenzu, and Tielens 2025), and non-linear Phillips curves.
- Evidence on monetary non-neutrality: VARs, narrative shocks (Romer and Romer), high-frequency identification (Gertler and Karadi 2015; Nakamura and Steinsson 2018), and natural experiments -- see Ramey (2016).
- Policy implications: divine coincidence, welfare loss, discretion vs. commitment, government-spending multipliers, Ricardian equivalence, and a preview of the forward guidance puzzle.


### Theme 2 - Week 3

#### Heterogeneous-agent models and the dynamics of inequality

Slides: [Lectures_notes/Theme 2](Lectures_notes/Theme%202%20-%20HA%20models%20%26%20Dynamics%20of%20Inequality/)

**Lecture 3 - Heterogeneous-agent models: the Bewley–Aiyagari–Huggett model**

- Why go beyond the representative agent: the standard incomplete-markets model (Bewley 1986; Huggett 1993; Aiyagari 1994).
- The household problem: recursive formulation, the endogenous gridpoint method, buffer-stock saving, and MPCs; the distribution and Young's lottery method; calibration and the trade-off between aggregate wealth and MPCs.
- Stationary equilibrium: closing the model à la Huggett or Aiyagari, the equilibrium interest rate, comparative statics, and efficiency.
- Deterministic transitions: MIT shocks and the sequence-space view.
- Aggregate shocks: Krusell and Smith (1998), Reiter (2009), MIT shocks as numerical derivatives (Boppart, Krusell, and Mitman 2018), and sequence-space Jacobians with the fake-news algorithm (Auclert, Bardóczy, Rognlie, and Straub 2021).
- Why the model is infinite-dimensional: recursive equilibrium with aggregate risk, the master equation, and what linear / certainty-equivalent methods miss.
- Appendix: the continuous-time approach (Achdou, Han, Lasry, Lions, and Moll 2022): HJB and Kolmogorov forward equations, finite differences, and transitions.

**Lecture 4 - The dynamics of income and wealth inequality: facts and theories**

- Key facts: income and wealth inequality in the long run, power laws, wealth concentration and heterogeneous portfolios, inequality in consumption, income, and wealth, and factor shares.
- Measurement debates: top income shares (Piketty, Saez, and Zucman vs. Auten and Splinter), the working rich, and top wealth (Saez and Zucman 2016; Smith, Zidar, and Zwick 2023; Kuhn, Schularick, and Steins 2020).
- Why Europe is more equal than the US: predistribution vs. redistribution (Blanchet, Chancel, and Gethin 2022). The rich save more.
- A tale of four tails (Gaillard, Hellwig, Wangner, and Werquin 2024).
- Theories of fat tails: why the Aiyagari model has a thin tail; random growth and power laws (Benhabib, Bisin, and Zhu 2011; Benhabib and Bisin 2018).
- The dynamics of inequality: slow transitions, type and scale dependence (Gabaix, Lasry, Lions, and Moll 2016).
- Quantitative model: the sources of US wealth inequality (Hubmer, Krusell, and Smith 2021) and Moll's discussion. Frontier: capital taxation with four tails, and indebted demand (Mian, Straub, and Sufi 2021).

**Homework 1, Part 1:** The standard incomplete markets model: stationary equilibrium, MPCs, matching the top tail of the wealth distribution with discount-factor and return heterogeneity, and MIT shocks to TFP in partial and general equilibrium.

Computational methods for heterogeneous-agent models with and without aggregate risk are covered more extensively in Sara Casella's course.

### Theme 3 - Weeks 4 and 5

#### HANK models and monetary and fiscal policy

Slides: [Lectures_notes/Theme 3](Lectures_notes/Theme%203%20-%20HANKs%20and%20monetary%20%26%20fiscal%20policies/)

**Lecture 5 - Heterogeneous-Agent New Keynesian (HANK) models**

- Why HANK? What RANK predicts vs. the data; evidence that MPCs are large, heterogeneous, and spread over time (Johnson, Parker, and Souleles 2006; Parker, Souleles, Johnson, and McClelland 2013; Fagereng, Holm, and Natvik 2021).
- A bridge: two-agent (TANK) models (Campbell and Mankiw 1989; Galí, López-Salido, and Vallés 2007; Bilbiie 2008, 2020): what they get right, and what they miss.
- The canonical HANK model with sticky wages: \* [Auclert (2025)](https://www.aeaweb.org/articles?id=10.1257/pandp.20251114). The intertemporal Keynesian cross, intertemporal MPCs, fiscal multipliers, and deficit-financed tax cuts in RA, TA, and HA economies (Auclert, Rognlie, and Straub 2024).
- Forward guidance and incomplete markets: the forward guidance puzzle (McKay, Nakamura, and Steinsson 2016), the "as if" representative-agent result of \* [Werning (2015)](https://www.nber.org/papers/w21448), and why HANK alone does not solve the puzzle.
- Monetary policy and redistribution: the five channels of Auclert (2019), including unhedged interest-rate exposure.
- Monetary policy according to HANK (Kaplan, Moll, and Violante 2018): a two-asset model, direct vs. indirect effects, and the role of the fiscal response.
- The intertemporal Keynesian cross for monetary policy: timing, a stock market, and a neutrality result.
- If time permits: cyclical income risk, maturity structure and nominal assets, and investment.

**Homework 1, Part 2:** Shocks in a HANK model solved with MIT shocks: a TFP shock (natural rate, natural-rate and real-rate rules), government-spending shocks (tax- vs. deficit-financed), and monetary-policy (interest-rate) shocks.

### Theme 4 - Weeks 5 and 6

#### Firm heterogeneity and frictions: firm dynamics, misallocation, and market power

Slides: [Lectures_notes/Theme 4](Lectures_notes/Theme%204%20-%20Firms%2C%20Misallocations%20%26%20Markups/)

**Lecture 6 - Firm heterogeneity: facts, entry–exit, and the Hopenhayn model**

- Why model heterogeneous firms? What productivity is (physical vs. revenue productivity) and how dispersed it is within narrow industries; a case study of Castro, Clementi, and Lee (2015).
- The firm size distribution: a very skewed distribution, Zipf's law, the role of firm age, stable employment shares by size class, and Gibrat's law and its failures. Entry, exit, and the fate of entry cohorts in US manufacturing (Dunne, Roberts, and Samuelson 1988).
- Reallocation and the life cycle: large gross job flows, job creation and destruction by size and age, exit rates that fall with size, the "up or out" dynamics of young firms, and plant life cycles across countries.
- Investment: the failure of the neoclassical investment model, lumpy plant-level investment and spikes (Doms and Dunne 1998), the dispersion of MRPK, responses to tax incentives (Zwick and Mahon 2017), and small vs. large firms over the cycle (Gertler and Gilchrist 1994; Crouzet and Mehrotra 2020).
- The Hopenhayn (1992) model: incumbents' static profits and exit decision, free vs. mechanical entry, the stationary distribution and equilibrium, and its numerical solution; the life cycle of a cohort, comparative statics in entry and fixed costs, and a demand shock. What the model gets right and wrong.
- Other models of selection: learning (Jovanovic 1982) and a Pareto tail of firm size (Luttmer 2007).
- Appendix: Hopenhayn in continuous time: optimal stopping, the HJB variational inequality, value matching and smooth pasting.

**Lecture 7 - Misallocation across firms: theory and measurement**

- What accounts for productivity differences across countries? Aggregation with productivity dispersion: firms equalize marginal products, and why curvature (decreasing returns or monopolistic competition) is needed; the static Hopenhayn economy and Hopenhayn vs. Melitz.
- Policy distortions: Restuccia and Rogerson (2008), uncorrelated vs. correlated distortions, and evidence of size-dependent distortions.
- A specific friction: firing costs, the inaction region, and their quantitative effects (Hopenhayn and Rogerson 1993).
- Measuring misallocation: direct vs. indirect approaches and their pitfalls.
- \* [Hsieh and Klenow (2009)](https://academic.oup.com/qje/article/124/4/1403/1917179): output and capital wedges, TFPQ vs. TFPR, from firms to industry TFP, the gains from equalizing TFPR within industries in China and India, efficient vs. actual size distributions, and robustness and critiques (measurement error, adjustment costs).
- An application: the Italian productivity puzzle and misallocation within groups of firms (Calligaris, Del Gatto, Hassan, Ottaviano, and Schivardi 2018).
- Frontier: financial frictions and misallocation (Midrigan and Xu 2014), and misallocation in general equilibrium with production networks, \* [Baqaee and Farhi (2020)](https://academic.oup.com/qje/article/135/1/105/5573281).

**Lecture 8 - Firms and macro trends: empirical facts and markups**

- Concentration: a century of rising concentration (Kwon, Ma, and Zimmermann 2024); within industries, sales vs. employment (Autor, Dorn, Katz, Patterson, and Van Reenen 2020); around the world (Ma, Zhang, and Zimmermann; Covarrubias, Gutiérrez, and Philippon 2019); the right tail of the firm size distribution.
- Labor and profit shares: the global decline of the labor share (Karabarbounis and Neiman 2014) and its timing across countries; the typical plant has a rising labor share and reallocation to low-labor-share firms drives the decline (Kehrig and Vincent; Autor et al. 2020); the rising profit share and pure profits (Barkai 2020); concentration and the labor share.
- Markups: rising average markups, reallocation, and overhead costs, \* [De Loecker, Eeckhout, and Unger (2020)](https://academic.oup.com/qje/article/135/2/561/5714769); sales vs. cost weights. Estimation with the production approach and the output elasticity. The debate: "unpleasant markup arithmetic" (Bond, Hashemi, Kaplan, and Zoch 2021), sample choice (Benkard, Miller, and Yurukoglu 2025), and the authors' reply.
- Productivity and investment: rising dispersion of productivity and of TFPR (Decker, Haltiwanger, Jarmin, and Miranda 2020), investment that is low relative to profits and Tobin's Q (Gutiérrez and Philippon), corporations as net savers (Chen, Karabarbounis, and Neiman 2017), and the slowdown of TFP growth.
- Business dynamism: declining entry, a falling share of young firms, slower job reallocation, a lower dispersion of firm growth, less responsive firms and more persistent leaders, and more concentrated patenting (Akcigit and Ates).
- Capital intensity: cheaper capital, rising dispersion of capital intensity, and capital-intensive firms that are larger and have lower labor shares.
- How costly are markups? \* [Edmond, Midrigan, and Xu (2023)](https://www.journals.uchicago.edu/doi/10.1086/722986): endogenous markups with Kimball demand or oligopoly with nested CES, \* [Atkeson and Burstein (2008)](https://www.aeaweb.org/articles?id=10.1257/aer.98.5.1998); the aggregate markup as a uniform wedge, markup dispersion as misallocation, and inefficient entry; quantification and the welfare costs of markups.

**Homework 2:** Firm productivity, firm dynamics, and misallocation with firm-level data on US listed firms (Compustat). Part 1: build the panel (sample selection, perpetual-inventory capital stock, deflators), estimate firm-level TFP with firm and time fixed effects, its persistence, and its correlation with hiring and investment; then revisit the facts seen in class: the firm size distribution and its power-law tail, Gibrat's law, job reallocation over time, and (optional) lumpy investment. Part 2: apply Hsieh and Klenow (2009) to manufacturing firms: TFPQ, TFPR, and output and capital wedges; whether productive firms are more distorted; the gains from reallocating inputs within industries and their evolution since 1987; which firms and industries drive them; and robustness to trimming, the demand elasticity, capital shares, and the measure of capital.

Models and empirics of firm dynamics are covered more extensively in Bernardo Ribeiro's course.

## Course materials

Lecture slides, readings, homework, and other course materials will be made available in this repository during the semester: slides in [Lectures_notes](Lectures_notes/) (one folder per theme), exercises in [Practice_sessions_Exercises](Practice_sessions_Exercises/), and one folder per homework.

## Deadlines

Unless otherwise noted, deadlines are in Rome time. Research-project tasks are due before the Monday lecture of the indicated week. The In-class quizzes are at the beginning of the Wednesday class. 

| Due | Item | What to submit or complete |
|---|---|---|
| **Week 0 — September 14** | | |
| Monday, September 14, 10:00 am | [Homework 0: Onboarding](Homework_0/) | Complete the ungraded review assignment before the morning class. |
| **Week 1 — November 9** | | |
| Monday, November 9, 10:00 am | [Research project — Task 1](Research_project/) | Read at least two research-advice guides, identify a field and topics, select 3–5 close reference papers in a shared document, and read their introductions carefully. |
| Wednesday, November 11 | In class Quiz 1 | Material from the Homework 0, and the lectures from the week 1 |
| **Week 2 — November 16** | | |
| Monday, November 16, 10:00 am | [Research project — Task 2](Research_project/) | For each selected paper, write a concise P→R→A: positioning statement, research question, and answer.|
| Wednesday, November 18 | In class Quiz 2 | Material from the lectures from the week 1 and 2 |
| **Week 3 — November 23** | | |
| Monday, November 23, 10:00 am | [Research project — Task 3](Research_project/) | Write the ideal P→R→A for your own project and a brief (about half-page) outline of the methodology you would use to answer the question. |
| Wednesday, November 25 | In class Quiz 3 | Material from the lectures from the week 2 and 3. |
| **Week 4 — November 30** | | |
| Monday, November 30, 10:00 am | [Research project — Task 4](Research_project/) | Refine the P→R→A and methodological outline after further reading and advisor discussions, developing a 2–3 page proposal. |
| Wednesday, December 2 | In class Quiz 4 | Material from the lectures from the week 3 and 4. |
| **Week 5 — December 7** | | |
| Tuesday, December 8, 8:00 pm | [Homework 1, Part 1: Heterogeneous-agent models](Homework_1_HA+HANK/) | Submit Part 1: the standard incomplete markets model, the tail of the wealth distribution, and MIT shocks. Try to do it before the weekend. |
| Wednesday, December 9, 14:45 | In class Quiz 5 | Material from the lectures from the week 4 and 5, plus 4–5 general questions on Homework 1 (counted in the Homework 1 grade), including the main experiments of Part 2: TFP, government-spending, and interest-rate shocks. |
| Thursday, December 10, 8:00 pm | [Homework 1, Part 2: HANK models](Homework_1_HA+HANK/) | Submit Part 2: transitions of a HANK model after TFP, government-spending, and monetary-policy shocks. |
| **Week 6 — December 14** | | |
| Monday, December 14 | [Research project — Task 5](Research_project/) | Review a colleague’s P→R→A and methodology outline, then submit constructive feedback in a 1–2 page referee-style report. |
| Wednesday, December 16 | In class Quiz 6 | Material from the lectures from the week 5 and 6: Lectures 6–8 (firm dynamics, misallocation, macro trends and markups). |
| **Week 7 — December 21** | | |
| Monday, December 21 | [Research project — Task 6](Research_project/) | Use advisor discussions, further reading, and peer feedback to revise and expand the proposal to about 4–5 pages. |
| Tuesday, December 22, 8:00 pm | [Homework 2: Heterogeneous firms](Homework_2_HetFirms/) | Submit the Compustat assignment: Part 1, firm-level TFP and facts on firm dynamics; Part 2, Hsieh–Klenow wedges and the gains from reallocation. |
| **After the course — January** | | |
| Wednesday, January 6, 2027, 8:00 pm | [Referee report](Referee_report/) | Submit a 3–4 page referee report on a paper from the designated list, with a summary/analysis of its contribution and constructive comments. |
| January 15, 2027 | Final Exam | Full content of the class (Lectures 1–8) and the homeworks. |
| 1–2 weeks after the final exam (date TBA) | [Research project — final expansion](Research_project/) | Incorporate additional feedback and literature, expanding the proposal into a 5–10 page research-project document. |

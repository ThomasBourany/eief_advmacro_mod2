# Homework 1 -- Heterogeneous-agent and HANK models: inequality, transition dynamics, and fiscal and monetary policy

This homework draws on several articles covered in class. The goal is to simulate heterogeneous-agent models, without and with nominal rigidities, solve their stationary equilibrium and their transitions after MIT shocks, and understand the implications for fiscal and monetary policy.

Each part is a Python notebook with blanks to fill in. Your code is tested in the cells labelled **Check**. The equations of both parts are in the model notes, [`HW1_model_notes/HW1_model.pdf`](HW1_model_notes/HW1_model.pdf).

## Part 1 -- The standard incomplete markets model

*Due* **Tuesday, December 8** (8:00 pm). Try to do it before the weekend.

Notebook: [`HW1_Part1_SIM/HW1_Part1_SIM.ipynb`](HW1_Part1_SIM/HW1_Part1_SIM.ipynb)

- Solve the stationary equilibrium of the standard incomplete markets model: policy functions with the endogenous gridpoint method, and the stationary distribution with Young's lottery method.
- Calibrate the model: with a single discount factor, it cannot match both aggregate wealth and the average MPC; add discount-factor heterogeneity, then heterogeneous returns to match the tail of the wealth distribution (SCF 2019).
- Solve transitions after MIT shocks to TFP: in partial equilibrium (intertemporal MPCs, an interest-rate shock) and in general equilibrium (residual function, Jacobian, Newton's method).

## Part 2 -- Shocks in a HANK model

*Due* **Thursday, December 10** (8:00 pm).

Notebook: [`HW1_Part2_HANK/HW1_Part2_HANK.ipynb`](HW1_Part2_HANK/HW1_Part2_HANK.ipynb)

Part 2 embeds the household block of Part 1 in a HANK model with sticky wages, government debt, and a central bank setting the real rate. You solve its transitions after three shocks:

1. **TFP shock**: the natural allocation and the natural rate, a natural-rate rule vs. a real-rate rule, and the slope of the wage Phillips curve.
2. **Government-spending shock**: tax- vs. deficit-financed spending and the intertemporal Keynesian cross.
3. **Monetary-policy (interest-rate) shock**: stable debt vs. deficit financing, forward guidance, and inflation.

## Software

Use `numpy`, `scipy`, and `matplotlib`; `numba` is optional. Part 1 also uses the Rouwenhorst discretization of the [sequence-space Jacobian toolkit](https://github.com/shade-econ/sequence-jacobian): `pip install sequence-jacobian numba`.

## Deliverables

For each part, following the list at the end of each notebook:

- the notebook, completed and run from top to bottom, with all **Check** cells passing;
- short written answers (3 to 5 lines each) to the listed questions;
- the requested figures.

Submit by email, with the subject line `Adv Macro Problem Set 1 [your name]`.

The quiz of **Wednesday, December 9** includes 4 or 5 general questions on this homework, which count toward its grade, including on the main experiments of Part 2 (TFP, government-spending, and interest-rate shocks).

## Use of AI tools

Each task can be done by hand, and the notebooks give many hints. If you use AI tools, state which models you used, for which questions, and for which kind of tasks. You must stay in the driver's seat:

1. understand each question at the economic, mathematical, and programming level;
2. understand the answers supplied, and write the intuitions and the answers to the high-level questions yourself.

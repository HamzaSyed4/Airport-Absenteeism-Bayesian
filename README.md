# Bayesian Modeling of Screening Officer Absenteeism in Airport Operations

**A Bayesian Poisson regression that estimates how weekends, winter, temperature, and shift relate to screening officer absenteeism, with full uncertainty on every effect.**

Solo project for Georgia Tech ISYE 6420 (Bayesian Statistics), April 2026.

![Posterior distributions of model parameters with 94% HDI](assets/posterior_distributions.png)

## Problem

Airport screening depends on having enough officers on duty. Sick calls and last-minute no-shows can close lanes and increase passenger wait times. The goal is to model how operational factors influence the number of absent officers and to quantify the uncertainty in those effects.

## Data

**The data is simulated (synthetic), not real airport data.** Because real staffing data is sensitive, a synthetic dataset of 365 daily observations (one year) was generated. The absent officer count was drawn from a Poisson distribution whose mean depends on weekend, winter, temperature, and shift, assuming higher absenteeism in winter and on weekends and a negative relationship with temperature. Variables: day of week, month, shift (0, 1, 2), simulated daily temperature, weekend flag, winter flag, and absent officers.

## Method

- Likelihood: absent officers on day i ~ Poisson(lambda_i)
- Log link: log(lambda_i) = beta0 + beta1 * weekend + beta2 * winter + beta3 * temperature + beta4 * shift
- Priors: each beta ~ Normal(0, 10)
- Fitted in PyMC with NUTS: 2 chains, 1,000 tuning steps and 1,000 posterior draws per chain. Diagnostics and plots use ArviZ.

## Key results

| Parameter | Posterior mean | Interpretation |
| --- | --- | --- |
| beta0 (Intercept) | 1.502 | Baseline log absenteeism |
| beta1 (Weekend) | 0.297 | About 35% higher absenteeism on weekends |
| beta2 (Winter) | 0.439 | About 55% higher absenteeism in winter |
| beta3 (Temperature) | -0.018 | About 1.8% lower absenteeism per degree increase |
| beta4 (Shift) | 0.089 | About 9% increase per shift level |

All parameters had R-hat of 1.0, and the report states that no divergent transitions were observed. Because the data is simulated, these effects reflect the assumptions built into the data generation, not measured airport behavior.

![Trace plots for model parameters](assets/trace_plots.png)

## Limitations

- Synthetic data, so results are a proof of concept.
- The Poisson model assumes the mean equals the variance; a Negative Binomial model could handle overdispersion.
- Few predictors (no flight volume, passenger demand, or staffing policies), and shift is coded as a number.
- No time dependence such as trends or autocorrelation.

## Tech stack

Python, PyMC, ArviZ, NumPy, pandas, Matplotlib, Jupyter

## How to run

```bash
pip install -r requirements.txt
jupyter notebook notebooks/bayesian_absenteeism.ipynb
```

Run the single code cell. It generates the synthetic data, fits the model, prints the posterior summary, and draws the trace and posterior plots. Sampling took about 53 minutes on the original Windows laptop (no C compiler for PyTensor), so it can be slow without a compiler.

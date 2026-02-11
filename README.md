# 📊 Bayesian A/B Testing of Teaching Methods (R + Stan)

---

## 🚀 Project Summary

Implemented a full Bayesian A/B analysis to compare two teaching methods and quantify improvement in student pass rates.

Modeled exam outcomes using **Beta-Binomial conjugate analysis** and extended to full Bayesian inference using **Stan (NUTS MCMC)** to estimate posterior distributions and uncertainty in performance differences.

---

## 💡 Business Framing

Instead of traditional hypothesis testing, this project answers:

> **What is the probability that the new teaching method truly improves pass rates?**

By quantifying uncertainty directly, the analysis provides probabilistic decision support rather than binary rejection outcomes.

---

## 🧠 Technical Highlights

- Bayesian modeling with conjugate **Beta priors**
- Analytical posterior updates in **Base R**
- Monte Carlo posterior predictive simulation
- Full Bayesian inference using **Stan (rstan)**
- MCMC sampling via **No-U-Turn Sampler (NUTS)**
- Credible intervals and probabilistic effect estimation
- Posterior probability computation

---

## 📦 Data

| Method | Students Passed | Total Students |
|--------|-----------------|---------------|
| A      | 169             | 296           |
| B      | 247             | 380           |

Prior knowledge incorporated using historical data (130/200 previous passes).

---

## 📈 Key Findings

- Posterior mean pass rate (Method A): ~60%
- Posterior mean pass rate (Method B): ~65%
- ~92% posterior probability that Method B outperforms Method A
- Improvement exists but is moderate in magnitude

---

## 🛠️ Tech Stack

- R
- rstan
- Bayesian inference
- Monte Carlo simulation
- MCMC diagnostics

---

## 🎯 Skills Demonstrated

- Statistical modeling & probabilistic reasoning
- Bayesian A/B testing
- Applied MCMC implementation
- Data-driven decision modeling
- Translating statistical results into business insight

---

## 📌 Why This Matters

This project demonstrates the ability to:

- Move beyond classical p-values
- Build interpretable probabilistic models
- Implement production-grade Bayesian inference tools (Stan)
- Quantify uncertainty rigorously for real-world decision-making

# Hi, I'm Xiyao Ma — Melody

Statistics undergraduate at the **National University of Singapore (NUS)**, with a second major in Economics; exchange student at **Cornell University** in Fall 2025.

I apply statistics across fields: genetic epidemiology (a GWAS of four oral diseases), equity markets (pairs trading, stock forecasting, and option pricing), credit and bonds (internships at GIC and Bank of China), and the PC industry (an internship at Lenovo). Two lessons keep coming back: a more complex model is worth using when a fair comparison shows that it helps, and how far a result generalizes depends on the data behind it.

📧 [maxiyao@u.nus.edu](mailto:maxiyao@u.nus.edu) · 💼 [LinkedIn](https://www.linkedin.com/in/maxiyao/)

## Publications

- **Ma X**, Zheng X. Multivariate GWAS reveals shared genetic basis of common oral diseases. *Frontiers in Genetics*. 2026;17:1807175. [doi:10.3389/fgene.2026.1807175](https://doi.org/10.3389/fgene.2026.1807175)
- **Ma X**, Yang C. An adaptive multi-scale Transformer for green-energy stock return forecasting: A controlled evaluation of static scale aggregation and sample-dependent routing. *Computers*. 2026;15(11):845. [doi:10.3390/computers15110845](https://doi.org/10.3390/computers15110845) · [code](https://github.com/melodymaxiyao/green-energy-adaptive-transformer)

## Featured Projects

### Multivariate GWAS of Common Oral Diseases — Research collaboration with a dental researcher (May 2025 – May 2026)

Do four seemingly distinct oral diseases share genetic risk factors?

- **Publication:** first-author paper in *Frontiers in Genetics* (2026). [doi:10.3389/fgene.2026.1807175](https://doi.org/10.3389/fgene.2026.1807175)
- **Data:** FinnGen GWAS summary statistics for four oral diseases.
- **Methods:** genetic-correlation analysis and Genomic Structural Equation Modeling to construct a latent genetic disease factor; multivariate GWAS; Bayesian fine-mapping; gene-level and transcriptome-wide association analyses with MAGMA and cTWAS. I restructured the data and checked each method's assumptions where published scripts expected different formats or conditions.
- **Findings:** 104 genome-wide significant SNPs across 96 loci; fine-mapping prioritized 53 high-confidence variants (PIP > 0.8), giving laboratory researchers a shortlist for experimental follow-up; candidate genes include CPSF1 and SLC20A2.
- **Generalizability:** the data come mainly from people of European ancestry. In response to peer review, we documented the ancestry composition of the reference data, discussed how Finland's founder population can sharpen fine-mapping yet limit generalization, and proposed replication in cohorts of diverse ancestry.

### [Adaptive Pairs Trading via Reinforcement Learning](https://github.com/melodymaxiyao/rl-pairs-trading-thesis) — Honours thesis

Statistical arbitrage modeled as a Markov decision process and learned with tabular Q-learning on stock pairs and factor-hedged residuals, in a Python walk-forward backtest on 834 reconstructed S&P 500 stocks. Double Q-learning with a pessimistic entry rule curbed overvalued entries, traded less as costs rose, and beat the Avellaneda–Lee rule by 7.3 bps/yr. Every result is judged against matched null benchmarks; an apparent one-month mean reversion turned out to be an artifact of rolling-mean subtraction.

### [Monte Carlo Option Pricing & Variance Reduction](https://github.com/melodymaxiyao/monte-carlo-option-pricing) — Undergraduate research, NUS Mathematics

Built in my Undergraduate Research Opportunities Programme project (Jan–Apr 2025, Prof. Ren Weiqing) and since extended into a tested Python toolkit for European and path-dependent options (Asian, barrier, lookback, binary) and Value-at-Risk. Every estimator reports a standard error and is checked against closed-form prices; antithetic sampling and control variates are compared on equal footing.

### [Differential Equations in Credit Risk](https://github.com/melodymaxiyao/credit-risk-differential-equations) — Self-directed project

Survival under a default intensity, credit-rating migration through the Kolmogorov forward equation, and Vasicek/CIR bond prices through Riccati equations. Euler, Heun, and RK4 solvers are checked against closed forms; their observed orders of accuracy match theory.

### [Adaptive Multi-Scale Transformer for Green-Energy Stock Returns](https://github.com/melodymaxiyao/green-energy-adaptive-transformer) — First-author paper

A PathFormer-style multi-scale Transformer in PyTorch on 43,571 stock–date samples from 17 green-energy stocks (2016–2026), forecasting 5-, 10- and 20-day returns. Controlled comparisons of static vs. sample-dependent routing over five seeds, with a joint seed-and-date block bootstrap and Holm correction. Published in *Computers* (2026).

### [NUS Datathon 2025 — Financial Advisor Matching & Ranking](https://github.com/melodymaxiyao/nus-datathon-2025-advisor-matching) — 3rd Place, Advanced Category

A multi-stage recommendation framework combining MCA, Gaussian Mixture Models, Random Forest classification, and XGBoost ranking to match clients with financial advisors.

## Tools

Python (PyTorch, pandas, NumPy, XGBoost, Matplotlib) · R · SAS · SQL · Stata · Git/GitHub · Excel/VBA

## About me

My hometown is Beijing, China. I chose the English name Melody because singing has been part of my life since childhood: I joined my school choir in preschool and have kept singing in choirs at university.

# Track QR — Quant Research & Strategies (~14 weeks core, ~36 weeks with advanced/expert)

> Directory: `quant/` · Back to [master roadmap](../ROADMAP.md)

Goal: the finance and statistics that give the engineering a purpose — understand microstructure, build and evaluate signals, and turn them into strategies with proper risk control.

**Prerequisites:** DP-5 for data; BT-1 early, BT-4+ for microstructure strategies.

**Levels:** Core → Advanced → Expert. Core (QR-1..QR-3, QR-6) builds research literacy; Advanced (QR-4, QR-5, QR-7..QR-12) adds strategy families and derivatives; Expert (QR-13..QR-17) is stochastic control, point processes, capacity, and research governance.

## Target metrics (minimum evidence standards)

| Standard | Requirement before a strategy is called "promising" |
|---|---|
| Out-of-sample length | ≥ 6 months of OOS data (intraday) or ≥ 3 years (daily), never touched during design |
| Statistical significance | Deflated Sharpe Ratio ≥ 0.95 given the recorded number of trials |
| Overfitting | PBO < 0.3 on the parameter grid |
| Signal quality | OOS rank IC t-stat ≥ 3 (intraday signals); IC decay curve documented |
| Costs | Net of fees, spread, impact (BT-9), funding (BT-11); break-even cost reported |
| Robustness | Positive in ≥ 2 of 3 regimes (QR-12) and survives BT-14 stress scenarios |
| Capacity | Capacity estimate (QR-15) ≥ intended capital ×3 |
| Reproducibility | Ledger entry (QR-17) with manifest (BT-15) |
| Paper trading | ≥ 4 weeks paper with live-vs-backtest attribution (BT-16) |

---

## QR-1 — Market microstructure [Core] (~2 weeks)

**Concepts**
- Spread components: order processing, inventory, adverse selection
- Order-flow imbalance (OFI), queue imbalance, microprice, VPIN
- Kyle (informed trading), Glosten–Milgrom (bid-ask from adverse selection)
- Stylized facts: fat tails, volatility clustering, intraday U-shape, long memory of order signs

**Build**
- [ ] Notebook computing spread, depth, OFI, queue imbalance, microprice on your L2 data
- [ ] Regress short-horizon mid changes on OFI; reproduce the linear relation
- [ ] Stylized-facts report per symbol (reused by BT-13 calibration)

**Verify**
- [ ] OFI regression R² in the range reported in literature for liquid instruments (document yours)
- [ ] Microprice predicts next mid better than mid (lower MSE) out-of-sample

**Stretch:** Roll spread estimator and effective/realized spread decomposition.

**Read:** Harris "Trading and Exchanges"; Bouchaud, Bonart, Donier, Gould "Trades, Quotes and Prices"; Cont, Kukanov, Stoikov "The Price Impact of Order Book Events"; Stoikov "The Micro-Price"; Kyle "Continuous Auctions and Insider Trading"; Glosten & Milgrom (1985).

**Exit criteria:** microstructure feature set implemented and validated on your own data.

## QR-2 — Statistics toolkit [Core] (~2 weeks)

**Concepts**
- Log vs simple returns, annualization, heavy tails
- Volatility estimators: realized, Parkinson, Garman–Klass, Yang–Zhang; GARCH(1,1)
- Stationarity (ADF, KPSS), autocorrelation, cointegration (Engle–Granger, Johansen)
- Bootstrap, multiple testing, false discovery rate

**Build**
- [ ] `quant.stats` module: return transforms, vol estimators, GARCH fit, stationarity tests
- [ ] Block bootstrap for dependent data
- [ ] Multiple-testing correction utilities (Bonferroni, Holm, Benjamini–Hochberg)

**Verify**
- [ ] Unit tests against statsmodels/arch on reference data
- [ ] Simulation tests: estimators recover known parameters from synthetic GARCH data

**Stretch:** realized kernels / microstructure-noise-robust volatility.

**Read:** Tsay "Analysis of Financial Time Series"; Harvey, Liu, Zhu "…and the Cross-Section of Expected Returns".

**Exit criteria:** tested statistical library used by every later milestone.

## QR-3 — Alpha research workflow [Core] (~2 weeks)

**Concepts**
- IC / rank IC, IC decay, turnover, breadth; fundamental law of active management
- Momentum vs mean reversion across horizons

**Build**
- [ ] Signal evaluation harness: IC by horizon, decay curve, quantile returns, turnover, cost-adjusted IC
- [ ] Signals: short-horizon reversal, momentum at several horizons, OFI/microprice signals
- [ ] Research notebook template (hypothesis → data → result → verdict)
- [ ] Results ledger entry for every signal tried — a simple table at first, formalised by BT-15 (storage, manifests) and QR-17 (governance)

**Verify**
- [ ] Harness flags a random signal as insignificant across 1000 random seeds
- [ ] Each signal has OOS IC reported separately from in-sample

**Stretch:** conditional IC (by volatility, time of day, spread regime).

**Read:** Grinold & Kahn "Active Portfolio Management"; Kakushadze "101 Formulaic Alphas".

**Exit criteria:** any new signal gets a standardized evaluation in minutes.

## QR-4 — Market making [Advanced] (~2 weeks)

**Concepts**
- Avellaneda–Stoikov: reservation price, optimal spread, inventory risk aversion
- Adverse selection; toxicity-aware quoting

**Build**
- [ ] Avellaneda–Stoikov quoter with inventory skew and limits
- [ ] Volatility- and toxicity-dependent spread widening (OFI, VPIN)
- [ ] Parameter calibration: order arrival intensity λ(δ) = A·e^(−kδ) estimated from data
- [ ] Backtest on BT-4/BT-8 with latency and queue models

**Verify**
- [ ] Markouts by fill: passive fills at 1 s/5 s markout positive after fees
- [ ] Inventory stays within limits; PnL decomposed into spread capture vs inventory

**Stretch:** multi-level quoting (ladder) with size per level.

**Read:** Avellaneda & Stoikov "High-frequency trading in a limit order book" (2008); Cartea, Jaimungal, Penalva "Algorithmic and High-Frequency Trading" ch. 10.

**Exit criteria:** calibrated market maker evaluated with realistic fills and markouts.

## QR-5 — Statistical arbitrage [Advanced] (~2 weeks)

**Concepts**
- Cointegration, spread mean reversion, Ornstein–Uhlenbeck half-life
- Dynamic hedge ratios; cross-venue and spot–perp basis

**Build**
- [ ] Pair selection: distance method, cointegration screening with multiple-testing control
- [ ] OU fit (half-life, equilibrium), z-score entry/exit
- [ ] Kalman-filter hedge ratio
- [ ] Basket / eigenportfolio version (PCA residuals)

**Verify**
- [ ] Pair selection done on formation window only; trading window strictly OOS
- [ ] Results under BT-9 costs and BT-6 robustness

**Stretch:** optimal entry/exit thresholds for OU (analytic vs simulation).

**Read:** Gatev, Goetzmann, Rouwenhorst "Pairs Trading: Performance of a Relative-Value Arbitrage Rule"; Avellaneda & Lee "Statistical Arbitrage in the US Equities Market"; Chan "Algorithmic Trading".

**Exit criteria:** stat-arb strategy passing the minimum evidence standards or a documented rejection.

## QR-6 — Portfolio & risk [Core] (~2 weeks)

**Concepts**
- Position sizing, volatility targeting, fractional Kelly
- Mean-variance, risk parity, hierarchical risk parity; covariance shrinkage
- VaR / Expected Shortfall (historical, parametric, Monte Carlo); stress testing

**Build**
- [ ] Covariance estimators: sample, EWMA, Ledoit–Wolf shrinkage
- [ ] Optimizers (cvxpy): mean-variance with constraints, risk parity, HRP
- [ ] Risk engine: VaR/ES, marginal and component risk, scenario PnL
- [ ] PnL and risk attribution by strategy and asset

**Verify**
- [ ] VaR backtest: Kupiec exceedance test passes at 99%
- [ ] Shrunk covariance gives lower OOS portfolio variance than sample covariance

**Stretch:** robust optimization with uncertainty sets on expected returns.

**Read:** Ledoit & Wolf "Honey, I Shrunk the Sample Covariance Matrix"; López de Prado "Building Diversified Portfolios that Outperform Out of Sample"; Thorp "The Kelly Criterion in Blackjack, Sports Betting and the Stock Market"; Jorion "Value at Risk".

**Exit criteria:** risk engine feeding BT-12 and GW-4 limits.

## QR-7 — Execution algorithms [Advanced] (~2 weeks)

**Concepts**
- Implementation shortfall; trade-off between impact and timing risk
- Schedule-based vs adaptive execution

**Build**
- [ ] TWAP, VWAP (with intraday volume curve from data), POV
- [ ] Almgren–Chriss optimal trajectory with risk-aversion parameter
- [ ] Adaptive version reacting to spread/OFI
- [ ] Evaluate in BT with impact model (BT-9)

**Verify**
- [ ] Efficient frontier (expected cost vs variance) reproduced in simulation
- [ ] VWAP slippage vs market VWAP measured on historical days

**Stretch:** limit-order placement within the schedule (passive/aggressive mix).

**Read:** Almgren & Chriss "Optimal Execution of Portfolio Transactions" (2000); Bertsimas & Lo "Optimal Control of Execution Costs"; Cartea, Jaimungal, Penalva ch. 6–8.

**Exit criteria:** execution algos with measured shortfall vs benchmarks.

## QR-8 — Stochastic calculus & derivatives pricing [Advanced] (~2 weeks)

**Concepts**
- Brownian motion, Itô's lemma, geometric Brownian motion
- Risk-neutral pricing, martingales, Black–Scholes PDE
- Monte Carlo, finite differences, binomial trees

**Build**
- [ ] Black–Scholes closed form + Greeks (analytic), tested against finite-difference Greeks
- [ ] Monte Carlo pricer with variance reduction (antithetic, control variates) — CPU, then GPU-5
- [ ] Binomial tree for American options
- [ ] Crank–Nicolson PDE solver

**Verify**
- [ ] All pricers agree within tolerance on European options; MC error shrinks as 1/√N
- [ ] Put-call parity holds to machine precision for analytic prices

**Stretch:** Heston model via characteristic function (Carr–Madan FFT).

**Read:** Shreve "Stochastic Calculus for Finance I & II"; Hull "Options, Futures, and Other Derivatives"; Glasserman "Monte Carlo Methods in Financial Engineering".

**Exit criteria:** pricing library with cross-validated methods, used by QR-9 and GPU-5.

## QR-9 — Options & volatility surfaces [Advanced] (~3 weeks)

**Concepts**
- Implied volatility, smile/skew, term structure; arbitrage-free surfaces
- Greeks risk management, delta hedging and gamma PnL
- Variance risk premium

**Build**
- [ ] IV solver (Newton + Brent fallback), robust to deep ITM/OTM
- [ ] Surface ingestion from crypto options data (e.g. Deribit) via DP
- [ ] SVI fit per expiry with no-arbitrage checks (butterfly, calendar)
- [ ] SABR fit; compare fit quality and stability
- [ ] Delta-hedging simulator: realized vs implied vol PnL

**Verify**
- [ ] Fitted surfaces pass static-arbitrage checks
- [ ] Hedging PnL ≈ ½·Γ·S²·(σ²_realized − σ²_implied) on simulated paths

**Stretch:** volatility-trading strategy (e.g. short variance with tail hedges) under minimum evidence standards.

**Read:** Gatheral "The Volatility Surface"; Gatheral & Jacquier "Arbitrage-Free SVI Volatility Surfaces"; Hagan et al. "Managing Smile Risk"; Natenberg "Option Volatility and Pricing"; Sinclair "Volatility Trading".

**Exit criteria:** daily arbitrage-free surfaces and a hedging simulator.

## QR-10 — Crypto perpetuals, funding & basis [Advanced] (~2 weeks)

**Concepts**
- Perpetual swap mechanics, funding rate formula, mark vs index price
- Cash-and-carry basis, funding arbitrage, liquidation dynamics

**Build**
- [ ] Funding-rate dataset and predictor (premium index, OI, positioning)
- [ ] Spot–perp basis strategy with margin and funding (BT-10/BT-11)
- [ ] Cross-exchange funding differential monitor

**Verify**
- [ ] Strategy PnL decomposed into funding, basis convergence, fees, and liquidation risk
- [ ] Stress: funding spike and exchange-outage scenarios (BT-14)

**Stretch:** liquidation-cascade detection signal from OI and price moves.

**Read:** Exchange perpetual contract specifications (record version); He, Manela, Ross, von Wachter "Fundamentals of Perpetual Futures".

**Exit criteria:** basis/funding strategy evaluated with full margin modelling.

## QR-11 — Factor & risk models [Advanced] (~2 weeks)

**Concepts**
- Fama–French factors; statistical (PCA) vs fundamental (Barra-style) risk models
- Factor exposure, specific risk, factor-neutral portfolios

**Build**
- [ ] PCA risk model on crypto (or equity) returns with rolling estimation
- [ ] Barra-style cross-sectional regression with style factors (momentum, size, volatility, liquidity)
- [ ] Factor exposure report and neutralization in the optimizer (QR-6, BT-12)

**Verify**
- [ ] Risk model bias statistic ≈ 1 OOS
- [ ] Neutralized alpha retains most IC while factor exposure drops

**Stretch:** crowding indicators from factor return correlations.

**Read:** Fama & French "Common Risk Factors in the Returns on Stocks and Bonds"; Grinold & Kahn "Active Portfolio Management"; Connor & Korajczyk "Risk and Return in an Equilibrium APT".

**Exit criteria:** risk model used by the portfolio optimizer.

## QR-12 — Regime detection [Advanced] (~2 weeks)

**Concepts**
- Hidden Markov models, Markov-switching regressions, change-point detection
- Regime-conditional strategy evaluation

**Build**
- [ ] Gaussian HMM on returns/vol/spread features (fit with EM; filtered probabilities only)
- [ ] Change-point detection (CUSUM, Bayesian online change-point)
- [ ] Regime labels exported as features to DP-8 and ML

**Verify**
- [ ] Regimes computed with filtered (not smoothed) probabilities — leakage test
- [ ] Every strategy report includes per-regime performance

**Stretch:** regime-dependent parameter switching evaluated walk-forward.

**Read:** Hamilton "A New Approach to the Economic Analysis of Nonstationary Time Series and the Business Cycle" (1989); Ang & Timmermann "Regime Changes and Financial Markets"; Adams & MacKay "Bayesian Online Changepoint Detection".

**Exit criteria:** leakage-free regime features in production use.

## QR-13 — Optimal control market making [Expert] (~3 weeks)

**Concepts**
- Hamilton–Jacobi–Bellman equations; closed-form approximations with inventory bounds
- Adverse selection and alpha signals inside the control problem

**Build**
- [ ] Guéant–Lehalle–Fernandez-Tapia (GLFT) closed-form quotes with inventory limits
- [ ] Numerical HJB solver (finite differences) for comparison
- [ ] Extension with short-term alpha (OFI/microprice drift) in the reservation price
- [ ] Head-to-head vs QR-4 Avellaneda–Stoikov on BT-8 and BT-13

**Verify**
- [ ] Numerical solution matches closed-form approximation in its validity regime
- [ ] Improvement over QR-4 survives DSR and regime breakdown

**Stretch:** multi-asset market making with correlated inventory.

**Read:** Guéant, Lehalle, Fernandez-Tapia "Dealing with the Inventory Risk: A Solution to the Market Making Problem"; Guéant "The Financial Mathematics of Market Liquidity"; Cartea, Jaimungal, Penalva ch. 5 & 10.

**Exit criteria:** optimal-control market maker beating the AS baseline under realistic simulation.

## QR-14 — Hawkes processes & order-flow modelling [Expert] (~2 weeks)

**Concepts**
- Self- and mutually-exciting point processes; branching ratio; endogeneity of markets
- Long memory of order signs

**Build**
- [ ] Univariate and multivariate Hawkes MLE with exponential kernels
- [ ] Fit to trades and order events (buy/sell, add/cancel) per symbol
- [ ] Simulation by thinning (Ogata) — feeds BT-14 synthetic flow
- [ ] Intensity-based short-term signals

**Verify**
- [ ] Goodness of fit via time-rescaling theorem (residuals ~ Exp(1), KS test)
- [ ] Parameter recovery on simulated data

**Stretch:** non-parametric kernels; GPU-accelerated likelihood.

**Read:** Hawkes "Spectra of Some Self-Exciting and Mutually Exciting Point Processes" (1971); Bacry, Mastromatteo, Muzy "Hawkes Processes in Finance"; Ogata "On Lewis' Simulation Method for Point Processes".

**Exit criteria:** fitted, validated Hawkes models used for simulation and signals.

## QR-15 — Transaction cost analysis & capacity [Expert] (~2 weeks)

**Concepts**
- Pre-trade cost estimates vs post-trade realized costs
- Capacity: where alpha decays to zero after costs as capital grows

**Build**
- [ ] Pre-trade cost model (spread + impact from BT-9 + fees)
- [ ] Post-trade TCA: arrival, VWAP, implementation shortfall benchmarks per order
- [ ] Capacity curve: net Sharpe vs capital for each strategy
- [ ] Alpha decay vs execution delay curve

**Verify**
- [ ] Pre-trade estimates unbiased against realized paper/testnet costs
- [ ] Capacity estimate meets the minimum evidence standard

**Stretch:** cost-aware signal weighting in QR-16.

**Read:** Kissell "The Science of Algorithmic Trading and Portfolio Management"; Perold "The Implementation Shortfall: Paper versus Reality"; Frazzini, Israel, Moskowitz "Trading Costs".

**Exit criteria:** every strategy has a capacity number and a TCA report.

## QR-16 — Alpha combination & signal blending [Expert] (~2 weeks)

**Concepts**
- Combining correlated signals; shrinkage of signal weights; IC-weighted vs optimization-based blending
- Orthogonalization and diminishing returns of breadth

**Build**
- [ ] Blending methods: equal weight, IC-weighted, ridge/regularized regression, mean-variance on signal returns
- [ ] Walk-forward weight estimation with turnover penalty
- [ ] Signal correlation and redundancy report
- [ ] Interface to ML ensembles (ML track)

**Verify**
- [ ] Blended signal OOS IC ≥ best single signal; gain vs complexity reported
- [ ] No weight estimated using OOS data (leakage test)

**Stretch:** Bayesian blending with signal-level priors.

**Read:** Grinold & Kahn "Active Portfolio Management" (signal weighting); Isichenko "Quantitative Portfolio Management" (forecast combining); Timmermann "Forecast Combinations".

**Exit criteria:** a blended alpha that outperforms its components OOS after costs.

## QR-17 — Research governance [Expert] (~1 week)

**Concepts**
- Every trial counts toward the multiple-testing burden; negative results are data
- Pre-registration reduces forking paths

**Build**
- [ ] Pre-registration template: hypothesis, data, metric, OOS window, kill criteria — committed before running
- [ ] Results ledger (shared with BT-15): every trial, including failed ones, with manifest
- [ ] Trial counter feeding DSR computation automatically
- [ ] Promotion checklist: minimum evidence standards → paper → (never live without review)
- [ ] Strategy retirement rules (performance decay, regime change)

**Verify**
- [ ] Audit: any reported strategy traces to a pre-registration and ledger entries
- [ ] DSR uses the true ledger trial count, not a hand-entered number

**Stretch:** quarterly research review document summarizing hits, misses, and lessons.

**Read:** Harvey, Liu, Zhu "…and the Cross-Section of Expected Returns"; López de Prado "The 10 Reasons Most Machine Learning Funds Fail"; Bailey & López de Prado "The Deflated Sharpe Ratio".

**Exit criteria:** research process where overfitting is measured, not hoped away.

---

## Common pitfalls

- Testing hundreds of variants and reporting the best one without counting trials
- Smoothed (look-ahead) regime probabilities or normalizations fitted on full data
- Ignoring costs until the end; ignoring funding in perps
- Treating high IC on overlapping horizons as independent evidence
- Market-making results that assume touch fills
- Calibrating models on the same window used to evaluate them
- Confusing statistical significance with economic significance (capacity, costs)
- Arbitrage in fitted volatility surfaces silently breaking hedges

## Deliverables & portfolio artifacts

- Microstructure feature report with OFI/microprice validation on your data
- Research reports (one per strategy family) following the pre-registration template
- Market-making study: AS vs GLFT with markouts and regime breakdown
- Volatility surface fitter (SVI/SABR) with arbitrage checks and hedging simulator
- Hawkes order-flow model with goodness-of-fit diagnostics
- Results ledger with DSR computed from true trial counts
- Capacity and TCA reports per strategy

## Interview talking points

- Derive the Avellaneda–Stoikov reservation price and explain inventory skew
- Why OFI predicts short-term price moves and how you validated it
- How you control for multiple testing (DSR, PBO, ledger-based trial counts)
- How you fit an arbitrage-free volatility surface and what broke
- A strategy you rejected, and the evidence that killed it
- How you estimated capacity and transaction costs

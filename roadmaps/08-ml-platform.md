# Track ML — Machine Learning Platform (~30 weeks: 14 core + 16 advanced/expert)

> Directory: `ml-platform/` · Back to [master roadmap](../ROADMAP.md)

Goal: an ML workflow that respects the specifics of financial data (non-IID, leakage, regime change), produces models judged by trading outcomes, and serves them inside the low-latency stack.

**Prerequisites:** DP-8 (feature store), BT-5/BT-6 (evaluation), QR-1..QR-3. GPU track runs in parallel.

**Levels:** Core (ML-1..ML-5) → Advanced (ML-6..ML-11) → Expert (ML-12..ML-16). Core is required for the capstone; Advanced makes the platform production-grade; Expert is research-level and optional.

## Target metrics

| Area | Target |
|------|--------|
| Data leakage | 0 leaks detected by the leakage test suite (shuffled-label and future-feature canaries) |
| Offline/online parity | Max abs feature diff < 1e-9 (float64) between offline store and online C++ computation on a replayed day |
| Baseline | Every reported model beats a naive baseline (persistence / majority class / linear) on out-of-sample walk-forward |
| Inference latency (CPU, single sample, GBDT or small MLP) | p50 < 5 µs, p99 < 20 µs inside the C++ strategy thread |
| Inference latency (CPU, DeepLOB-size model, ONNX Runtime) | p99 < 500 µs; distilled/quantized student p99 < 100 µs |
| Inference throughput (GPU, batched) | ≥ 50k samples/s on a consumer GPU for DeepLOB-size models |
| Training throughput | GPU utilisation ≥ 80% during training (no DataLoader starvation) |
| Reproducibility | Same config + data hash + seed → metrics identical to 4 decimal places |
| Calibration | Expected calibration error (ECE) < 0.03 on the test fold for production classifiers |
| Monitoring | Drift alert fires within 1 hour of an injected distribution shift in paper trading |

---

## ML-1 — ML for financial data [Core] (~1 week)

**Concepts**
- Why financial data is not IID: overlapping labels, serial correlation, non-stationarity, low signal-to-noise
- Labelling schemes: fixed-horizon, fixed-horizon with dead-zone threshold, triple-barrier, meta-labelling
- Sampling: time bars vs. event-based bars (volume/dollar/imbalance), CUSUM event filter
- Sample uniqueness and average-uniqueness weights; sequential bootstrap
- Leakage taxonomy: look-ahead in features, label overlap across folds, normalisation fitted on full data, survivorship

**Build**
- [ ] `labels/` module: fixed-horizon, triple-barrier (vertical + horizontal barriers, volatility-scaled), meta-labels
- [ ] Concurrency/uniqueness computation and sample weights
- [ ] `PurgedKFold` and `CombinatorialPurgedCV` splitters with embargo
- [ ] Leakage canary tests: (a) future feature injected → model must look "too good" and test must flag it; (b) shuffled labels → AUC ≈ 0.5

**Verify**
- [ ] Unit tests on synthetic paths with known barrier hits
- [ ] Purged CV produces no train sample whose label interval overlaps a test interval (property test)
- [ ] Compare naive KFold vs purged KFold scores on the same model — document the inflation

**Stretch**
- [ ] Trend-scanning labels
- [ ] Fractional differentiation (find minimum d that passes ADF while preserving memory)

**Read**
- López de Prado, *Advances in Financial Machine Learning* (ch. 2–7)
- Bailey, Borwein, López de Prado, Zhu — "The Probability of Backtest Overfitting" (2016)

**Exit criteria:** labels, weights and purged CV are a reusable library with tests proving no overlap leakage.

## ML-2 — Dataset pipeline [Core] (~2 weeks)

**Concepts**
- Point-in-time joins (as-of), feature availability timestamps vs event timestamps
- LOB tensor layouts: (time × levels × {price, size} × side); normalisation choices (z-score per day, relative-to-mid prices, log sizes)
- Memory-mapped datasets and zero-copy loading; shuffling within vs. across days

**Build**
- [ ] Dataset builder: feature store (DP-8) → train/val/test by time, with embargo gaps
- [ ] PyTorch `Dataset` over memory-mapped NumPy/Arrow for LOB windows (no full-copy into RAM)
- [ ] Normalisation fitted on train only, persisted as an artefact next to the model
- [ ] Dataset manifest: data hash, feature-set version, label config, date ranges (DVC or content hashes)
- [ ] Class-imbalance handling: weights vs. resampling (document trade-offs)

**Verify**
- [ ] Rebuilding the dataset twice yields identical hashes
- [ ] DataLoader benchmark: samples/s with 0, 2, 4, 8 workers; pinned memory on/off
- [ ] Assertion that no test timestamp ≤ last train timestamp + embargo

**Stretch**
- [ ] WebDataset / sharded format for datasets larger than RAM
- [ ] Streaming dataset directly from Parquet with Arrow

**Read**
- PyTorch docs — *Data Loading* (`torch.utils.data`)
- Ntakaris et al. — "Benchmark dataset for mid-price forecasting of limit order book data" (FI-2010, 2018)

**Exit criteria:** one command produces a versioned, leak-free dataset that feeds training at GPU speed.

## ML-3 — Baselines [Core] (~2 weeks)

**Concepts**
- Bias–variance, regularisation (L1/L2/elastic net), early stopping
- Gradient-boosted trees: histogram splits, leaf-wise growth, monotonic constraints
- Feature importance: MDI vs MDA (permutation) vs SHAP; substitution effects with correlated features

**Build**
- [ ] Naive baselines: persistence, majority class, last-sign
- [ ] Logistic / ridge regression with purged CV hyperparameter search
- [ ] LightGBM and XGBoost with early stopping on purged validation folds
- [ ] Feature importance report: MDA + SHAP + clustered feature importance
- [ ] Results table generator (model × fold × metric) committed as Markdown

**Verify**
- [ ] Out-of-sample walk-forward metrics (AUC, log-loss, accuracy, F1) vs naive baseline
- [ ] Strategy-level check via backtester: does the signal survive fees?
- [ ] Hyperparameter sensitivity plot — flat optimum preferred over sharp peak

**Stretch**
- [ ] Monotonic constraints from domain priors (e.g. imbalance ↑ → P(up) ↑)
- [ ] Optuna search with pruning

**Read**
- Ke et al. — "LightGBM: A Highly Efficient Gradient Boosting Decision Tree" (NeurIPS 2017)
- Lundberg & Lee — "A Unified Approach to Interpreting Model Predictions" (SHAP, 2017)
- López de Prado, *AFML* ch. 8 (feature importance)

**Exit criteria:** a GBDT baseline with documented, out-of-sample, after-fee performance and an importance report.

## ML-4 — Deep models [Core] (~3 weeks)

**Concepts**
- 1D convolutions over time, inception modules, LSTMs, temporal attention
- Why DeepLOB works on FI-2010 and why results often fail to transfer
- Overfitting controls: dropout, weight decay, early stopping, data augmentation (careful in finance)
- Mixed precision, gradient clipping, LR schedules (one-cycle, cosine)

**Build**
- [ ] MLP on hand-crafted features → 1D-CNN on raw LOB → CNN-LSTM (DeepLOB-style)
- [ ] Reproduce DeepLOB on FI-2010 within a reasonable tolerance of the paper's reported F1 before using your own data
- [ ] Transformer / temporal-attention model (TransLOB-style) as a comparison
- [ ] Training loop with AMP, checkpointing, resumable runs, early stopping on purged validation
- [ ] Same evaluation harness as ML-3 (direct comparison to GBDT)

**Verify**
- [ ] Reproduction table: your number vs paper number vs GBDT on same split
- [ ] Learning curves and overfitting diagnostics
- [ ] Ablation: remove levels 6–10, remove sizes, remove time context

**Stretch**
- [ ] Multi-horizon outputs (k = 10, 20, 50, 100 events) in one model
- [ ] DeepLOB on crypto L2 data from DP

**Read**
- Zhang, Zohren, Roberts — "DeepLOB: Deep Convolutional Neural Networks for Limit Order Books" (IEEE TSP, 2019)
- Wallbridge — "Transformers for Limit Order Books" (TransLOB, 2020)
- Goodfellow, Bengio, Courville — *Deep Learning*

**Exit criteria:** a reproduced published LOB result plus an honest comparison against your GBDT baseline on your own data.

## ML-5 — Experiment tracking & reproducibility [Core] (~1 week)

**Concepts**
- Experiment = code commit + config + data hash + environment + seed
- Model registry stages: staging → shadow → production → archived

**Build**
- [ ] MLflow tracking server (INF-4) with artefact store on MinIO
- [ ] Hydra configs (model, data, training groups); every run logs its fully resolved config
- [ ] Seeds + `torch.use_deterministic_algorithms` option; environment capture (pip freeze / lockfile, CUDA version)
- [ ] Model registry with signature (input schema) and normalisation artefacts
- [ ] **Run manifest format** (data hash + git SHA + config hash + seed) shared by ML, backtest (BT-15) and research (QR-3/QR-17) runs
- [ ] `qf ml train` / `qf ml compare` CLI (with APP-4)

**Verify**
- [ ] Re-run a past experiment from its run id → identical metrics (target metrics table)
- [ ] Registry refuses a model with no data hash or missing signature

**Stretch**
- [ ] Automatic run comparison report (diff configs + metrics)

**Read**
- MLflow documentation — Tracking and Model Registry
- Sculley et al. — "Hidden Technical Debt in Machine Learning Systems" (NeurIPS 2015)

**Exit criteria:** any number in any report can be traced back to a reproducible run.

## ML-6 — Trading-aware evaluation [Advanced] (~2 weeks)

**Concepts**
- ML metrics ≠ PnL: costs, turnover, position limits, latency
- Probability calibration (Platt, isotonic) and thresholding by expected value
- Regimes: volatility, trend, liquidity; performance conditional on regime
- Drift: covariate shift, label shift, concept drift

**Build**
- [ ] Signal → strategy adapter: probabilities → positions with fee-aware threshold
- [ ] Backtester integration (BT-4/BT-6): walk-forward PnL, Sharpe, markouts per model
- [ ] Calibration plots + ECE; isotonic calibrator as a model artefact
- [ ] Regime labeller and per-regime performance table
- [ ] Drift metrics: PSI, KS per feature, prediction distribution drift

**Verify**
- [ ] Deflated Sharpe ratio for the best model given the number of trials
- [ ] Performance after doubling fees and adding 1 tick slippage
- [ ] Injected drift in a replay is detected by drift metrics

**Stretch**
- [ ] Cost-sensitive training loss aligned with PnL

**Read**
- Bailey & López de Prado — "The Deflated Sharpe Ratio" (2014)
- Niculescu-Mizil & Caruana — "Predicting Good Probabilities with Supervised Learning" (ICML 2005)

**Exit criteria:** every candidate model is ranked by after-cost, deflated, walk-forward trading metrics, not accuracy.

## ML-7 — Model serving in C++ [Advanced] (~2 weeks)

**Concepts**
- Export formats: ONNX, TorchScript; graph optimisations; operator coverage
- Threading inside inference runtimes vs. the strategy's threading model (intra-op threads = 1 on the hot path)
- Tree models in C++: LightGBM C API vs. compiled trees (Treelite) vs. hand-rolled flat arrays

**Build**
- [ ] Export GBDT (Treelite or LightGBM C API) and NN (ONNX) with input-schema metadata
- [ ] `ml::Model` C++ interface with `predict(span<const float>) -> float`, no allocation per call
- [ ] ONNX Runtime session with pre-allocated IO binding, intra-op threads = 1, pinned to the strategy core
- [ ] Online feature engine in C++ computing the same features as DP-8 (shared definitions or code-gen)
- [ ] Parity test: replay a day; compare C++ online features + predictions vs Python offline

**Verify**
- [ ] Latency histogram (LL-1) for feature computation + inference; meets target metrics table
- [ ] Zero heap allocations per prediction after warm-up (allocation counter)
- [ ] Parity max abs diff below threshold

**Stretch**
- [ ] Code-generate C++ from a feature DSL so Python and C++ cannot diverge

**Read**
- ONNX Runtime documentation — Performance tuning, IO binding
- Treelite documentation

**Exit criteria:** a model runs inside a C++ strategy with measured latency and proven feature/prediction parity.

## ML-8 — MLOps [Advanced] (~1 week)

**Concepts**
- Continuous training vs. scheduled retraining; champion/challenger
- Shadow deployment and canary in trading context (paper capital)

**Build**
- [ ] Scheduled retraining job in DP-7 orchestrator with automatic evaluation gate
- [ ] Promotion policy: challenger must beat champion on last N weeks walk-forward + calibration check
- [ ] Shadow mode in paper trading: model predicts, decisions logged, no orders
- [ ] Live monitors: prediction distribution, feature drift, live vs backtest PnL gap, inference latency (Prometheus)

**Verify**
- [ ] End-to-end dry run: retrain → evaluate → promote → rollback
- [ ] Alert fires on synthetic drift within the target time

**Stretch**
- [ ] Automatic rollback when live hit-rate falls below a control band

**Read**
- Google — "Rules of Machine Learning" (Zinkevich)
- Huyen — *Designing Machine Learning Systems*

**Exit criteria:** models are retrained, gated, shadowed, promoted and rolled back without manual steps.

## ML-9 — Ensembling, stacking & meta-labelling [Advanced] (~2 weeks)

**Concepts**
- Bagging vs boosting vs stacking; diversity of errors
- Meta-labelling: primary model decides side, secondary decides size/whether to trade
- Stacking with purged out-of-fold predictions (no leakage through the meta-learner)

**Build**
- [ ] Out-of-fold prediction generator respecting purged CV
- [ ] Stacked ensemble (GBDT + DeepLOB + linear) with a simple meta-learner
- [ ] Meta-labelling pipeline on top of a rule-based primary signal (e.g. OFI threshold)
- [ ] Bet sizing from predicted probabilities (AFML ch. 10)

**Verify**
- [ ] Ensemble vs best single model in walk-forward after costs
- [ ] Correlation matrix of model errors

**Stretch**
- [ ] Online weighting of ensemble members (exponentially weighted performance)

**Read**
- López de Prado, *AFML* ch. 3 (meta-labelling), ch. 6 (ensembles), ch. 10 (bet sizing)
- Wolpert — "Stacked Generalization" (1992)

**Exit criteria:** an ensemble or meta-labelled model that measurably improves precision or risk-adjusted PnL over the best single model.

## ML-10 — Uncertainty estimation & conformal prediction [Advanced] (~2 weeks)

**Concepts**
- Aleatoric vs. epistemic uncertainty
- Deep ensembles, MC dropout, quantile regression
- Conformal prediction: split conformal, adaptive conformal inference under distribution shift

**Build**
- [ ] Quantile regression heads (pinball loss) for return forecasts
- [ ] Split conformal intervals; adaptive conformal (ACI) for time series
- [ ] Use uncertainty in the strategy: skip trades or shrink size when intervals are wide
- [ ] Coverage monitoring in paper trading

**Verify**
- [ ] Empirical coverage within ±2% of nominal on walk-forward test folds
- [ ] PnL / drawdown comparison: with vs without uncertainty-aware sizing

**Stretch**
- [ ] Conformalized quantile regression (CQR)

**Read**
- Angelopoulos & Bates — "A Gentle Introduction to Conformal Prediction and Distribution-Free Uncertainty Quantification" (2021)
- Gibbs & Candès — "Adaptive Conformal Inference Under Distribution Shift" (NeurIPS 2021)
- Lakshminarayanan et al. — "Simple and Scalable Predictive Uncertainty Estimation using Deep Ensembles" (2017)

**Exit criteria:** predictions carry calibrated intervals whose coverage is monitored live and used for sizing.

## ML-11 — Model risk management & robustness [Advanced] (~2 weeks)

**Concepts**
- Model risk: specification, implementation, data, usage risks
- Robustness checks: perturbation, adversarial noise in inputs, stale data, missing levels
- Causal sanity: is the signal explained by a known confounder (volatility, time-of-day)?
- Alpha decay: half-life of signal IC over time

**Build**
- [ ] Model card template per registered model: data, intended use, limits, known failure modes
- [ ] Robustness test suite: Gaussian noise on features, dropped book levels, delayed features by k events
- [ ] Confounder controls: residualise signal on volatility/time-of-day, re-evaluate IC
- [ ] Alpha decay monitor: rolling IC and half-life, alert on decay
- [ ] Kill criteria written before deployment (e.g. drawdown, IC below threshold for N days)

**Verify**
- [ ] Each production model has a filled model card and passing robustness suite
- [ ] Decay monitor detects a synthetic decaying signal

**Stretch**
- [ ] Independent "validator" notebook that re-implements the key feature from scratch

**Read**
- Federal Reserve / OCC — SR 11-7 "Guidance on Model Risk Management"
- Mitchell et al. — "Model Cards for Model Reporting" (2019)

**Exit criteria:** no model is promoted without a model card, robustness pass and pre-agreed kill criteria.

## ML-12 — Self-supervised representation learning on LOB [Expert] (~3 weeks)

**Concepts**
- Contrastive learning (SimCLR/TS2Vec-style), masked modelling for time series
- Augmentations that preserve market semantics (and those that do not)
- Linear-probe evaluation of learned representations

**Build**
- [ ] Pre-train an encoder on months of unlabelled L2 data (masked reconstruction or contrastive)
- [ ] Linear probe + fine-tune on mid-price direction; compare against supervised-from-scratch
- [ ] Embedding analysis: cluster by regime, visualise with UMAP

**Verify**
- [ ] Label-efficiency curve: performance with 1%, 10%, 100% of labels vs supervised baseline
- [ ] Transfer test: pre-train on one symbol, fine-tune on another

**Stretch**
- [ ] Cross-venue pre-training (multiple exchanges, shared encoder)

**Read**
- Yue et al. — "TS2Vec: Towards Universal Representation of Time Series" (AAAI 2022)
- Chen et al. — "A Simple Framework for Contrastive Learning of Visual Representations" (SimCLR, 2020)
- Nie et al. — "A Time Series is Worth 64 Words" (PatchTST, ICLR 2023)

**Exit criteria:** a pre-trained LOB encoder with a documented label-efficiency or transfer advantage (or a documented negative result).

## ML-13 — Time-series foundation models (conceptual + evaluation) [Expert] (~1 week)

**Concepts**
- Pre-trained forecasters (e.g. Chronos, TimesFM, Lag-Llama): tokenisation of real values, zero-shot forecasting
- Why low-SNR financial returns are hard for generic forecasters

**Build**
- [ ] Zero-shot evaluation of one open foundation model on volatility and volume forecasting (easier targets than returns)
- [ ] Compare against HAR-RV / GARCH baselines from QR-2

**Verify**
- [ ] Walk-forward error table vs econometric baselines

**Stretch**
- [ ] Fine-tune on your data with LoRA

**Read**
- Ansari et al. — "Chronos: Learning the Language of Time Series" (2024)
- Das et al. — "A decoder-only foundation model for time-series forecasting" (TimesFM, 2024)
- Corsi — "A Simple Approximate Long-Memory Model of Realized Volatility" (HAR-RV, 2009)

**Exit criteria:** an evidence-based verdict on whether foundation models help any target in your stack.

## ML-14 — Reinforcement learning for execution & market making [Expert] (~3 weeks)

**Concepts**
- MDP formulation: state (inventory, time, book features), actions (quote offsets, order sizes), reward (PnL − inventory penalty)
- PPO / DQN basics; sim-to-real gap; reward hacking
- Caveat: RL agents exploit simulator flaws — the backtester's fill model is the real environment

**Build**
- [ ] Gymnasium environment wrapping the event-driven backtester (BT-2..BT-4) with realistic latency and queue fills
- [ ] Baselines first: Avellaneda–Stoikov (QR-4) and TWAP (QR-7)
- [ ] PPO agent (Stable-Baselines3) for optimal execution, then for market making
- [ ] Domain randomisation: vary latency, fees, volatility per episode

**Verify**
- [ ] Agent vs analytical baselines on held-out days; implementation shortfall / PnL & inventory risk
- [ ] Exploit audit: inspect top-reward episodes for simulator artefacts

**Stretch**
- [ ] Offline RL from logged paper-trading data

**Read**
- Sutton & Barto — *Reinforcement Learning: An Introduction* (2nd ed.)
- Nevmyvaka, Feng, Kearns — "Reinforcement Learning for Optimized Trade Execution" (ICML 2006)
- Spooner et al. — "Market Making via Reinforcement Learning" (AAMAS 2018)

**Exit criteria:** an RL agent compared honestly against analytical baselines, with a simulator-exploit audit.

## ML-15 — Online & continual learning [Expert] (~2 weeks)

**Concepts**
- Online learning (SGD updates, FTRL), forgetting factor, recursive least squares
- Catastrophic forgetting vs. adaptation; change-point detection

**Build**
- [ ] Online linear model with RLS / exponentially weighted updates inside the C++ strategy
- [ ] Change-point detector (e.g. Bayesian online change-point) triggering re-weighting or retrain
- [ ] Safe-update guards: bounded parameter change per step, fallback to frozen model

**Verify**
- [ ] Replay with a synthetic regime switch: online vs. static model recovery time
- [ ] Latency of online update stays within budget

**Stretch**
- [ ] Online ensemble weighting (Hedge / exponential weights)

**Read**
- Adams & MacKay — "Bayesian Online Changepoint Detection" (2007)
- Shalev-Shwartz — "Online Learning and Online Convex Optimization" (2012)

**Exit criteria:** a model that adapts online with guarded updates and measurably faster recovery after regime shifts.

## ML-16 — Model compression for latency [Expert] (~2 weeks)

**Concepts**
- Knowledge distillation, pruning, INT8 post-training quantisation vs quantisation-aware training
- Latency/accuracy Pareto front

**Build**
- [ ] Distil DeepLOB (teacher) into a small MLP / tiny CNN (student)
- [ ] INT8 quantisation with ONNX Runtime (CPU); GPU INT8 uses the GPU-12 TensorRT engine — this milestone owns the accuracy/PnL side, GPU-12 owns the engine
- [ ] Pareto plot: p99 latency vs. after-cost PnL for teacher, student, quantised variants

**Verify**
- [ ] Student p99 < 100 µs CPU while retaining ≥ 90% of teacher's after-cost Sharpe
- [ ] Quantised model parity check (prediction diff distribution)

**Stretch**
- [ ] Compile the student into hand-written SIMD C++ (no runtime)

**Read**
- Hinton, Vinyals, Dean — "Distilling the Knowledge in a Neural Network" (2015)
- Jacob et al. — "Quantization and Training of Neural Networks for Efficient Integer-Arithmetic-Only Inference" (CVPR 2018)

**Exit criteria:** a compressed model on the latency/PnL Pareto front that is fast enough for the hot path.

---

## Common pitfalls

- Random K-fold on time series → wildly optimistic scores. Always purge + embargo.
- Normalising with full-dataset statistics (silent look-ahead).
- Reporting accuracy on balanced classes when the tradable edge lives in the tails.
- Trusting a reproduction of a paper without reproducing its exact split and label horizon.
- Offline features computed in pandas, online features in C++ with subtly different windows → parity breaks in production.
- Running many experiments and reporting the best without deflating the Sharpe.
- RL agents learning to exploit fill-model bugs instead of the market.
- Letting the inference runtime spawn its own thread pool on the latency-critical core.

## Deliverables & portfolio artifacts

- `ml-platform/` Python package: labels, purged CV, datasets, training, evaluation (tested)
- Reproduction report: DeepLOB on FI-2010 vs your GBDT vs your crypto data
- Model cards for every registered model
- C++ inference module with latency histograms and parity report
- Pareto chart: latency vs after-cost Sharpe for teacher/student/quantised models
- Write-ups for one Expert milestone (SSL, RL or online learning), including negative results

## Interview talking points

- How purged/embargoed CV changed your measured performance and why
- A concrete leakage bug you caught with a canary test
- Why your deep model did or did not beat GBDT, with evidence
- How you guaranteed offline/online feature parity across Python and C++
- Inference latency budget breakdown: feature compute vs. model vs. overhead
- Conformal intervals in a trading decision and how coverage behaved under drift
- Why RL for market making is mostly a simulator-quality problem

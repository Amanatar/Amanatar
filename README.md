# Aman Atar

<div align="center">

[![Kaggle Notebooks Master](https://img.shields.io/badge/Kaggle_Notebooks_Master-%2330_Worldwide_(Top_0.05%25)-F89C1E?logo=kaggle&logoColor=white)](https://www.kaggle.com/amanatar)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Aman_Atar-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/aman-atar)
[![MScFE](https://img.shields.io/badge/MSc_Financial_Engineering-WorldQuant_University-0B1D3A?logo=academia&logoColor=white)](https://www.wqu.edu)
[![IIT Hyderabad](https://img.shields.io/badge/AI_%26_ML_Coursework-IIT_Hyderabad-D9381E?logo=google-scholar&logoColor=white)](https://www.iith.ac.in)

</div>

---

Hey, I'm Aman.

I work on quantitative finance models and production ML systems -- mostly focused on what happens when clean math meets noisy market regimes, jump risk, and strict latency budgets.

Currently doing my MSc in Financial Engineering at WorldQuant University (plus AI/ML coursework with IIT Hyderabad). Outside research, I test ideas on Kaggle as a **Kaggle Notebooks Master** -- currently ranked **#30 worldwide** out of 58,700+ ranked notebooks practitioners (peak #28, 40 medals: 4 Gold, 5 Silver, 31 Bronze).

---

## Featured Systems & Code (Original Flagship Repositories)

| System | Focus & Implementation Details | Stack |
| :--- | :--- | :--- |
| **[auditable-regime-aware-agentic-forecasting](https://github.com/Amanatar/auditable-regime-aware-agentic-forecasting)**<br>`TRACE-Fin` · [Live Space ↗](https://huggingface.co/spaces/Amanatar/TRACE-Fin) | **Timestamp-restricted regime-aware return forecasting & conformal risk control.** Replay across **1,772 out-of-sample trading days** (`2020-2026`, `SPY`, `QQQ`, `^NSEI`, `TLT`, `GLD`; net of `10 bps` one-way costs) delivers **1.189 Net Sharpe** (vs. **1.110** matched `Causal Trend Long-Only` without conformal sizing, **0.963** Buy & Hold, and **-1.075** Uncalibrated Point Forecast), **1.680 Sortino**, **11.76% Max Drawdown** (**-23.6%** below Trend-Only `15.40%`, **-44.9%** below B&H `21.34%`; `96.9%–97.4%` block-bootstrap DD reduction), and **4.19x** turnover. Regime-normalized ACI lifts 90% stress coverage to **93.60%** in `High-Volatility` (vs. **84.14%** static conformal) with **0 / 1,772** causal violations (`31/31` pytest CI). | `Python`, `PyTorch`, `scikit-learn`, `Conformal Prediction`, `Regime Detection` |
| **[neural-bates-dml](https://github.com/Amanatar/neural-bates-dml)**<br>Sobolev Pricing Engine<br>[GitHub ↗](https://github.com/Amanatar/neural-bates-dml) · [Live Workbench ↗](https://huggingface.co/spaces/Amanatar/neural-bates-dml) | **Twin-network Sobolev Differential ML surrogate & Hybrid Calibrator for 10-D Bates SVJD option pricing.** Evaluated out-of-sample (`N_test=2,048` at `N=8,192`): reduces **Delta RMSE by 36.0%** (`0.0150 -> 0.0096`), **Vega RMSE by 23.8%**, and **Price RMSE by 30.2%** (`0.00107 -> 0.00074`) vs. Price-Only MLP (`1.544 ms` 128-batch CPU, `0.51 MB` checkpoint). **2-Stage Hybrid Calibrator** (Sobolev DML warm-start + bounded FFT polish) achieves **6.1 bps** Crash Jump IV RMSE in **2.14 s** (**5.7x** speedup over **12.30 s** cold FFT) alongside **6.07 s** live `SPY` calibration (`97.9%` no-arbitrage pass rate, `12/12` pytest CI). | `PyTorch`, `Sobolev DML`, `Carr-Madan FFT`, `Bates SVJD`, `L-BFGS-B` |
| **Kronos Uncertainty Audit**<br>`Private Pre-Publication Research (v2.0 Scaling in Progress)` | **Asymmetric tail sizing & conformal econometrics audit** (public baseline in [TRACE-Fin](https://github.com/Amanatar/auditable-regime-aware-agentic-forecasting)). Verified across **4,450 out-of-sample asset-days (`890` NYSE sessions, 2023–2026)** net of 25 bps execution costs: Bowley quantile skewness position sizing cuts maximum drawdown by **30% (`-0.14%` vs. `-0.20%`)** with bitwise float64 determinism (`< 3.33e-16`) executing end-to-end replication in **0.53 s**. | `Python`, `NumPy`, `SciPy`, `Conformal Calibration`, `Tail Risk` |
| **[FinFaithful-RAG](https://github.com/Amanatar/FinFaithful-RAG)**<br>[GitHub ↗](https://github.com/Amanatar/FinFaithful-RAG) · [Live Space ↗](https://huggingface.co/spaces/Amanatar/FinFaithful-RAG) | **SEC EDGAR 10-K grounded retrieval, deterministic numeric verification & decoupled judge benchmark.** Across **480 live runs** (`120` audited Form 10-K questions over `AAPL`, `MSFT`, `NVDA`, `JPM`, `GOOGL`), Hybrid RRF + Cross-Encoder lifts HitRate@5 to **72.2%** (vs. **54.4%** BM25, **44.4%** FAISS), doubles comparative recall (**33.3% -> 66.7%**), lifts Faithfulness from **2.66 -> 4.12 / 5.0** (`89.2%` citation validity), and hits **100.0% adversarial trap abstention**. Post-generation `numeric_verifier.py` catches **66 / 120** ungrounded `direct_llm` numeric leaks while passing **120 / 120** `hybrid_rerank` runs cleanly (`Dockerfile` + `120/120` modular suite CI verified). | `Python`, `FAISS`, `BM25`, `Cross-Encoder`, `Docker`, `LLM-as-a-Judge` |
| **[IRL_Data_Science_-_GenAi_Internship](https://github.com/Amanatar/IRL_Data_Science_-_GenAi_Internship)**<br>`Production GenAI & MLOps` | **Production GenAI & MLOps suite.** Includes FinWiser (financial assistant with Gemini -> NVIDIA NIM LLaMA-3.1-70B 429 circuit-breaker failover on AWS EC2), enterprise RAG via Amazon Bedrock, and centralized MLflow tracking across 5 classification baselines. | `Python`, `AWS EC2`, `Bedrock RAG`, `MLflow`, `Flask`, `Docker` |
| **[google-ai-agents-intensive](https://github.com/Amanatar/google-ai-agents-intensive)**<br>`The Alpha Seeker` | **The Alpha Seeker autonomous multi-agent trading loop built on Google ADK.** Coordinates sequential, parallel, and feedback-loop agents for macro data ingestion, signal evaluation, and max drawdown (<15%) enforcement. | `Python`, `Google ADK`, `Multi-Agent LLMs`, `Technical Analysis` |
| **[hypertension-risk-assessment](https://github.com/Amanatar/hypertension-risk-assessment)**<br>`Clinical Risk Classifier` | **4-stage clinical cardiovascular risk classifier & Flask inference service.** Maps multi-factor telemetry into clinical risk stages (Normal, Stage 1, Stage 2, Crisis) with calibrated probability confidence and automated medical triage recommendations (`pytest` CI verified). | `Python`, `Flask`, `scikit-learn`, `Telemetry Triage` |

---

## Applied Engineering Repositories

- **[practical-deep-learning-for-coders](https://github.com/Amanatar/practical-deep-learning-for-coders):** Deep learning vision architectures, transfer learning pipelines, and tabular neural networks implemented via Fast.ai and PyTorch (8 notebooks & forward/backward pass verified).
- **[student-mental-health-companion](https://github.com/Amanatar/student-mental-health-companion):** Affective state computing assistant combining VADER sentiment analysis, custom emotional lexicon mapping, and dual-mode Gemini/offline dialogue generation with immediate crisis routing.
- **[machine-learning-project](https://github.com/Amanatar/machine-learning-project):** Catalog of 20 supervised, unsupervised, and deep learning implementations across clinical healthcare, finance, NLP, and signal processing (80.3% test accuracy on clinical cardiovascular telemetry).
- **[Project_euler](https://github.com/Amanatar/Project_euler):** Vectorized and dynamic programming solutions to 31 Project Euler problems (`0-26`, `30`, `31`, `35`, `40`) in pure Python (`solve_all.py` 100% verified).

---

## Competitive ML on Kaggle (Kaggle Notebooks Master)

- **Official Standing:** Kaggle Notebooks Master -- **#30 Worldwide** (Peak #28) out of 58,736+ ranked practitioners (Top 0.05%).
- **Medal Count:** 40 Medals (4 Gold, 5 Silver, 31 Bronze) with 2,800+ community upvotes across 800+ published research notebooks.
- **Notable Gold Notebooks:**
  - `ans-verifys` (749+ upvotes, Gold) -- Reasoning verification and answer integrity pipelines for competition LLM outputs.
  - `improved-metric-hack-last-call` (196+ upvotes, Gold) -- Post-processing and threshold optimization under non-standard competition loss metrics.
  - `nvidia-nemotron-sfttrainer-training` (176+ upvotes, Gold) -- Supervised fine-tuning pipeline for Nemotron models using HuggingFace TRL.
  - `biohub-geometric-fusion` (172+ upvotes, Gold) -- Graph and tabular geometric feature fusion architecture.

---

## Technical Focus & Tools

- **Quant & Modeling:** Python, PyTorch, LightGBM, XGBoost, CatBoost, Differential ML, Stochastic Calculus, Carr-Madan FFT
- **GenAI & Infrastructure:** FAISS, Sentence-Transformers, Google ADK, Amazon Bedrock RAG, Gemini API, NVIDIA NIM, MLflow, FastAPI, Flask, Docker, AWS EC2
- **Data & Tools:** NumPy, Pandas, SciPy, OpenCV, PostgreSQL, Linux / Bash, Git

---

## Contact

- **Kaggle:** [kaggle.com/amanatar](https://www.kaggle.com/amanatar)
- **LinkedIn:** [linkedin.com/in/aman-atar](https://www.linkedin.com/in/aman-atar)
- **GitHub:** [github.com/Amanatar](https://www.github.com/Amanatar)
- **Email:** [ataraman9@gmail.com](mailto:ataraman9@gmail.com)

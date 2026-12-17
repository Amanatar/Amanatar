# Aman Atar

Quantitative ML & Financial Engineering (MScFE, WorldQuant University) | Kaggle Notebooks Master (#30 Worldwide).  
Researching stochastic option pricing, point-in-time econometric risk control, and grounded financial retrieval.  
[Portfolio](https://amanatar.github.io) · [Kaggle](https://www.kaggle.com/amanatar) · [LinkedIn](https://www.linkedin.com/in/aman-atar) · [ataraman9@gmail.com](mailto:ataraman9@gmail.com)

---

## Selected Work

| System | Problem & Method | Verified Result |
| :--- | :--- | :--- |
| **[neural-bates-dml](https://github.com/Amanatar/neural-bates-dml)** | Twin-network Sobolev Differential ML surrogate for 10-D Bates SVJD pricing, 250-path dynamic hedging & Hybrid L-BFGS-B | `-36.0%` OOS Delta RMSE (`1.544 ms` batch), **`-44.5%` hedging Delta MAE** (`121×` vs FFT), **`4.0×–7.6×`** vs Vec2D FFT (`6.1–28.4 bps` Hybrid) |
| **[auditable-regime-aware-agentic-forecasting](https://github.com/Amanatar/auditable-regime-aware-agentic-forecasting)** | Point-in-time ($\mathcal{F}_t$) walk-forward forecasting, online Hamilton HMM & coupled Gibbs–Candès ACI (`TRACE-Fin`) | **`0.956`** `^IRX` Excess Sharpe vs `0.861` Trend / `0.716` B&H, **`11.31%` Max DD**, **`93.30%` stress ACI coverage** (`PSR 0.994`, `0` leaks) |
| **[FinFaithful-RAG](https://github.com/Amanatar/FinFaithful-RAG)** | Zero-API Python SDK & `--strict` CLI (`AuditEngine`, `TableAwareChunker`, `HybridRAGEngine`), SEC 10-K Hybrid RRF + Cross-Encoder + XBRL & decoupled Judge | **`72.2%` HitRate@5**, **`4.43/5.0` Faithfulness**, **`77.8%` Fact Cov**, **`93.9%` citations**, **`2.2%` false abstain** (from `42.2%`), **`100%` traps** |
| **[google-ai-agents-intensive](https://github.com/Amanatar/google-ai-agents-intensive)** | **Alpha Seeker v2.0:** Google ADK + Starlette A2A multi-agent strategy synthesis, strict $\mathcal{F}_t$ slicing & Bailey–López de Prado DSR falsification loop across 11 assets | **`0.895` OOS Sharpe** on ETF rotation (`8.17%` Max DD vs `16.09%` Naive / `20.27%` B&H), **`0.733` Sharpe (`-61.7%` DD)** Mega-Cap |
| **[IRL_Data_Science_-_GenAi_Internship](https://github.com/Amanatar/IRL_Data_Science_-_GenAi_Internship)** | Stateful `CLOSED/OPEN/HALF_OPEN` LLM failover (`Gemini` → `NVIDIA NIM`), Amazon Bedrock RAG & MLflow on AWS EC2 | Stateful circuit breaker (`< 50 ms` CI routing), live `integrate.api.nvidia.com` fallback, centralized 5-model tracking |

---

## Technical Stack

- **Quant & Math:** Stochastic Calculus (Bates SVJD), Carr–Madan FFT, Conformal Prediction (ACI / CQR), Econometrics (GARCH, HAR-RV), Asymmetric Tail Sizing
- **ML & Systems:** Python, PyTorch, LightGBM, scikit-learn, FAISS, BM25, Cross-Encoders, Docker, AWS EC2, MLflow, GitHub Actions CI
- **Optimization:** Sobolev Differential ML, L-BFGS-B Surface Calibration, Optimal Transport (Soft-Sinkhorn), Gârleanu–Pedersen Turnover Control

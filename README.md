# Aman Atar

Quantitative ML & Financial Engineering (MScFE, WorldQuant University) | Kaggle Notebooks Master (#30 Worldwide).  
Researching stochastic option pricing, point-in-time econometric risk control, and grounded financial retrieval.  
[Portfolio](https://amanatar.github.io) · [Kaggle](https://www.kaggle.com/amanatar) · [LinkedIn](https://www.linkedin.com/in/aman-atar) · [ataraman9@gmail.com](mailto:ataraman9@gmail.com)

---

## Selected Work

| System | Problem & Method | Verified Result |
| :--- | :--- | :--- |
| **[neural-bates-dml](https://github.com/Amanatar/neural-bates-dml)** | Twin-network Sobolev Differential ML surrogate for 10-D Bates SVJD option pricing & Hybrid L-BFGS-B calibration | `-36.0%` Delta RMSE, `1.544 ms` CPU batch, `5.7×` crash FFT speedup (`2.14 s / 6.1 bps`) |
| **[auditable-regime-aware-agentic-forecasting](https://github.com/Amanatar/auditable-regime-aware-agentic-forecasting)** | Point-in-time ($\mathcal{F}_t$) walk-forward forecasting & Gibbs–Candès Adaptive Conformal Inference (`TRACE-Fin`) | `1.189` Net Sharpe vs `0.963` B&H, `11.76%` Max DD, `93.60%` stress coverage (`0` leaks) |
| **[FinFaithful-RAG](https://github.com/Amanatar/FinFaithful-RAG)** | SEC EDGAR 10-K Hybrid RRF + Cross-Encoder retrieval, `numeric_verifier.py`, and decoupled LLM-as-a-Judge | `72.2%` HitRate@5, `4.12/5.0` Faithfulness (`89.2%` citations), `100.0%` trap abstention |
| **[IRL_Data_Science_-_GenAi_Internship](https://github.com/Amanatar/IRL_Data_Science_-_GenAi_Internship)** | Production GenAI failover (Gemini HTTP 429 → NVIDIA NIM) on AWS EC2, Amazon Bedrock RAG, and MLflow | `< 50 ms` local failover routing, `0%` session drop, centralized 5-model tracking |

---

## Technical Stack

- **Quant & Math:** Stochastic Calculus (Bates SVJD), Carr–Madan FFT, Conformal Prediction (ACI / CQR), Econometrics (GARCH, HAR-RV), Asymmetric Tail Sizing
- **ML & Systems:** Python, PyTorch, LightGBM, scikit-learn, FAISS, BM25, Cross-Encoders, Docker, AWS EC2, MLflow, GitHub Actions CI
- **Optimization:** Sobolev Differential ML, L-BFGS-B Surface Calibration, Optimal Transport (Soft-Sinkhorn), Gârleanu–Pedersen Turnover Control

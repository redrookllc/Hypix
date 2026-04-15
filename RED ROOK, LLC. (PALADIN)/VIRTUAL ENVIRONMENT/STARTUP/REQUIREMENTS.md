<div align="center">

# Red Trader: Dependencies & Setup

**System Requirements and Installation Guide**

[![Python](https://img.shields.io/badge/Python-3.11-blue.svg)](https://www.python.org/downloads/)
[![PyQt5](https://img.shields.io/badge/PyQt5-5.15+-green.svg)](https://pypi.org/project/PyQt5/)
[![XGBoost](https://img.shields.io/badge/XGBoost-2.0+-orange.svg)](https://xgboost.readthedocs.io/)
[![GPT4All](https://img.shields.io/badge/GPT4All-2.7+-purple.svg)](https://python.langchain.com/docs/integrations/llms/gpt4all)
[![License](https://img.shields.io/badge/License-Proprietary-critical.svg)](#)

---

</div>

> **CRITICAL: Environment Configuration**
> Before installing dependencies, you must use **Python 3.11**. These packages are strictly versioned for 3.11 and must be installed within a virtual environment to prevent path conflicts and dependency corruption. Do not install these globally on your system.

---

## Environment Setup

Follow these steps precisely to ensure the application compiles and operates as expected.

### Step 1: Create the Virtual Environment
After installing Python 3.11, open your terminal and create the dedicated environment:
```powershell
py -3.11 -m venv red_trader
```

Step 2: Activate the Environment (Windows / VS Code)
Navigate to the RED TRADER project directory. In Visual Studio Code, press Ctrl + ~ to open an integrated terminal. Expand the red_trader folder, navigate to Scripts, and execute the activation script:

```powershell
.\red_trader\Scripts\Activate.ps1
```
Note: You should now see (red_trader) prefixed in your terminal prompt, indicating the environment is active.

Step 3: Install Dependencies
With the virtual environment active, install all required packages via the requirements file:

```powershell
pip install -r requirements.txt
```

Step 4: Initialize & Train
Run the setup script. This process will finalize configurations, download necessary model assets, and train the local AI using data4.json:

```powershell
python setup.py
```
Step 5: Launch Red Trader
Once the setup completes successfully, launch the main GUI application:

```powershell
python main.py
```
Getting started
Run the application. The Setup Wizard will launch on first run — complete the profile configuration to initialize the trading terminal, charting layouts, and watchlist features.

Project architecture
Core files produced and used during setup:

- brains.py — The core analytical engine containing AI logic, data analysis pipelines, and predictive calculations.
- data4.json — [DO NOT ALTER] The training data required for the model. Modifying this file will break the training state.
- main.py — Primary executable. Contains the PyQt5 GUI, user interaction logic, and live calculations.
- setup.py — Initialization script responsible for environment validation and model training.
- WEBSITE/ — Directory with UI mockups (dashboard.html, signup.html, about_us.html, contact.html). Visual references for the UI.

---

## System architecture & Project structure:

```
Red Trader/
├── main.py
├── setup.py
├── brains.py
├── requirements.txt
└── .env
```

### Application flow:

```
Launch main.py
     ↓
WelcomeScreen (splash + progress)
     ↓
SetupWizard (2-step onboarding)
     ↓
MainWindow (trading terminal)
     ↓
YFinanceWorker (QThread) → live OHLCV data
     ↓
trading_engine → AI signals
     ↓
Matplotlib canvas → chart rendering
```

### UI component hierarchy:

```
main.py
├── WelcomeScreen          — Splash screen with animated progress bar
├── SetupWizard            — 2-step onboarding dialog
│   ├── Step 1: PieceCard grid (chess piece selection)
│   └── Step 2: Summary + Launch
└── MainWindow             — Core trading terminal
    ├── Chart Panel        — Candlestick + overlays (Matplotlib)
    ├── Signal Panel       — AI BUY/SELL/HOLD output
    ├── Watchlist          — Multi-ticker tracking
    └── Settings Bar       — Timeframe / symbol controls
```

### Data pipeline:

```
User selects symbol + timeframe
     ↓
YFinanceWorker (QThread) fetches OHLCV via yfinance
     ↓
Preprocessing + indicator calculation (50+ indicators)
     ↓
trading_engine_v2 (get_brain_v2) → ensemble model inference
     ↓
Signal generation: BUY / SELL / HOLD + stop-loss / target
     ↓
Matplotlib canvas renders chart → PyQt5 UI update
```

---


## Dependencies

Core Framework & Data APIs

### Core Framework & Data APIs
| Package | Version | Purpose |
|---|---:|---|
| `flask` | `>= 3.0` | Lightweight WSGI web application framework |
| `flask-cors` | `>= 4.0` | Cross-Origin Resource Sharing extension for Flask endpoints |
| `yfinance` | `>= 0.2.40` | Market data retrieval API for historical and live OHLCV data |

### Data Processing & Machine Learning
| Package | Version | Purpose |
|---|---:|---|
| `pandas` | `>= 2.0` | Data manipulation and time-series analysis |
| `numpy` | `>= 1.26` | Numerical computing and array utilities |
| `scikit-learn` | `>= 1.4` | Machine learning algorithms, scaling, and modeling tools |
| `joblib` | `>= 1.3` | Model serialization and lightweight pipelining |
| `xgboost` | `>= 2.0` | Optimized gradient boosting library for pattern recognition |

### Technical Analysis
> Note: Use `talib-binary` for Linux/macOS to avoid C compilation; use `TA-Lib` on Windows.

| Package | Version | Platform | Purpose |
|---|---:|---|---|
| `talib-binary` | `>= 0.4.28` | Linux / macOS | Precompiled TA library (avoids C build) |
| `TA-Lib` | `>= 0.4.28` | Windows | Standard Technical Analysis library wrapper |

### Visualization & Interface
| Package | Version | Purpose |
|---|---:|---|
| `PyQt5` | `>= 5.15` | Qt framework for building the desktop GUI |
| `matplotlib` | `>= 3.7` | Static, animated, and interactive charting (candlesticks, overlays) |
| `plotly` | `>= 5.17` | Interactive, browser-based graphing library for advanced visuals |
| `qtsawesome` | `>= 1.2` | Icon pack & font helpers for Qt (improves UI iconography) |

### Local AI Integration
| Package | Version | Purpose |
|---|---:|---|
| `gpt4all` | `>= 2.7` | Local LLM inference engine for on-device AI processing |

### Optional Integrations
| Package | Version | Purpose |
|---|---:|---|
| `MetaTrader5` | `>= 5.0` | Integration with MetaTrader 5 for live broker execution (optional) |

---

### Installation Tips
- To install all required packages:

```bash
pip install -r requirements.txt
```
- To include MetaTrader5 support, uncomment the `MetaTrader5` line in `requirements.txt` before running the command above.
- If you target Linux/macOS and want to avoid compiling TA-Lib from source, prefer `talib-binary` in `requirements.txt`.

---

## License

© 2025 Red Rook, LLC. All Rights Reserved.

---

<div align="center">

**Version 1.0.0** • Built with Love, Python, PyQt5, and TensorFlow

*Powered by orca-mini-3b · gradient boosting · pattern recognition*

Last Updated: March 28, 2026

</div>
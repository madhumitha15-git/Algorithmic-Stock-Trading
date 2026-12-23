# Algorithmic Stock Trading Using Deep Reinforcement Learning

## Overview

This project explores automated stock trading using **Deep Reinforcement Learning (DRL)**. It uses the FinRL framework to train intelligent trading agents that learn trading strategies from historical market data.

The workflow covers market data collection, preprocessing, technical indicator generation, DRL model training, and backtesting. Multiple reinforcement learning algorithms are used to study and compare trading strategies.

The project is intended for educational purposes, experimentation, and research in quantitative finance.

## Key Features

- Historical stock market data collection and preprocessing.
- Technical indicator generation for market analysis.
- Deep Reinforcement Learning-based trading strategies.
- Training and evaluation of multiple DRL agents.
- Portfolio simulation and automated trading decisions.
- Backtesting against benchmark strategies.
- Performance comparison using financial metrics.

## Tech Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Reinforcement Learning | Deep Reinforcement Learning |
| Framework | FinRL |
| DRL Algorithms | A2C, DDPG, PPO, TD3, SAC |
| RL Library | Stable-Baselines3 |
| Data Processing | Pandas, NumPy |
| Data Source | Yahoo Finance |
| Visualization | Matplotlib |

## Project Workflow

### 1. Data Collection and Preprocessing

- Download historical stock market data.
- Process stock prices and trading volumes.
- Generate technical indicators such as MACD, RSI, and moving averages.
- Prepare training and trading datasets.

### 2. DRL Agent Training

Train reinforcement learning agents using historical market data.

The algorithms include:

- A2C – Advantage Actor-Critic
- DDPG – Deep Deterministic Policy Gradient
- PPO – Proximal Policy Optimization
- TD3 – Twin Delayed Deep Deterministic Policy Gradient
- SAC – Soft Actor-Critic

### 3. Backtesting

Evaluate trained agents using historical trading data and compare their performance against benchmark strategies.

The evaluation includes portfolio performance and risk-related metrics.

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/Algorithmic-Stock-Trading.git
cd Algorithmic-Stock-Trading
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

Activate it on Linux or macOS:

```bash
source venv/bin/activate
```

### 3. Install Dependencies

If using the FinRL source repository:

```bash
git clone https://github.com/AI4Finance-Foundation/FinRL.git
cd FinRL
pip install -e .
```

## Running the FinRL Stock Trading Tutorial

The following commands correspond to the FinRL 2026 stock trading tutorial.

### Step 1: Data Download and Preprocessing

```bash
python examples/FinRL_StockTrading_2026_1_data.py
```

This step downloads stock market data, generates technical indicators, and prepares training and trading datasets.

### Step 2: Train DRL Agents

```bash
python examples/FinRL_StockTrading_2026_2_train.py
```

This step trains the five DRL agents using Stable-Baselines3.

### Step 3: Backtesting

```bash
python examples/FinRL_StockTrading_2026_3_Backtest.py
```

This step evaluates the trained agents and compares their performance against Mean Variance Optimization (MVO) and the Dow Jones Industrial Average (DJIA) index.

*Note: These commands are from the FinRL tutorial. They require the corresponding FinRL repository and example scripts.*

## Performance Evaluation

Trading strategies can be evaluated using:

- Cumulative Returns
- Sharpe Ratio
- Maximum Drawdown
- Portfolio Value
- Benchmark Performance Comparison

These metrics help assess both returns and risk.

## Future Enhancements

- Hyperparameter optimization for DRL agents.
- Additional portfolio risk management techniques.
- Comparison of different trading strategies.
- Interactive trading performance dashboard.
- Paper trading integration.

## Disclaimer

This project is intended for educational and research purposes only. It does not provide financial advice or guarantee trading profits. Historical performance does not guarantee future results.

## Acknowledgements

- [FinRL – AI4Finance Foundation](https://github.com/AI4Finance-Foundation/FinRL)
- [Stable-Baselines3](https://github.com/DLR-RM/stable-baselines3)
- [Yahoo Finance](https://finance.yahoo.com/)

FinRL is an open-source framework distributed under the MIT License. Refer to the original repository for its license, citation, and contribution guidelines.

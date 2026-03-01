# Reinforcement Learning Trading Agent

A Deep Q-Learning–based trading agent implemented in pure Python using PyTorch. This project demonstrates how reinforcement learning can be applied to financial market simulation within a fully self-contained environment using synthetic data.


## 1. Project Overview

This project presents a complete implementation of a trading system powered by **Deep Q-Networks (DQN)**. The system includes:

* A custom-built trading environment
* Synthetic financial time series generated via Geometric Brownian Motion (GBM)
* A PyTorch-based neural network for value approximation
* Experience replay and epsilon-greedy exploration
* Portfolio tracking and performance visualization

The implementation is designed for educational and experimental purposes, with no dependency on external financial APIs or datasets.

<img width="389" height="139" alt="Screenshot_1" src="https://github.com/user-attachments/assets/4b12cf59-c4f3-4814-b6a9-f0875a3c343b" />
<img width="640" height="480" alt="Figure_1" src="https://github.com/user-attachments/assets/9dc15c34-64bc-4c56-93e1-7bba3fd4ed29" />
<img width="640" height="480" alt="Figure_2" src="https://github.com/user-attachments/assets/43805e1a-6ae8-4b35-8318-15d87fca3cb9" />
<img width="640" height="480" alt="Figure_3" src="https://github.com/user-attachments/assets/74b94b35-3331-46af-b192-069645222c6a" />
<img width="640" height="480" alt="Figure_4" src="https://github.com/user-attachments/assets/9bff40b4-eeb5-45a0-99f1-368191ae560b" />

## 2. System Architecture

### 2.1 Custom Trading Environment

The environment simulates a simplified financial market with:

* Rolling return windows as state representation
* Discrete actions:

  * **Hold**
  * **Buy**
  * **Sell**
* Transaction costs
* Portfolio value tracking
* Reward calculation based on portfolio performance

The environment follows reinforcement learning conventions and can be easily extended to more advanced market dynamics.


### 2.2 Deep Q-Network (DQN)

The agent is implemented using **PyTorch**, featuring:

* A feedforward neural network
* Experience replay buffer
* Epsilon-greedy exploration strategy
* Target value estimation using Q-learning

The DQN approximates the optimal action-value function for trading decisions under uncertainty.


### 2.3 Synthetic Market Data

Price data is generated using **Geometric Brownian Motion**, a widely used stochastic model in financial mathematics.

This approach ensures:

* Full reproducibility
* No reliance on external APIs
* Controlled experimentation


### 2.4 Visualization

The project uses **Matplotlib** to generate independent pop-up windows displaying:

* Simulated price series
* Portfolio equity curve
* Training reward curve
* Action distribution statistics

Each plot opens in a separate interactive window for clarity.


## 3. Installation and Setup

### Step 1: Fork the Repository

Fork this repository on GitHub to your personal account.

### Step 2: Clone Your Fork

```bash
git clone https://github.com/<your-username>/<repo-name>.git
```

### Step 3: Install Dependencies

```bash
pip install numpy torch matplotlib
```

### Step 4: Run the Trading Agent

```bash
python rl_trading_agent_pure.py
```

After execution, training will begin, and graphical results will appear in separate pop-up windows.


## 4. Core Concepts

This project integrates several important topics in machine learning and quantitative finance:

* **Reinforcement Learning**
* **Deep Q-Network**
* **Geometric Brownian Motion**
* **Financial Market**
* **Portfolio (Finance)**

Readers are encouraged to explore these foundational areas to deepen their understanding.


## 5. Educational Objectives

This project is intended to:

* Demonstrate the practical implementation of DQN
* Illustrate how reinforcement learning interacts with financial simulations
* Provide a baseline for further research and experimentation
* Serve as a starting point for advanced trading system development


## 6. Future Improvements

Potential extensions include:

* Integration of real financial datasets
* More advanced network architectures (e.g., LSTM-based agents)
* Risk-adjusted reward functions
* Multi-asset portfolio management
* Advanced exploration strategies (Double DQN, Dueling DQN)

## 7. Related topics to explore
- [Reinforcement Learning (Wikipedia)](https://en.wikipedia.org/wiki/Reinforcement_learning)
- [Deep Q-Network (Wikipedia)](https://en.wikipedia.org/wiki/Deep_Q-network)
- [Geometric Brownian Motion (Wikipedia)](https://en.wikipedia.org/wiki/Geometric_Brownian_motion)
- [Financial Markets (Wikipedia)](https://en.wikipedia.org/wiki/Financial_market)
- [Portfolio (Finance) (Wikipedia)](https://en.wikipedia.org/wiki/Portfolio_(finance))


## 8. License

This project is provided for educational and research purposes. You are free to fork, modify, and experiment with the code.

## 👤 Author

**HOSEN ARAFAT**  

**Software Engineer, China**  

**GitHub:** https://github.com/arafathosense

**Researcher: Artificial Intelligence, Image Computing, Image Processing, Machine Learning, Deep Learning, Computer Vision**

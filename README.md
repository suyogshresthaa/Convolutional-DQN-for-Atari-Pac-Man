# Deep Reinforcement Learning for Atari Pac-Man Using Convolutional Deep Q-Networks (DQN)

## Project Overview

This project implements a Deep Reinforcement Learning agent capable of learning to play Atari Ms. Pac-Man using a Convolutional Deep Q-Network (DQN). The model is trained directly from visual game frames using reinforcement learning techniques such as experience replay, epsilon-greedy exploration, and target network stabilization.

The project demonstrates how convolutional neural networks can extract meaningful spatial information from raw pixel input and learn optimal gameplay strategies through trial-and-error interaction with the environment.

---

# Features

- Deep Q-Learning (DQN) implementation
- Convolutional Neural Network (CNN) for visual feature extraction
- Atari Ms. Pac-Man environment integration
- Experience replay memory buffer
- Epsilon-greedy exploration strategy
- Target network stabilization
- Reward-based learning
- PyTorch implementation
- Frame preprocessing and normalization
- Training visualization and performance monitoring

---

# Deep Q-Learning Overview

Deep Q-Learning is a reinforcement learning algorithm that combines Q-Learning with deep neural networks. Instead of using a traditional Q-table, the algorithm approximates Q-values using a neural network capable of handling high-dimensional inputs such as images.

The agent interacts with the environment by:
1. Observing the current game state
2. Selecting an action
3. Receiving a reward
4. Observing the next state
5. Updating the network to improve future decisions

Over time, the model learns policies that maximize cumulative future rewards.

---

# Neural Network Architecture

The model uses a Convolutional Neural Network (CNN) to process Atari game frames.

## Architecture Components

### Convolutional Layers
- Extract spatial features from game frames
- Detect patterns such as walls, ghosts, pellets, and movement behavior

### Fully Connected Layers
- Convert extracted features into Q-values
- Predict expected future rewards for each possible action

### Output Layer
- Produces one Q-value per valid action in the environment

This architecture allows the agent to learn directly from raw visual input without manual feature engineering.

---

# Reward Strategy

The agent learns using rewards provided by the game environment.

## Positive Rewards
- Collecting pellets
- Collecting fruits
- Increasing score
- Surviving longer

## Negative Outcomes
- Losing a life
- Poor gameplay decisions
- Inefficient movement patterns

The objective is to maximize cumulative future rewards over time.

---

# Installation

## Clone the Repository

```bash
git clone https://github.com/suyogshresthaa/Convolutional-DQN-for-Atari-Pac-Man.git
cd Convolutional-DQN-for-Atari-Pac-Man
```

---

# Install Dependencies

```bash
pip install -r requirements.txt
```

---

# Running the Project

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open the notebook file and run the cells sequentially.

---

# Training Process

The training pipeline includes:

1. Environment initialization
2. Frame preprocessing
3. Action selection using epsilon-greedy policy
4. Reward collection
5. Experience replay sampling
6. Neural network optimization
7. Target network updates

Training continues over multiple episodes until the agent improves gameplay performance.

---

# Future Improvements

Potential future enhancements include:

- Double DQN implementation
- Dueling DQN architecture
- Prioritized experience replay
- Model checkpoint saving/loading
- Hyperparameter tuning
- GPU optimization
- Multi-step learning
- Training visualization dashboard

---

# Project Structure

```text
project-root/
│
├── Convolutional_Q_Learning_Pac_Man.ipynb
├── requirements.txt
└── README.md
```

---

# License

This project is intended for educational purposes.

---

# Author

Suyog Shrestha
Knox College - 2027
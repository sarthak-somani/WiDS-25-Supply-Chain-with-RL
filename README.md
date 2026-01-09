# WiDS 2025 - Geopolitical Supply Chain Analysis with Reinforcement Learning

This repository contains my work for the **Winter in Data Science (WiDS) 2025** project, focusing on **Reinforcement Learning** applications in supply chain optimization and geopolitical analysis.


## Assignment 1: Tabular RL Methods

- **Q-Learning**: Off-policy temporal difference learning
- **SARSA**: On-policy temporal difference learning
- Exploration vs. exploitation tradeoffs (ε-greedy strategies)
- Convergence properties and update rules
- Performance comparison between on-policy and off-policy methods

### Key Learnings
- Understanding the Bellman equation and value iteration
- Trade-offs between exploration and exploitation
- Impact of learning rate and discount factor on convergence
- Differences in behavior between Q-Learning (greedy) and SARSA (exploratory)

## Assignment 2: Deep RL with PPO

- **Custom Gymnasium Environments**: Building environments from scratch
- **Proximal Policy Optimization (PPO)**: State-of-the-art policy gradient method
- **Observation/Reward Normalization**: Stabilizing training with VecNormalize
- **Physics-based Simulation**: Implementing bicycle model kinematics
- **Reward Engineering**: Designing reward functions for complex behaviors

### Implementation: Annulus Car Driving

Created a custom autonomous driving environment where an agent learns to:
- Navigate a circular track (annulus shape) without crashing
- Control both steering and throttle simultaneously
- Maintain optimal speed while staying centered on the track

#### Technical Components

**Custom Environment (`AnnulusCarEnv`)**
- **Observation Space**: `[radius, velocity, heading_error]`
- **Action Space**: `[steering, throttle]` (continuous control)
- **Physics Engine**: Bicycle model with drag simulation
- **Reward Function**: Multi-objective optimization
  - Speed reward (encourages forward motion)
  - Stall penalty (prevents parking behavior)
  - Centering reward (track positioning)
  - Smoothness penalty (control stability)

### Key Learnings
- Importance of **reward shaping** in guiding agent behavior
- **Normalization is critical** for deep RL with large observation values
- **Vectorized environments** improve training efficiency
- Debugging RL agents requires careful observation space design
- Handling action shape mismatches between training and evaluation


## Author

**Sarthak Somani, Economics - IIT Bombay**

**Guide: Adarsh Prajapati**

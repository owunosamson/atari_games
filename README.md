# Welcome to Atari Games AI
***

## Task
The goal of this project is to build intelligent agents capable of playing Atari-style games using **Deep Reinforcement Learning**.

Traditional approaches like Q-tables fail in complex environments such as Atari games due to:
- Large state spaces (especially pixel-based inputs)
- High variability in game dynamics
- Delayed rewards

The challenge is to design models that can **learn optimal behavior from experience**, without being explicitly programmed.

## Description
This project implements **Deep Q-Networks (DQN)** to train agents across three different environments with increasing complexity:

**CartPole** — A simple control problem used to understand RL fundamentals  
**Space Invaders** — Introduces visual input and more complex gameplay  
**Pacman** — A challenging environment with multiple objectives and sparse rewards  

### Approach
- Used **Reinforcement Learning (RL)** to enable learning through interaction  
- Implemented **Deep Q-Networks (DQN)** to approximate Q-values  
- Applied **experience replay** to stabilize learning  
- Used **epsilon-greedy strategy** for exploration vs exploitation  
- Integrated **Convolutional Neural Networks (CNNs)** for image-based environments  

The agents improve over time by maximizing cumulative rewards through repeated gameplay.

## Installation
Clone the repository
git clone https://github.com/your-username/atari-ai.git
cd atari-ai
python -m venv venv
source venv/bin/activate   # On Windows: venv\Scripts\activate

## Usage
Run each model independently depending on the environment:

CartPole
python cartpole.py
Space Invaders
python space_invaders.py
Pacman
python pacman.py

./my_project argument1 argument2
```

### The Core Team


<span><i>Made at <a href='https://qwasar.io'>Qwasar SV -- Software Engineering School</a></i></span>
<span><img alt='Qwasar SV -- Software Engineering School's Logo' src='https://storage.googleapis.com/qwasar-public/qwasar-logo_50x50.png' width='20px' /></span>

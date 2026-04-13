Car Racing RL Project: 
Gymnasium & DQN
This project explores the application of Reinforcement Learning (RL) to the "Car Racing v2" environment from Gymnasium. The objective is to train an autonomous agent to navigate a race track using Deep Q-Networks (DQN).

🏎️ Project OverviewCourse: DAAN 572 - Reinforcement Learning

Institution: Penn State School of Graduate Professional Studies (MPS in AI)
Author: Daniel Keys (djk6298@psu.edu)
Date: March - April 2023

Research Goal:
The primary goal is to evaluate how training affects the performance of a car in a discrete action space. We prioritize finding the optimal path to complete the circuit over safety or staying on the track (unless it results in terminal failure).

🛠️ Environment Specifications
We utilize the Gymnasium CarRacing-v2 environment with the following parameters:
Observation Space: $96 \times 96$ RGB image (raw pixel data).
Action Space (Discrete): 1. Do Nothing2. Steer Left3. Steer Right4. Gas5. Brake
Reward System:$-0.1$ for every frame elapsed (encourages speed).$+1000/N$ for each of the $N$ track tiles visited.$-100$ penalty for running off the map.
Terminal State: All tiles visited or car leaves the map.

🧠 Methodology: 
DQN ApproachWhile standard Q-Learning works for smaller state spaces, the high-dimensionality of $96 \times 96$ pixel inputs requires a Deep Q-Network (DQN).Mathematical FoundationThe agent aims to maximize the expected return $G_t$ using the Bellman Equation:$$V(s) = \max_a \left( R(s,a) + \gamma \sum_{s'} P(s'|s,a) V(s') \right)$$
In this project, we utilize:
Optimizer: Adam (Stochastic Gradient Descent with momentum).
Policy: Boltzmann Q Policy for exploration.Memory: 
Sequential Memory (RingBuffers) to store experience for replay.

📊 Experiments & ResultsModel Comparisons:
We compared a baseline "Random Play" agent against two distinct DQN architectures.ModelArchitectureAvg RewardObservationsRandomN/A$-55.52$Stagnant performance; baseline.Model 11 Conv Layer, 216 Dense$-58.15$Performed worse than random; underfit.Model 23 Conv Layers, 512 Dense$-58.09$Showed upward trend; highest test score of 47.29.Implementation ProgressModel 1 used a high learning rate ($0.1$) which proved too "swingy."Model 2 incorporated deeper "vision" (3 CNN layers) and a lower learning rate ($0.001$), leading to more stable learning and better feature extraction from the track images.

🔧 Technologies Used
Gymnasium: Environment simulation.
Keras / TensorFlow: Neural network construction (the agent's "brain").
Keras RL2: RL agent wrapper and memory management.
Google Colab: Training and execution environment.

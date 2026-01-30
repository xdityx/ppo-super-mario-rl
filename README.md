# PPO-based Recurrent RL Agent for Super Mario Bros

## Overview

This repository is a **learning-focused fork** of an existing open-source implementation of a Proximal Policy Optimization (PPO) agent for *Super Mario Bros*.

The purpose of this project is **educational** — to study how modern reinforcement learning algorithms like PPO are implemented end-to-end in practice, including environment interaction, experience storage, and neural network policies.

I do **not** claim authorship of the original implementation. All credit for the core algorithm and architecture goes to the original contributors.

---

## Motivation

My primary focus is **applied machine learning and ML systems**, but I explored reinforcement learning to better understand:

* How **policy-gradient methods** differ from supervised learning
* How training loops work in **online / feedback-driven systems**
* How instability in learning is handled in practice (clipping, normalization, entropy regularization)
* How experience is collected using **parallel environments**

This project helped me build intuition around sequential decision-making and complex training pipelines rather than RL theory or mathematical derivations.

---

## High-Level Approach

The agent is trained using **Proximal Policy Optimization (PPO)** with a **recurrent neural network policy**:

* **CNN encoder** for visual state inputs
* **GRU-based recurrence** to handle partial observability
* **Actor-Critic architecture** for policy and value estimation
* **Parallel environment rollouts** for faster experience collection

PPO is used for its relatively stable training behavior compared to older policy-gradient approaches.

---

## Project Structure

```
.
├── agent.py          # PPO agent and update logic
├── policy.py         # Recurrent (CNN + GRU) policy network
├── experience.py     # Experience storage and GAE computation
├── environment.py    # Mario environment wrappers and multiprocessing
├── arguments.py      # Hyperparameters and CLI arguments
├── train.py          # Training loop
├── run.py            # Run a trained agent
├── requirements.txt  # Dependencies
```

---

## Training Details (High-Level)

* **Algorithm:** Proximal Policy Optimization (PPO)
* **Value Estimation:** Generalized Advantage Estimation (GAE)
* **Observation Space:** Processed game frames (grayscale, resized)
* **Action Space:** Discrete Mario controller actions
* **Parallel Environments:** Multiprocessing-based rollout collection

Most hyperparameters follow commonly used PPO defaults. Only limited tuning was performed due to compute constraints.

---

## What I Learned

Through this project, I gained hands-on understanding of:

* End-to-end RL training pipelines
* Differences between offline ML and online learning setups
* The role of recurrence in partially observable environments
* Practical challenges of training instability and exploration

---

## Limitations

* This is **not** a from-scratch RL implementation
* The project focuses on implementation understanding, not theory
* Training is computationally expensive and not fully optimized

---

## Acknowledgements

This repository is based on prior open-source work. All credit for the original implementation belongs to the original authors and contributors.

---

## Disclaimer

This project is maintained as a **learning artifact** and is not intended to represent deep expertise in reinforcement learning or PPO theory.

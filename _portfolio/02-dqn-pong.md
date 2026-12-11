---
title: "Deep Q-learning for CartPole and Pong"
excerpt: "From-scratch PyTorch re-implementation of DeepMind's DQN. The agent learns Pong from raw pixels and wins 10/10 evaluation games 21–0. *Python, PyTorch, Gymnasium*"
collection: portfolio
---

A re-implementation of the algorithm from DeepMind's *Human-level control through deep
reinforcement learning* paper, trained first on CartPole and then on Atari Pong.

- Convolutional Q-network on stacked 84×84 frames, experience replay, ε-greedy exploration and a target network
- 5,000 training episodes (about 9 hours on a GPU); the greedy agent won 10 out of 10 evaluation games 21–0
- Debugged a target-update bug that was off by a factor of 40,000, and added checkpointing after a cloud runtime cut off a training run

**Stack:** Python, PyTorch, Gymnasium (ALE), NumPy, OpenCV · [Code and report on GitHub](https://github.com/veikkakukko/DQN-for-CartPole-and-Pong)

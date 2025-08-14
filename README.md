# RL Snake Game Final Project Deliverable  
**Group 14 – GitHub Repository** 

##Final Project Report 
https://f-mustafa.github.io/rl-snake-game/Reports/ECS170_FinalProject_14_Report/ECS170_FinalProject_14.html

### Group Members  
Shrinidhi Prasanna · Ayse (Aisha) Erel · Imen Belhadj · Fatima Mustafa · Saniya Kotwal · Kamyar Alishahi  

---

## Introduction  
The objective of this project was to develop reinforcement learning (RL) agents capable of navigating and mastering the classic Snake game. We explored two approaches:  

- **Part I – Deep Q-Learning (DQL):** Built on foundational Snake + DQL code, modified with new environments and reward structures.  
- **Part II – Q-Learning (QL):** Implemented a Q-Learning agent without neural networks, testing its performance across environments, including board size variations.  

By adjusting parameters such as reward/punishment values, fruit size, obstacles, special elements, and board dimensions, we evaluated agent performance across multiple conditions.  

---

## Background  
Reinforcement learning trains agents by rewarding desired outcomes (e.g., fruit collection) and penalizing undesired ones (e.g., collisions).  
- **Deep Q-Learning:** Uses a neural network to approximate Q-values.  
- **Q-Learning:** Uses a Q-table to directly update Q-values for state-action pairs.  

This project compares these methods to observe differences in performance, training efficiency, and adaptability across environments.  

---

## Project Models  

### Part I: Deep Q-Learning  
- **Model 1A:** Larger fruit with varied rewards.  
- **Model 1B:** Stationary obstacles (1–4).  
- **Model 1C:** Moving obstacle + special element (temporary invulnerability).  

### Part II: Q-Learning  
- **Model 2A:** Q-Learning agent applied to the base Snake game.  
- **Model 2B:** Novel environment with Markov Decision Process.  
- **Model 2C:** Board size variations (small, large, square).  

---

## Methodology  
- Adjusted **game.py** for board/environment modifications.  
- Adjusted **agent.py** for RL algorithms (DQL vs QL).  
- Used metrics such as **average reward, success rate, training efficiency, and policy entropy** to measure agent performance.  
- Compared results over **100–200 iterations** (and up to 1000 for Model 2B).  

---

## Key Findings  

### Deep Q-Learning (Part I)  
- Larger fruits increased reward but did not always improve learning efficiency.  
- More obstacles significantly reduced performance, requiring longer training.  
- Special elements introduced tradeoffs in prioritization (fruit vs. power-ups).  

### Q-Learning (Part II)  
- **Model 2A:** Baseline results: high score 77, average 20.8 after 200 games.  
- **Model 2B:** MDP environment improved with more training; decreasing ε produced better policies.  
- **Model 2C (Board Size):**  
  - Very small boards (160x120) → poor performance (avg. 2.45).  
  - Larger boards (800x600) → better long-term learning but slower training.  
  - Square boards (600x600) → efficient navigation with higher performance.  

---

# CS-370-Treasure-Hunt-Game

This repository contains my final project for the class CS 370 - Current/Emerging Trends in CS

In this project, I was given a partially completed deep Q-learning framework designed to train an agent (the pirate) to navigate a maze and reach a treasure. The provided code included the environment setup (`TreasureMaze`), the experience replay system (`GameExperience`), the neural network model, and supporting methods such as `reset()`, `observe()`, `act()`, and `completion_check()`. Additionally, I was given a pseudocode to guide the logic of the Q-training algorithm.

My main responsibility was to complete the Q-training loop within the `qtrain` function. I implemented the episode and epoch logic, including resetting the environment at random starting locations, selecting actions using an epsilon-greedy strategy, storing experiences in replay memory, training the neural network using sampled experiences, and tracking wins and losses to compute the win rate. I also added logic to update the target network periodically and adjust the exploration rate (epsilon) over time. Finally, I implemented stopping conditions to determine when the model had achieved a consistent and verified solution using the `completion_check()` function.

## What Computer Scientists Do and Why It Matters

Computer scientists design, analyze, and implement systems that solve complex problems. In this project, the problem was teaching an agent how to make optimal decisions in an uncertain environment using reinforcement learning. This type of work matters because similar techniques are used in real-world applications such as robotics, autonomous vehicles, game AI, and decision-making systems. By developing algorithms that learn from experience, computer scientists help create systems that can adapt, optimize performance, and operate without constant human intervention.

## How I Approach a Problem as a Computer Scientist

I approached this problem by breaking it down into smaller, manageable components and doing a lot of research as it was my first time building something like this. I relied on the provided pseudocode to understand the intended flow and then located each step to the appropriate methods in the existing classes. I monitored metrics such as loss and win rate, and adjusted parameters like exploration rate and target network updates to improve learning stability. This approach reflects how computer scientists analyze requirements, implement solutions, and refine them based on observed results.

## Ethical Responsibilities to the End User and the Organization

As a computer scientist, I have an ethical responsibility to ensure that systems behave reliably, transparently, and safely. In the context of this project, that meant verifying that a 100% win rate was not misleading by using the `completion_check()` function to ensure consistent success rate. More broadly, this principle applies to real-world systems where incorrect or biased results could cause harm. Developers must validate their models, avoid false confidence in performance metrics, and ensure that users and organizations can trust the outcomes produced by intelligent systems.

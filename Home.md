# 1.1 Motivation

In contemporary society, Artificial Intelligence is used to tackle scientific and real-world challenges. Because of the game’s non-transparent game state, real-time mechanisms, and huge
action area, StarCraft II is seen as a ”grand challenge” for AI research. As a result, such an
AI may investigate and assess the current state of artificial intelligence development. For example, AlphaStar, an AI that used supervised learning and reinforcement learning to play this game,
demonstrates the possibility of combining supervised learning and reinforcement learning to solve
complex problems. However, AlphaStar fails to demonstrate interpretability in its decision mak-
ing, which is a significant disadvantage given that many AI problems require interpretability and
certainty to satisfy ethical and security concerns. As a result, our implementation of this AI,
which can both solve complex problems and preserve interpretability, would serve as a model for
the industry. Extending the idea from AI games, this initiative will aid many other businesses
such as military defense, energy distribution, and autonomous driving networks.

# 1.2 Project Objective
The objective is to design artificial intelligence that can determine its own way of building
troops, deploying tactics, and maximizing combat performance to increase the probability of
winning in the game StarCraft II. Simultaneously, the AI should show interpretability of the decision-making process throughout the game.

# 1.3 Block Diagram
The proposed solution is a rule-based AI that has integrated some deep learning components.
The software architecture design diagram is shown in Figure 1. As the block diagram shows, we
will implement the Sharpy-sc2 Framework, Scouting Manager, Build Order Manager, and Unit
Control Manager subsystem

![BlockDiagram](https://github.com/e35zhang/FYDP-SC2-AI/blob/main/BlockDiagramWhiteBackground.png)
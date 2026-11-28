# aisr-lab-500122667
# CSAI4014 — Algorithms for Intelligent Systems and Robotics Laboratory

## Student Details

**Name:** Khushi Pathak  
**SAP ID:** 500122667  
**Batch:** 4  
**Course:** CSAI4014 — Algorithms for Intelligent Systems and Robotics  
**Programme:** B.Tech Computer Science and Engineering  
**University:** UPES, Dehradun  
**Academic Year:** 2026–27  

---

## About This Repository

This repository contains the implementations, experimental results, plots, observations, and supporting files for the laboratory experiments performed as part of **CSAI4014 — Algorithms for Intelligent Systems and Robotics**.

The experiments cover signal processing, search algorithms, optimization, reinforcement learning, neural networks, mobile robot simulation, and cross-embodiment robotic manipulation.

---

## Laboratory Experiments

### Experiment 1 — Time and Frequency Domain, and the Pendulum

Study of sampled signals in the time and frequency domains using the Fast Fourier Transform (FFT), including aliasing and spectral leakage. The experiment also investigates the nonlinear dynamics of an undamped and damped pendulum.

### Experiment 2 — The Eight Queens Problem

Implementation and comparison of generate-and-test and backtracking approaches for solving the N-Queens constraint satisfaction problem.

### Experiment 3 — Breadth-First and Depth-First Search

Implementation of BFS and DFS for maze navigation and comparison in terms of path length, cells expanded, frontier size, and path validity.

### Experiment 4 — Hill Climbing

Application of hill climbing to the Eight Queens Problem, including analysis of local optima and evaluation of random-restart hill climbing.

### Experiment 5 — Reinforcement Learning: Tabular Q-Learning

Implementation of tabular Q-learning in a GridWorld environment, analysis of different exploration rates, and extraction of the learned greedy navigation policy.

### Experiment 6 — A Simple Neural Network

Implementation of a two-layer neural network using NumPy and backpropagation to solve the XOR problem, including analysis of learning rates, convergence, and the learned decision boundary.

### Experiment 7 — Mobile Robot Simulation in Webots: Reactive Swarm and Lidar Navigation

Simulation of an e-puck robot swarm using Braitenberg reactive obstacle avoidance and a Pioneer 3-DX robot using lidar-based follow-the-gap navigation in Webots.

### Experiment 8 — Cross-Embodiment Transfer of a Manipulation Skill

Investigation of manipulation-skill transfer between different robotic arms in PyBullet using joint-space transfer, task-space control, behaviour cloning, and multi-embodiment learning.

---

## Repository Structure

```text
aisr-lab-500122667/
│
├── README.md
│
├── exp01-signals/
│   ├── exp01.ipynb
│   └── figs/
│
├── exp02-queens/
│   ├── exp02.ipynb
│   └── figs/
│
├── exp03-search/
│   ├── exp03.ipynb
│   └── figs/
│
├── exp04-hillclimb/
│   ├── exp04.ipynb
│   └── figs/
│
├── exp05-rl/
│   ├── exp05.ipynb
│   └── figs/
│
├── exp06-neural/
│   ├── exp06.ipynb
│   └── figs/
│
├── exp07-webots/
│   ├── controllers/
│   ├── runs/
│   ├── figs/
│   ├── analysis/
│   └── NOTES.md
│
└── exp08-xembody/
    ├── xembody/
    ├── experiments/
    ├── exercises/
    ├── results/
    └── NOTES.md
```

---

## Software and Tools

The laboratory experiments use the following tools and libraries:

- Python 3
- NumPy
- SciPy
- Matplotlib
- Pandas
- Google Colab / Jupyter Notebook
- Webots R2025a
- PyBullet
- Git and GitHub

Experiments 1–6 were implemented primarily using Python numerical and visualization libraries. Experiment 7 uses Webots for mobile robot simulation, while Experiment 8 uses PyBullet for robotic manipulation and cross-embodiment transfer experiments.

---

## Hardware / Platform

**Platform:** macOS  
**Processor:** Apple M5 (Apple Silicon)

Software versions used for individual experiments are documented in the laboratory report and experiment notes.

---

## Reproducibility

Random seeds are fixed where applicable to improve reproducibility. Experimental measurements, tables, and figures are generated from the corresponding code and simulation runs.

For Experiments 7 and 8, relevant commands, configuration information, and run details are provided in the corresponding `NOTES.md` files.

---

## Reference Material and AI Assistance

Reference material and AI-assisted tools were used for understanding concepts, implementation guidance, debugging, and report organization.

**ChatGPT (OpenAI)** was used for:
- Conceptual explanations
- Algorithm and code guidance
- Debugging assistance
- Experimental procedure clarification
- Report organization and interpretation of results

**Antigravity** was used as a coding assistant for implementation support, particularly for the PyBullet cross-embodiment experiment.

All experimental outputs included in the laboratory report are based on executed code and simulation runs. The submitted code is intended to be understood, explained, and modified by the student.

---

## Author

**Khushi Pathak**  
SAP ID: **500122667**  
Batch: **4**  
UPES, Dehradun  

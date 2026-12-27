# Assignment 2: MDPs and Dynamic Programming for Stochastic Warehouse Robot Navigation

Course GOOP 3210, Reinforcement Learning for Big Data, Astana IT University

**Student:** Gulnaz Moldagaliyeva, group BDA-2407, ID 241246

**Repository:** https://github.com/qasholiq/rl-assignment2-241246

## Configuration (seed 241246)
N = 6, N_OBST = 10, N_HAZ = 4, SLIP = 0.3, GAMMA = 0.95, HAZARD_REWARD = -30, theta = 1e-8

## Contents
| File | Description |
|---|---|
| `Assignment2_RL_241246.ipynb` | Executed notebook with all six tasks |
| `Assignment2_Report_Moldagaliyeva_241246.pdf` | Report |
| `figures/` | Figures produced by the notebook |
| `results.json` | Numbers for Table 1 and Table 2 |
| `requirements.txt` | Python packages |

## How to run
```bash
pip install -r requirements.txt
jupyter notebook Assignment2_RL_241246.ipynb
```
Then choose "Restart and Run All". In Google Colab, upload the notebook and choose "Run all".

## Main results
| Method | Environment | Sweeps | V(start) | Success |
|---|---|---|---|---|
| Random policy | Warehouse | 392 | -37.3701 | 0.059 |
| Policy iteration | Warehouse | 1568 (4 iterations) | 0.2639 | 0.665 |
| Value iteration | Warehouse | 392 | 0.2639 | 0.665 |
| Policy iteration | FrozenLake 8x8 | 1329 (3 iterations) | 0.4146 | 0.870 |
| Value iteration | FrozenLake 8x8 | 516 | 0.4146 | 0.870 |

## AI use
An AI assistant (Claude by Anthropic) was used to help prepare this assignment.

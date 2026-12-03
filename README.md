
# Foundations of Artificial Intelligence

A collection of practical AI projects developed during my MSc in Artificial Intelligence at La Salle — Universitat Ramon Llull (2026–2027).

The projects explore fundamental AI methodologies through applied problems in software engineering, optimisation, probabilistic reasoning and machine learning.

## Projects

| Project | AI methodology | Implementation |
|---|---|---|
| [Elevator Scheduling](./Designing-a-search-problem_alex.fl.pdf) | Heuristic search | Technical report |
| [HP Printer Recommendation System](./HP_Printer_Recommendation_System_alex_fl.ipynb) | Symbolic AI and expert systems | Python |
| [CI/CD Failure Diagnosis](./CI_CD_Bayesian_Network_alex_fl.ipynb) | Bayesian networks and decision theory | Python, pgmpy |
| [Demand Forecasting & Reinforcement Learning](./Foundations_of_AI_Assignment_4_alex_fl.ipynb) | Supervised and reinforcement learning | Python, scikit-learn, NumPy |

### 01 / Elevator Scheduling — Heuristic Search

Formulation of an elevator scheduling problem as a deterministic state-space search problem, aiming to minimise travel distance while respecting passenger capacity and floor-access constraints.

- Formal state representation and transition modelling.
- Design of an admissible heuristic.
- Comparison of A* and Breadth-First Search (BFS).
- Manual validation of feasible routes and path costs.

### 02 / HP Printer Recommendation — Expert System

A rule-based expert system that recommends printer families according to customer requirements, printing habits and budget.

- Knowledge representation using 13 production rules.
- Forward-chaining inference engine.
- Intermediate fact derivation and deterministic conflict resolution.
- Explainable recommendations with inference traces.
- Validation using synthetic customer profiles.

This project explores symbolic AI through a practical product recommendation problem. Product categories and budget thresholds are simplified academic modelling assumptions.

### 03 / CI/CD Failure Diagnosis — Bayesian Network

A probabilistic decision-support model inspired by troubleshooting problems encountered in CI/CD engineering environments.

The system estimates whether a pipeline failure is associated with an infrastructure fault, a repository defect, or both.

- Bayesian network with seven variables and eight dependencies.
- Conditional probability distributions.
- Posterior inference using variable elimination.
- Expected-cost analysis to determine which investigation strategy to prioritise.
- Network visualisation using Graphviz.

The model uses estimated probabilities and investigation costs rather than historical production incident data.

### 04 / Demand Forecasting & Reinforcement Learning

An investigation into demand forecasting and sequential inventory decisions in a university café.

#### Supervised Learning

Comparison of a constant baseline and two ordinary least squares regression models using weekday and event-related features.

| Model | Held-out MAE |
|---|---:|
| Constant baseline | 4.042 |
| Weekday regression | 6.125 |
| Weekday + event regression | 2.904 |

The weekday + event model achieved a **28.2% reduction in mean absolute error** compared with the constant baseline.

The results highlight the importance of feature selection, held-out evaluation and distinguishing predictive associations from causal relationships.

#### Reinforcement Learning

The inventory preparation problem is formulated as a finite-horizon Markov Decision Process (MDP).

- Tabular Q-learning with epsilon-greedy exploration.
- Feasible-action constraints based on ingredient availability.
- Separate reward functions for reducing waste and unmet demand.
- Training over 5,000 simulated weeks per policy.
- Evaluation against a baseline on 100 held-out weeks.

| Policy | Weekly sales | Leftovers | Unmet demand |
|---|---:|---:|---:|
| Baseline | 160.23 | 39.77 | 4.84 |
| Shortage-focused | 162.12 | 45.28 | 2.95 |
| Waste-focused | 120.00 | 0.00 | 45.07 |

The results illustrate how reward design influences learned behaviour and the trade-offs between competing operational objectives in a simulated environment.

## Technologies

| Area | Technologies and methodologies |
|---|---|
| Programming | Python |
| Machine Learning | scikit-learn, linear regression |
| Reinforcement Learning | Markov Decision Processes, tabular Q-learning |
| Probabilistic Modelling | pgmpy, Bayesian networks |
| Symbolic AI | Production rules, forward chaining |
| Search & Optimisation | A*, BFS, heuristic design |
| Data Processing | NumPy, pandas |
| Visualisation | Matplotlib, Graphviz |
| Development Environment | Jupyter Notebooks |

## Running the Notebooks & Reproducibility

Clone the repository:

```bash
git clone https://github.com/alexferrelopez/foundations-of-ai.git
cd foundations-of-ai
```

Install the Python dependencies:

```bash
pip install numpy pandas scikit-learn matplotlib pgmpy graphviz jupyter
```

Launch Jupyter:

```bash
jupyter notebook
```

The Bayesian network visualisation also requires the Graphviz system executable (`dot`).

### Dataset Availability

The original datasets used in the Demand Forecasting & Reinforcement Learning assignment are not distributed with this repository.

However, the notebook retains its executed outputs, including:

- Model predictions and evaluation metrics.
- Forecasting performance comparisons.
- Reinforcement learning training summaries.
- Policy evaluation results and visualisations.
- Methodological explanations and discussion of limitations.

The implementation and recorded experimental results can therefore be inspected directly through GitHub or Jupyter without executing the notebook. Reproducing the complete experiment requires the original datasets.

The expert system and Bayesian network notebooks are self-contained and do not require external datasets.

## Academic Context

- **Degree:** MSc in Artificial Intelligence
- **Institution:** La Salle — Universitat Ramon Llull
- **Course:** Foundations of AI
- **Academic year:** 2026–2027

These projects are academic implementations intended to explore AI methodologies, experimental design and practical problem-solving.

Modelling assumptions, limitations, references and AI-assistance disclosures are documented in the individual assignments.

## Author

**Àlex Ferré López**

Computer Engineer | MSc Artificial Intelligence Student

[LinkedIn](https://www.linkedin.com/in/alex-ferre-lopez/) · [GitHub](https://github.com/alexferrelopez)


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

The notebook retains its executed outputs, including:

- Model predictions and evaluation metrics.
- Forecasting performance comparisons.
- Reinforcement learning training summaries.
- Policy evaluation results and visualisations.
- Methodological explanations and discussion of limitations.

The implementation and recorded experimental results can therefore be inspected directly through GitHub or Jupyter, although reproducing the complete experiment requires the original datasets.

The expert system and Bayesian network notebooks are self-contained and do not require external datasets.

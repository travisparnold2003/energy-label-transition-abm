# Energy Label Transition — Agent-Based Model

**MSc Complex Systems Engineering & Management | TU Delft, 2025**

An agent-based model (ABM) simulating the adoption dynamics of energy label upgrades in the Dutch residential housing market. Built using Mesa (Python) as part of the Data & Digitalization track.

---

## What it does

Each agent is a household with:
- **Energy label** (G → A) representing current insulation/heating efficiency
- **Income** — determines available budget for renovations
- **Awareness** — influenced by government campaigns and neighbour behaviour
- **Willingness to pay** — a multiplier on savings the household is prepared to spend

At each time step, agents decide whether to upgrade their energy label based on:
1. Whether they can afford it (savings × willingness ≥ upgrade cost)
2. **Neighbour peer pressure** — if neighbours have higher labels, awareness increases
3. **Subsidy eligibility** — income-based subsidies reduce the effective cost

Policy levers modelled:
- Fixed subsidy (flat rebate per upgrade)
- Income-bracket subsidy (means-tested)
- Awareness campaigns (boost to willingness across all agents)

---

## Structure

```
Energy_Label_Transition_Model_Final.ipynb   # Full model + experiments
ABM_Report_Group_28.pdf                     # Written report (Group 28)
```

---

## Key findings

- Subsidy policies accelerate adoption most among lower-income households
- Peer pressure alone produces S-curve adoption dynamics, but converges slowly without financial support
- Combining targeted subsidies with awareness campaigns outperforms either mechanism alone

---

## Tech

- Python 3.11
- Mesa (agent-based modelling framework)
- NumPy, Matplotlib, Pandas

---

*TU Delft | SEN1621 — Simulation for Complex Systems | Group 28*

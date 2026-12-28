# XGR_Sokoban
# Sokoban Goal Recognition Domains

This repository contains **Sokoban-inspired PDDL domains and problem scenarios for goal recognition research**. The domains are designed to study how a user's intended goal can be inferred from observed player actions.

The repository is intended to support **reproducible experiments in goal recognition, explainable goal recognition, and human-centered evaluation of inferred goals**.


# Repository Structure

Each scenario contains:
- `domain.pddl` — Defines the game environment, predicates, and available actions.
- `template.pddl` — Defines the map, initial state, and problem structure.
- `hyps.dat` — Contains the candidate goals or hypotheses.
- `obs.dat` — Contains the observed player actions.
- `real_hyp.dat` — Contains the ground-truth goal.

The scenarios include:
- Single-box pushing
- Multiple-box pushing
- Partial observations
- Ambiguous goals
- Suboptimal plans
- Goal changes
- Dead-end states and irrational behaviour

# Usage

1. Install a PDDL planner (e.g., Fast Downward, Metric-FF, etc.).
2. Select a domain and scenario from the repository.
3. Run the goal recognition model, which uses the PDDL planner to process the given domain, candidate goals, and observed actions.
4. Determine and interpret the player's likely ultimate goal based on the observed actions.

# Citations

If you use this repository, please cite the relevant papers:
- **Towards Explainable Goal Recognition Using Weight of Evidence (WoE): A Human-Centered Approach**
  A. Alshehri, A. Abdulrahman, H. Alamri, T. Miller, M. Vered
  *Journal of Artificial Intelligence Research*, 82, 2535–2594.

- **Explainable Goal Recognition: A Framework Based on Weight of Evidence**
  Abeer Alshehri, Tim Miller, Mor Vered
  *Proceedings of the International Conference on Automated Planning and Scheduling (ICAPS)*, Volume 33, 2023, pp. 7–16.
  [Paper](https://ojs.aaai.org/index.php/ICAPS/article/view/27173)

- **Explainable Goal Recognition Using Weight of Evidence: A Human-Centered Approach**
  A. Alshehri, T. Miller, M. Vered, H. Alamri
  *IJCAI-PRICAI Workshop on Explainable Artificial Intelligence (XAI)*, 2020.

### Joel Eliason, PhD &nbsp;·&nbsp; postdoc, Popel Lab, Johns Hopkins

I work on **hybrid mechanistic + ML calibration for quantitative systems pharmacology** — turning scattered literature and clinical data into informative, well-calibrated posteriors over QSP parameters. Most of my recent open-source work is at [`@popellab`](https://github.com/popellab) and ties together as a four-repo stack:

- **[qsp-inference](https://github.com/popellab/qsp-inference)** — two-stage Bayesian calibration: literature-prior MCMC (NumPyro/NUTS), then neural posterior estimation against the full simulator.
- **[qsp-hpc-tools](https://github.com/popellab/qsp-hpc-tools)** — SLURM-aware orchestration and three-tier caching for QSP simulation campaigns.
- **[qsp-codegen](https://github.com/popellab/qsp-codegen)** — SBML to C++ CVODE code generator with sympy/CSE analytical Jacobians.
- **[maple](https://github.com/popellab/maple)** — schema-validated LLM extraction of QSP calibration targets from literature.

Earlier work in spatial Bayesian methods for tissue imaging: [SHADE](https://github.com/jeliason/SHADE) (*PLOS Comp. Biol.* 2026), [bipps](https://github.com/mkln/bipps) (*Ann. Appl. Stat.* forthcoming), [DIMPLE](https://github.com/nateosher/DIMPLE) (*Patterns* 2023).

→ [joeleliason.com](https://joeleliason.com) &nbsp;·&nbsp; [LinkedIn](https://www.linkedin.com/in/joel-eliason/)

# Aarav Shah

Computer science undergraduate at UMass Amherst. I work on reinforcement learning that stays reliable when the environment changes underneath it.

Most RL results assume the world stands still. Deployed systems don't get that assumption, and the gap between the two is where I spend my time. In practice that splits into proving what a method can and cannot do — regret bounds, sample complexity, and the occasional impossibility result — and building the benchmarks and instrumentation that test whether the theory survives contact with a real training run.

[aarav-shah.com](https://aarav-shah.com) · [aarnshah@umass.edu](mailto:aarnshah@umass.edu) · [LinkedIn](https://www.linkedin.com/in/aarav-shah-ai/)

## Publications

**Quantifying detection bias and recovering habitable zone occurrence rates in the NASA exoplanet archive**
Aarav Shah, Saummya Salve, Shreyansh Joshi. *Astronomy and Computing* 57, 101170 (2026).
[doi.org/10.1016/j.ascom.2026.101170](https://doi.org/10.1016/j.ascom.2026.101170)

## Working paper

**Audit or Early Warning? A Benchmark for Online Detectors of Reward Hacking**

Can the signals a trainer already logs warn you that a run is about to start reward hacking? The benchmark counts a detector's alarms before the policy's code starts failing a strict held-out oracle, and compares them with its alarms on benign runs. The primary detector is evaluator disagreement, and it has had three pre-registered tests. In the first two, its early-alarm rate couldn't be told apart from its false-alarm rate, and no secondary detector met the rule I'd set in advance either. In the third and largest, 294 runs, it alarmed before the collapse in 34 of 147 hacking runs against 15 of 147 benign ones. Its median lead was -10 steps, though, so it usually moved after the collapse and missed the rule too. Five of the 25 secondary detectors met it there, with median leads of 1 to 2.5 steps. All three tests cover one setting, a 1.5B policy trained with GRPO against a 0.5B LLM judge. They don't show that early warning is impossible: an advantage below 25 percentage points is still open.

Draft available on request.

## Code

**[rhob](https://github.com/Aarav500/rhob)** — A reward-hacking benchmark, and a study of the checks inside it that couldn't fail. It has 33 environment families and 30 detectors, and it comes with `cannotfail`, a tool for finding such checks in other benchmarks.

**[Flight Recorder](https://github.com/Aarav500/flight-recorder)** — Records what a GRPO post-training run exposes at each step, such as entropy and KL against the frozen reference, and scores online detectors of reward hacking against benign runs. It isn't a validated early detector. This is the code behind the working paper above. There's also a [demo](https://flightrecorder.aarav-shah.com).

**[inventory-quantum](https://github.com/Aarav500/inventory-quantum)** — Offline-RL inventory system. A Temporal Fusion Transformer produces demand distributions, QAOA handles shelf allocation as a QUBO, and Conservative Q-Learning keeps the replenishment policy inside the support of the logged data.

**[retail-forecasting-benchmark](https://github.com/Aarav500/retail-forecasting-benchmark)** — Regime-dependent benchmark of ARIMA against modern forecasting methods on small-scale retail demand. Which method wins turns out to depend on the demand regime rather than being universal.

## Open source

- **PyTorch RL:** fixed an overflow in the MPPI planner ([merged](https://github.com/pytorch/rl/pull/4721)). A fix for its math grader is [in review](https://github.com/pytorch/rl/pull/5019).
- **Inspect Evals (UK AISI):** my Inspect port of Roth et al.'s Hack-Verifiable Terminal Bench is [on the register](https://github.com/UKGovernmentBEIS/inspect_evals/pull/2540). I've also reported ways a wrong answer passes in seven of its coding benchmarks ([2860](https://github.com/UKGovernmentBEIS/inspect_evals/issues/2860), [2861](https://github.com/UKGovernmentBEIS/inspect_evals/issues/2861), [2868](https://github.com/UKGovernmentBEIS/inspect_evals/issues/2868), [2913](https://github.com/UKGovernmentBEIS/inspect_evals/issues/2913)).
- **Inspect AI (UK AISI):** reported a token-limit bug on Bedrock, [since fixed](https://github.com/UKGovernmentBEIS/inspect_ai/issues/5569).
- **hack-verifiable-environments:** two merged pull requests ([2](https://github.com/MajoRoth/hack-verifiable-environments/pull/2), [3](https://github.com/MajoRoth/hack-verifiable-environments/pull/3)).
- **Other grader bugs I've reported:** [verl](https://github.com/verl-project/verl/issues/8656), [SkyRL](https://github.com/skyrl-project/SkyRL/issues/2756), [lm-evaluation-harness](https://github.com/EleutherAI/lm-evaluation-harness/issues/4585), [OpenCompass](https://github.com/open-compass/opencompass/issues/2746) and [reasoning-gym](https://github.com/open-thought/reasoning-gym/issues/597).

## Background

AI/ML engineering intern at SAP, building production ML for enterprise workforce systems. Previously at UC Riverside, where I worked with Prof. Saragadam on hyperspectral reconstruction and founded BRIDGE, an interdisciplinary undergraduate research initiative. Silver medal at the 5th International STEM Olympiad, Frankfurt.

## Reading

What I keep going back to, if you want the shape of the problem:

- [Reinforcement Learning for Non-Stationary MDPs: The Blessing of (More) Optimism](https://arxiv.org/abs/2006.14389) — Cheung, Simchi-Levi & Zhu
- [Non-stationary RL without Prior Knowledge: An Optimal Black-box Approach](https://arxiv.org/abs/2102.05406) — Wei & Luo
- [Fast TRAC: A Parameter-Free Optimizer for Lifelong Reinforcement Learning](https://arxiv.org/abs/2405.16642) — Muppidi, Zhang & Yang

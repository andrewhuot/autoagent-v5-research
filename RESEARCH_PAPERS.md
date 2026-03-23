# AutoAgent v4 Research Papers

## Scope
This annotated bibliography prioritizes primary sources for agent optimization, prompt/program optimization, evaluation benchmarks, safety alignment, and multi-objective search.
The list is intentionally broader than 30 papers to support architecture choices and future experimentation.
Date of compilation: March 23, 2026.

## Reading Guide
- `Tier A`: Must-read papers and docs that directly shape v4 architecture.
- `Tier B`: Important adjacent work for algorithm selection and evaluation rigor.
- `Tier C`: Emerging 2025-2026 directions that may define near-term SOTA.

## Tier A — Core Foundations

### P01 — Karpathy, A. (2026). autoresearch (GitHub repository)
- URL: https://github.com/karpathy/autoresearch
- Type: Open-source implementation + research manifesto repo
- Annotation:
- Primary artifact behind the “autonomous overnight research” framing.
- Defines a concrete loop: mutate `train.py` -> run fixed-budget training -> keep/revert by metric.
- Key methodological idea for AutoAgent: fixed-time comparable experiments and explicit keep/revert gating.
- Caveat: single-file/single-metric setup; not directly multi-agent.

### P02 — Karpathy, A. (2026). nanochat (referenced baseline in autoresearch)
- URL: https://github.com/karpathy/nanochat
- Type: Training substrate reference
- Annotation:
- Provides the simplified training core that autoresearch modifies.
- Useful for understanding scope control and reproducibility choices in karpathy/autoresearch.
- Caveat: language-model training optimization, not agent-tree optimization.

### P03 — Khattab, O., et al. (2024). DSPy: Compiling Declarative Language Model Calls into Self-Improving Pipelines.
- URL: https://arxiv.org/abs/2310.03714
- Type: Research paper (ICLR 2024)
- Annotation:
- Establishes LM programming as declarative modules compiled against metrics.
- Introduces the optimizer/compiler mindset that AutoAgent should borrow for L1/L2 optimization.
- Core insight: optimize program behavior, not only isolated prompts.

### P04 — Singhvi, A., et al. (2024). DSPy Assertions: Computational Constraints for Self-Refining LM Pipelines.
- URL: https://arxiv.org/abs/2312.13382
- Type: Research paper
- Annotation:
- Adds assertion-style constraints and self-refinement loops to DSPy.
- Highly relevant to safety floors and policy constraints in AutoAgent scoring.
- Shows constraints can improve both compliance and quality metrics.

### P05 — DSPy Documentation: Optimizers (BootstrapFewShot, MIPROv2, GEPA, etc.)
- URL: https://dspy.ai/learn/optimization/optimizers/
- Type: Official docs
- Annotation:
- Current source of truth for optimizer APIs and practical usage.
- Important for integration decisions and naming updates (e.g., current optimizer stack vs legacy names).

### P06 — Wang, X., et al. (2023). Tree of Thoughts: Deliberate Problem Solving with Large Language Models.
- URL: https://arxiv.org/abs/2305.10601
- Type: Research paper (NeurIPS 2023)
- Annotation:
- Formalizes tree-structured inference-time search with branching and self-evaluation.
- Demonstrates major gains over linear CoT on search-heavy tasks.
- Conceptual precursor to MCTS-like optimization over agent configurations.

### P07 — Besta, M., et al. (2023). Graph of Thoughts: Solving Elaborate Problems with Large Language Models.
- URL: https://arxiv.org/abs/2308.09687
- Type: Research paper
- Annotation:
- Generalizes ToT to graph-structured reasoning and dependency handling.
- Relevant for non-tree optimization trajectories and synthesis branches in AutoAgent.

### P08 — Zhou, A., et al. (2023). Language Agent Tree Search (LATS).
- URL: https://arxiv.org/abs/2310.04406
- Type: Research paper (ICML 2024)
- Annotation:
- Integrates MCTS with LM action generation and reflection.
- Reports strong pass@1 results and improved performance in web-agent settings.
- Directly informs replacing naive BFS exploration in v4.

### P09 — Shinn, N., et al. (2023). Reflexion: Language Agents with Verbal Reinforcement Learning.
- URL: https://arxiv.org/abs/2303.11366
- Type: Research paper
- Annotation:
- Introduces memory/reflection loops that improve agent behavior without weight updates.
- Maps cleanly to textual feedback memory in AutoAgent research memory manager.

### P10 — Yang, C., et al. (2023). Large Language Models as Optimizers (OPRO).
- URL: https://arxiv.org/abs/2309.03409
- Type: Research paper (DeepMind)
- Annotation:
- Frames optimization as iterative proposal conditioned on historical scored candidates.
- Crucial precedent for LLM-based proposer loops in AutoAgent.

### P11 — Zhou, Y., et al. (2022). Large Language Models are Human-Level Prompt Engineers (APE).
- URL: https://arxiv.org/abs/2211.01910
- Type: Research paper
- Annotation:
- Prompt generation/search as program synthesis and scoring pipeline.
- Foundational APO baseline for L1 optimization in AutoAgent.

### P12 — Guo, Q., et al. (2023). EvoPrompt: Connecting LLMs with Evolutionary Algorithms.
- URL: https://arxiv.org/abs/2309.08532
- Type: Research paper
- Annotation:
- Combines mutation/crossover with LM-guided prompt candidate generation.
- Useful for hybrid evolutionary + proposer search in v4.

### P13 — Yuksekgonul, M., et al. (2024). TextGrad: Automatic "Differentiation" via Text.
- URL: https://arxiv.org/abs/2406.07496
- Type: Research paper
- Annotation:
- Proposes text-based gradient signals over LM variable graphs.
- Useful as heuristic gradient channel for prompt/routing updates.
- Caveat: not true differentiability; signals can be noisy.

### P14 — Yuksekgonul, M., et al. (2025). TextGrad (Nature version).
- URL: https://www.nature.com/articles/s41586-025-08661-4
- Type: Journal publication
- Annotation:
- Strengthens credibility and reproducibility of text-gradient approach.
- Important source for state-of-the-art framing in production discussions.

### P15 — Hu, S., et al. (2024/2025). Automated Design of Agentic Systems (ADAS).
- URL: https://arxiv.org/abs/2408.08435
- Type: Research paper (ICLR 2025)
- Annotation:
- Meta-agent searches over code-space agent designs, not just prompt parameters.
- Strong argument for including L5 code/topology search capabilities in AutoAgent.

## Tier A — Benchmarks and Agent Evaluation

### P16 — Liu, X., et al. (2023). AgentBench: Evaluating LLMs as Agents.
- URL: https://arxiv.org/abs/2308.03688
- Type: Benchmark paper
- Annotation:
- Multi-environment benchmark across diverse agent tasks.
- Important for broad capability assessment and cross-environment validity.

### P17 — Jimenez, C. E., et al. (2023). SWE-bench: Can Language Models Resolve Real-World GitHub Issues?
- URL: https://arxiv.org/abs/2310.06770
- Type: Benchmark paper
- Annotation:
- Real repository issue-resolution benchmark with strict correctness checks.
- Essential for code-editing agent optimization realism.

### P18 — Mialon, G., et al. (2023). GAIA: A Benchmark for General AI Assistants.
- URL: https://arxiv.org/abs/2311.12983
- Type: Benchmark paper
- Annotation:
- Multi-step tool-use and reasoning benchmark representing assistant-style tasks.
- Useful for end-to-end orchestration evaluation dimensions.

### P19 — Ma, C., et al. (2024). AgentBoard: Analytical Evaluation Board of Multi-turn LLM Agents.
- URL: https://arxiv.org/abs/2401.13178
- Type: Benchmark + framework
- Annotation:
- Focuses on process/fine-grained progression metrics, not only final success.
- Aligns with AutoAgent need for trajectory-level optimization.

### P20 — OSWorld benchmark reference (for multimodal desktop agents)
- URL: https://arxiv.org/abs/2404.07972
- Type: Benchmark paper
- Annotation:
- Useful adjacent benchmark for broad agent capability and interface grounding.
- Supports extending evaluation surfaces beyond text-only tasks.

## Tier A — Multi-Agent Frameworks and Ecosystem

### P21 — Wu, Q., et al. (2023). AutoGen: Enabling Next-Gen LLM Applications via Multi-Agent Conversation.
- URL: https://arxiv.org/abs/2308.08155
- Type: Framework paper
- Annotation:
- Early influential multi-agent conversation framework.
- Provides baseline abstractions for orchestration and role-based collaboration.

### P22 — Hong, S., et al. (2023). MetaGPT: Meta Programming for a Multi-Agent Collaborative Framework.
- URL: https://arxiv.org/abs/2308.00352
- Type: Framework paper
- Annotation:
- SOP-driven role decomposition for software-style workflows.
- Relevant to structured role/pipeline optimization in agent trees.

### P23 — CrewAI Documentation
- URL: https://docs.crewai.com/
- Type: Framework documentation
- Annotation:
- Practical production framework with explicit “crew”/“flow” abstractions.
- Useful as integration target and comparison baseline.

### P24 — CrewAI GitHub Repository
- URL: https://github.com/crewAIInc/crewAI
- Type: Open-source implementation
- Annotation:
- Source-level reference for framework capabilities, APIs, and release cadence.

### P25 — LangGraph Documentation (LangChain)
- URL: https://docs.langchain.com/oss/python/langgraph/overview
- Type: Framework documentation
- Annotation:
- Emphasizes durable execution, memory, interrupts, human-in-the-loop.
- Important for operational orchestration constraints in v4 adapters.

### P26 — LangGraph GitHub Repository
- URL: https://github.com/langchain-ai/langgraph
- Type: Open-source implementation
- Annotation:
- Canonical source for runtime primitives and state-graph execution model.

### P27 — Google ADK Documentation
- URL: https://google.github.io/adk-docs/
- Type: Official platform docs
- Annotation:
- Primary source for ADK architecture, multi-agent APIs, context/state handling.
- Critical integration target for AutoAgent positioning.

### P28 — Google ADK Multi-Agent Docs
- URL: https://google.github.io/adk-docs/agents/multi-agents/
- Type: Official docs
- Annotation:
- Defines orchestrator/sub-agent patterns and delegation semantics.
- Directly relevant for parsing and mutating ADK trees.

### P29 — Google Developers Blog (2025). Architecting Efficient Context-Aware Multi-Agent Framework for Production.
- URL: https://developers.googleblog.com/architecting-efficient-context-aware-multi-agent-framework-for-production/
- Type: Engineering blog
- Annotation:
- Strong systems guidance on session/event grounding and context compaction.
- Important for evaluation-cost and context-window management in optimization loops.

## Tier A — Safety and Alignment for Optimization Loops

### P30 — Bai, Y., et al. (2022). Constitutional AI: Harmlessness from AI Feedback.
- URL: https://arxiv.org/abs/2212.08073
- Type: Alignment paper
- Annotation:
- Introduces constitutional principles + AI feedback for safer model behavior.
- Useful template for embedding explicit policy constraints into optimizer objectives.

### P31 — Ouyang, L., et al. (2022). Training Language Models to Follow Instructions with Human Feedback.
- URL: https://arxiv.org/abs/2203.02155
- Type: RLHF foundational paper
- Annotation:
- Classic RLHF pipeline (SFT -> RM -> PPO) and quality trade-offs.
- Foundational for safety-aware optimization and preference-based reward shaping.

### P32 — Rafailov, R., et al. (2023). Direct Preference Optimization.
- URL: https://arxiv.org/abs/2305.18290
- Type: Alignment objective paper
- Annotation:
- Removes explicit reward model training, directly optimizes preference objective.
- Relevant for lightweight policy updates and preference-conditioned scoring.

### P33 — Xu, S., et al. (2024). Is DPO Superior to PPO for LLM Alignment?
- URL: https://arxiv.org/abs/2404.10719
- Type: Comparative study
- Annotation:
- Highlights non-trivial PPO vs DPO trade-offs under different settings.
- Warns against simplistic “single best” alignment algorithm assumptions.

### P34 — Amini, S., et al. (2025). Chasing Moving Targets with Online Self-Play Reinforcement Learning.
- URL: https://arxiv.org/abs/2506.07468
- Type: Safety/adversarial training paper
- Annotation:
- Relevant for dynamic red-team co-optimization rather than static evaluations.
- Suggests continuous safety adversary loops in AutoAgent evaluation harness.

### P35 — Belaire, R., et al. (2025). Automatic LLM Red Teaming.
- URL: https://arxiv.org/abs/2508.04451
- Type: Safety benchmarking/attack generation
- Annotation:
- Proposes strategic multi-turn attack generation beyond brittle templates.
- Useful for stress-testing optimized agent trees before deployment.

## Tier B — Bayesian / Sequential Optimization Foundations

### P36 — Brochu, E., Cora, V., de Freitas, N. (2010). A Tutorial on Bayesian Optimization of Expensive Cost Functions.
- URL: https://arxiv.org/abs/1012.2599
- Type: Foundational tutorial
- Annotation:
- Canonical BO foundation for expensive black-box optimization.
- Key relevance: AutoAgent eval loops are expensive and noisy; BO is naturally applicable.

### P37 — Snoek, J., Larochelle, H., Adams, R. P. (2012). Practical Bayesian Optimization of Machine Learning Algorithms.
- URL: https://papers.nips.cc/paper_files/paper/2012/hash/05311655a15b75fab86956663e1819cd-Abstract.html
- Type: Foundational BO paper
- Annotation:
- Strong practical recipe for BO under expensive evaluations.
- Supports use of GP/TPE-style surrogate selection for continuous knobs.

### P38 — Miroszewski, A., et al. (2025). Information-theoretic Bayesian Optimization: Survey and Tutorial.
- URL: https://arxiv.org/abs/2502.06789
- Type: Survey
- Annotation:
- Modern survey of entropy/search-information-driven BO acquisition methods.
- Helpful for selecting acquisition policies under sparse evaluation budgets.

### P39 — Wang, S., et al. (2025). Sequential Optimal Learning for Automated Prompt Engineering.
- URL: https://arxiv.org/abs/2501.03508
- Type: Prompt optimization paper
- Annotation:
- Uses Bayesian regression + knowledge-gradient policy for prompt feature search.
- Demonstrates BO-style methods can outperform baseline prompt search under budget constraints.

## Tier B — Multi-Objective Optimization Foundations

### P40 — Deb, K., et al. (2002). A Fast and Elitist Multiobjective Genetic Algorithm: NSGA-II.
- URL: https://doi.org/10.1109/4235.996017
- Type: Foundational MOO paper
- Annotation:
- Introduces non-dominated sorting + crowding distance for Pareto optimization.
- Baseline algorithmic reference for replacing weighted-sum shortcuts.

### P41 — Deb, K., Jain, H. (2014). NSGA-III: Reference-Point-Based Nondominated Sorting for Many-Objective Optimization.
- URL: https://doi.org/10.1109/TEVC.2013.2281535
- Type: Foundational many-objective paper
- Annotation:
- Extends NSGA to many-objective spaces using reference directions.
- Important for high-dimensional agent metrics (quality/safety/latency/cost/etc.).

### P42 — pymoo NSGA-II Documentation
- URL: https://pymoo.org/algorithms/moo/nsga2.html
- Type: Implementation docs
- Annotation:
- Practical implementation reference for rapid experimentation and reproducibility.

### P43 — pymoo NSGA-III Documentation
- URL: https://pymoo.org/algorithms/moo/nsga3.html
- Type: Implementation docs
- Annotation:
- Practical reference for many-objective optimization implementation details.

### P44 — pymoo References Index
- URL: https://pymoo.org/references.html
- Type: Curated reference hub
- Annotation:
- Convenient source linking canonical papers and implementation context.

## Tier C — 2025-2026 Emerging Agent Optimization Work

### P45 — Macfarlane, A., et al. (2025). AlphaEvolve: A Coding Agent for Scientific and Algorithmic Discovery.
- URL: https://arxiv.org/abs/2506.13131
- Type: Frontier agent optimization/discovery
- Annotation:
- Demonstrates evolutionary-style iterative improvement with strong domains.
- Relevant for v4 proposals around algorithm/program-level mutation loops.

### P46 — Bartosiak, A., et al. (2025). EvoAgentX: Automated Framework for Evolving Agentic Workflows.
- URL: https://arxiv.org/abs/2507.03616
- Type: Emerging workflow optimization framework
- Annotation:
- Integrates multiple optimization paradigms for workflow evolution.
- Useful meta-reference for hybrid optimizer stacks.

### P47 — Dai, W., et al. (2024/2025). AgentSquare: Automatic LLM Agent Search in Modular Design Space.
- URL: https://arxiv.org/abs/2410.06153
- Type: Modular architecture search
- Annotation:
- Demonstrates module-level composition search and recombination.
- Strong comparator for L1-L5 decomposition and module search boundaries.

### P48 — Cavaleri, M., et al. (2025). ARTEMIS: Evolving Excellence — Automated Optimization of LLM-Based Agents.
- URL: https://arxiv.org/abs/2512.09108
- Type: Evolutionary optimization for agents
- Annotation:
- Reports notable gains across agent tasks with evolutionary operators.
- Useful evidence for considering evolutionary branches in v4 search.

### P49 — Zhou, B., et al. (2025). Thompson Sampling for Multi-Objective Linear Contextual Bandit (MOL-TS).
- URL: https://arxiv.org/abs/2512.00930
- Type: Multi-objective bandit theory
- Annotation:
- Provides Pareto-regret viewpoint for objective tradeoff under uncertainty.
- Potentially valuable for online experiment scheduling and resource allocation.

### P50 — Xing, Y., et al. (2025). Optimizing Life Sciences Agents in Real-Time (Bandit + TS).
- URL: https://arxiv.org/abs/2512.03065
- Type: Domain case study
- Annotation:
- Real-time contextual selection of strategies/tools/routes with reported gains.
- Useful evidence for online adaptation layer in AutoAgent.

## Optional Adjacent Reading (Not Core but Useful)

### P51 — AgentOps docs/ecosystem references
- URL: https://github.com/AgentOps-AI/agentops
- Annotation:
- Operational observability tooling that may inform experiment telemetry.

### P52 — Braintrust product docs
- URL: https://www.braintrust.dev/
- Annotation:
- Useful for evaluation pipeline and prompt experiment management ideas.

### P53 — WebArena benchmark
- URL: https://arxiv.org/abs/2307.13854
- Annotation:
- Useful for interactive web-agent evaluation in realistic browsing settings.

## Suggested Reading Order
1. P01 -> P03 -> P08 -> P15 (core optimization worldview).
2. P16 -> P19 -> P17 -> P18 (evaluation reality check).
3. P30 -> P33 -> P34 -> P35 (safety/robustness constraints).
4. P36 -> P39 -> P40 -> P41 (optimization theory for implementation choices).
5. P45 -> P50 (emerging 2025-2026 opportunities).

## Coverage Check vs Requested Topics
- Karpathy autoresearch: P01-P02.
- DSPy + optimizers: P03-P05.
- TextGrad: P13-P14.
- ADAS: P15.
- LATS: P08.
- Reflexion: P09.
- OPRO: P10.
- APE: P11.
- EvoPrompt: P12.
- Benchmarks (AgentBench, SWE-bench, GAIA): P16-P18.
- ToT / GoT: P06-P07.
- AutoGen, MetaGPT, CrewAI, LangGraph: P21-P26.
- Google ADK: P27-P29.
- 2025-2026 agent optimization: P45-P50.
- Constitutional AI / RLHF: P30-P33.
- Bayesian optimization: P36-P39.
- Multi-objective optimization (NSGA-II/Pareto): P40-P44.

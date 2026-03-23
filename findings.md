# Findings & Decisions

## Requirements
- Produce 5 output documents:
- `SOTA_REVIEW.md` with comprehensive state-of-the-art synthesis and citations (target 2000+ lines)
- `ARCHITECTURE_ANALYSIS.md` comparing AutoAgent v3 against SOTA and identifying gaps/IP opportunities
- `V4_PROPOSAL.md` with concrete architectural upgrades and novel contributions
- `EVALUATION_FRAMEWORK.md` with rigorous multi-dimensional evaluation design
- `RESEARCH_PAPERS.md` with 30+ annotated references and URLs
- Must read `RESEARCH_BRIEF.md` and all of `V3_ARCHITECTURE.md` before synthesis.
- Must use web search extensively across specified topic list (Karpathy autoresearch, DSPy, TextGrad, ADAS, LATS, Reflexion, OPRO, APE, EvoPrompt, benchmarks, ToT/GoT, frameworks, Google ADK, 2025-2026 papers, safety/alignment, Bayesian optimization, NSGA-II/Pareto).
- Final operational action required: run `openclaw system event --text "Done: AutoAgent v4 Codex research complete" --mode now`.

## Research Findings
- AutoAgent v3 positions itself as a multi-agent analog of autoresearch: optimize instructions/tools/routing/structure/shared components rather than single-model weights.
- v3 includes 5 optimization levels:
- L1 specialist instruction
- L2 specialist tools
- L3 orchestrator routing
- L4 shared/library agent optimization with cross-tree validation
- L5 structural edits to tree topology
- v3 architecture emphasizes scoped evaluation: targeted eval subsets by change level + regression checks, reducing eval runtime and increasing experiments/hour.
- Architecture includes explicit cross-tree validation guardrails for shared agents to avoid local gains causing regressions in consuming trees.
- v3 formalizes Pareto-style multi-objective scoring with floors (safety and routing) and per-agent dimensions.
- v3 architecture specifies a comprehensive relational data model for trees, agents, eval suites/cases, experiments, research memory, and deployments; this gives strong observability and reproducibility scaffolding.
- v3 roadmap is execution-ready (16 weeks, 5 milestones), but several engine pieces remain architectural intent and require empirical algorithm validation.
- v3 identifies key risks explicitly: level-targeting errors by proposer, cross-tree validation compute cost, structural change governance, and ADK single-parent constraints for shared definitions.
- v3 deployment approach includes granular per-agent rollout and canary-by-agent, which is favorable for isolating blast radius in production.
- Dashboard design is unusually detailed (tree visualization, routing flow, before/after replay), which can become a practical differentiator if coupled to genuinely strong optimization algorithms.

## Technical Decisions
| Decision | Rationale |
|----------|-----------|
| Follow phase-based execution aligned to user’s 5 requested deliverables | Reduces coordination risk and keeps traceability from research to proposal |
| Use primary sources for algorithm/framework claims (papers, official docs, maintainers) | Improves technical reliability and citation quality |
| Defer heavy writing until full source sweep completed | Prevents partial narratives and inconsistent claims |

## Issues Encountered
| Issue | Resolution |
|-------|------------|
| Git top-level is `/Users/andrew` with extensive unrelated modified/untracked files | Scoped all operations to project folder and avoided repo-wide destructive actions |
| Prior session context existed without planning-file updates | Initialized planning files and manually synchronized context |

## Resources
- Local docs:
- `/Users/andrew/Desktop/AutoAgent-v4-Research/RESEARCH_BRIEF.md`
- `/Users/andrew/Desktop/AutoAgent-v4-Research/V3_ARCHITECTURE.md`
- Skills used:
- `/Users/andrew/.agents/skills/using-superpowers/SKILL.md`
- `/Users/andrew/.agents/skills/planning-with-files/SKILL.md`

## Visual/Browser Findings
- Initial source validation pass identified primary references:
- Reflexion paper: arXiv 2303.11366 (Language Agents with Verbal Reinforcement Learning).
- LATS paper: arXiv 2310.04406 (reasoning + acting + planning via tree search).
- ADAS paper: arXiv 2408.08435 (Automated Design of Agentic Systems).
- APE paper: arXiv 2211.01910 (Automatic Prompt Engineer).
- TextGrad references: official GitHub (`zou-group/textgrad`) and Nature article on backpropagating LM feedback.

## Research Findings (Web Pass 1)
- **Karpathy autoresearch (2026)**: primary repo `karpathy/autoresearch` confirms a minimalist loop where an agent edits `train.py`, runs fixed 5-minute experiments, accepts/rejects changes by `val_bpb`, and iterates autonomously. This concretizes the “autonomous overnight research loop” in code.
- **DSPy core**: ICLR 2024 DSPy paper positions LM systems as declarative, compilable programs optimized against a metric; official DSPy docs and repo list optimizer families (Bootstrap-style few-shot synthesis, instruction optimizers such as MIPROv2/GEPA, and finetune-oriented optimizers).
- **DSPy assertions**: DSPy Assertions paper introduces explicit computational constraints and self-refinement, relevant to AutoAgent safety/guardrail constraints.
- **TextGrad**: arXiv + Nature publication confirm textual-gradient paradigm (LLM-generated feedback propagated through a variable graph) as a practical non-differentiable optimization heuristic for compound systems.
- **ADAS**: arXiv 2408.08435 defines automated design of agentic systems via code-space search (Meta Agent Search), directly relevant for L4/L5 architecture search.
- **LATS**: arXiv 2310.04406 integrates MCTS with LM-generated actions, value estimation, and reflection, offering a principled alternative to BFS for agent configuration search.
- **Reflexion**: arXiv 2303.11366 demonstrates verbal RL via episodic memory and self-reflection without weight updates.
- **OPRO**: arXiv 2309.03409 formalizes optimization-by-prompting using historical solution-score trajectories.
- **APE**: arXiv 2211.01910 treats instruction generation as program synthesis + search over prompts.
- **EvoPrompt**: arXiv 2309.08532 combines EA operators with LLM generation for discrete prompt evolution.
- **Reasoning/search structures**: ToT (arXiv 2305.10601) and GoT (arXiv 2308.09687) provide tree/graph inference-time search formulations that can map to agent-tree optimization trajectories.
- **Benchmarks**: AgentBench (2308.03688), SWE-bench (2310.06770), GAIA (2311.12983), AgentBoard (2401.13178) establish complementary evaluation surfaces for planning, tool use, coding realism, and general-assistant behavior.
- **Framework landscape**: AutoGen (2308.08155), MetaGPT (2308.00352), CrewAI docs, and LangGraph repo/docs define current orchestration abstractions and integration opportunities.
- **Google ADK**: official docs + Google Developers blog detail ADK’s context-engineering stack (working context/session/memory/artifacts, explicit processors, context compaction), highly relevant to agent-tree optimization constraints.
- **Bayesian optimization / multi-objective foundations**: canonical BO works (Brochu tutorial; Snoek et al. NeurIPS 2012) and modern prompt-oriented BO papers (2025+) support BO as a sample-efficient sub-optimizer for expensive evals; NSGA-style methods remain standard for Pareto front management.

## Resources (Web Pass 1)
- https://github.com/karpathy/autoresearch
- https://arxiv.org/abs/2310.03714
- https://dspy.ai/
- https://github.com/stanfordnlp/dspy
- https://arxiv.org/abs/2312.13382
- https://arxiv.org/abs/2406.07496
- https://github.com/zou-group/textgrad
- https://www.nature.com/articles/s41586-025-08661-4
- https://arxiv.org/abs/2408.08435
- https://arxiv.org/abs/2310.04406
- https://arxiv.org/abs/2303.11366
- https://arxiv.org/abs/2309.03409
- https://arxiv.org/abs/2211.01910
- https://arxiv.org/abs/2309.08532
- https://arxiv.org/abs/2305.10601
- https://arxiv.org/abs/2308.09687
- https://arxiv.org/abs/2308.03688
- https://arxiv.org/abs/2310.06770
- https://arxiv.org/abs/2311.12983
- https://arxiv.org/abs/2401.13178
- https://arxiv.org/abs/2308.08155
- https://arxiv.org/abs/2308.00352
- https://docs.crewai.com/
- https://github.com/crewAIInc/crewAI
- https://github.com/langchain-ai/langgraph
- https://docs.langchain.com/oss/python/langgraph/
- https://google.github.io/adk-docs/
- https://developers.googleblog.com/architecting-efficient-context-aware-multi-agent-framework-for-production/
- https://arxiv.org/abs/2212.08073
- https://arxiv.org/abs/2203.02155
- https://arxiv.org/abs/2305.18290
- https://arxiv.org/abs/1012.2599
- https://papers.nips.cc/paper/4522-practical-bayesian-optimization-of-machine-learning-algorithms
- https://arxiv.org/abs/2501.03508
- https://pymoo.org/algorithms/moo/nsga2.html
- https://pymoo.org/algorithms/moo/unsga3.html
- https://arxiv.org/abs/2512.09108
- https://arxiv.org/abs/2507.03616
- https://arxiv.org/abs/2410.06153

## Research Findings (Web Pass 2)
- **ToT/GoT search abstractions**: ToT shows dramatic search-time gains on planning tasks (Game of 24: 4% CoT to 74% ToT with GPT-4), while GoT generalizes tree search to arbitrary dependency graphs with quality and cost gains; both motivate replacing naive BFS expansion with structured search policies.
- **Benchmark posture matters**: AgentBench v3 (updated Oct 2025), SWE-bench, GAIA, and AgentBoard each stress different failure modes (long-horizon decisions, real repo edits, multimodal/tool use, process-level diagnostics). No single benchmark is sufficient for production optimization.
- **SWE-bench baseline caution**: original SWE-bench paper reports very low issue-resolution rates for then-SOTA models, highlighting how misleading static code metrics can be for agent optimization.
- **ADK systems view**: official ADK docs and Google production blog converge on a key design thesis: context should be treated as a compiled view over structured state, with scoped context visibility and explicit processing passes.
- **LangGraph systems primitives**: durable execution, memory, interrupts, and observability position LangGraph as infrastructure-first orchestration; useful as an integration target and benchmarking substrate.
- **Safety optimization trend (2025)**: online/adversarial safety training papers (e.g., self-play red teaming) emphasize co-evolving attacker/defender loops rather than static post-hoc patching.
- **2025/2026 agent optimization trend**: evolutionary and automated workflow optimization papers (ARTEMIS, EvoAgentX, AgentSquare) consistently report double-digit improvements, but many remain benchmark-fragile and heterogeneous in methodology.
- **BO in prompt/agent settings**: modern BO papers show that information-aware acquisition and sequential optimal learning can materially reduce evaluation budgets for expensive prompt search; suggests BO as a subroutine in AutoAgent v4 for continuous/expensive knobs.
- **MOO rigor requirement**: NSGA-II/III references and implementations reinforce that Pareto set management, diversity preservation, and constraint handling should be explicit; weighted-sum proxies are insufficient for many-objective agent tuning.
- **Bandit opportunity**: MOL-TS introduces Pareto-regret guarantees for multi-objective contextual bandits, relevant for online adaptation of (node, level, mutation) scheduling in multi-agent trees.

## Resources (Web Pass 2)
- https://arxiv.org/abs/2305.10601
- https://arxiv.org/abs/2308.09687
- https://arxiv.org/abs/2308.03688
- https://arxiv.org/abs/2310.06770
- https://arxiv.org/abs/2311.12983
- https://arxiv.org/abs/2401.13178
- https://arxiv.org/abs/2308.08155
- https://arxiv.org/abs/2308.00352
- https://docs.crewai.com/
- https://github.com/crewAIInc/crewAI
- https://docs.langchain.com/oss/python/langgraph/overview
- https://github.com/langchain-ai/langgraph
- https://google.github.io/adk-docs/
- https://google.github.io/adk-docs/agents/multi-agents/
- https://developers.googleblog.com/architecting-efficient-context-aware-multi-agent-framework-for-production/
- https://arxiv.org/abs/2212.08073
- https://arxiv.org/abs/2203.02155
- https://arxiv.org/abs/2305.18290
- https://arxiv.org/abs/2404.10719
- https://arxiv.org/abs/1012.2599
- https://papers.nips.cc/paper_files/paper/2012/hash/05311655a15b75fab86956663e1819cd-Abstract.html
- https://arxiv.org/abs/2502.06789
- https://arxiv.org/abs/2501.03508
- https://arxiv.org/abs/2512.09108
- https://arxiv.org/abs/2507.03616
- https://arxiv.org/abs/2410.06153
- https://arxiv.org/abs/2506.13131
- https://arxiv.org/abs/2512.00930
- https://arxiv.org/abs/2512.03065
- https://arxiv.org/abs/2506.07468
- https://arxiv.org/abs/2508.04451
- https://pymoo.org/algorithms/moo/nsga2.html
- https://pymoo.org/algorithms/moo/nsga3.html
- https://pymoo.org/references.html

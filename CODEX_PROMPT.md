You are an AI researcher conducting a thorough state-of-the-art review for AutoAgent — a multi-agent optimization platform inspired by Karpathy's autoresearch concept applied to agent tree optimization.

READ THESE FILES FIRST:
- RESEARCH_BRIEF.md — the full research questions and scope
- V3_ARCHITECTURE.md — the current 64KB architecture document (read ALL of it)

YOUR ROLE: AI researcher with deep expertise in agent optimization, automated ML, prompt engineering, and multi-agent systems. Produce genuinely insightful, technically rigorous analysis.

RESEARCH PLAN (use web search extensively for each):

PHASE 1 — LITERATURE REVIEW (write SOTA_REVIEW.md, target 2000+ lines):
Research and synthesize ALL of these topics with citations:
a) Karpathy's autoresearch — talks, blog posts, code, community implementations
b) DSPy (Stanford NLP) — architecture, optimizers (BootstrapFewShot, MIPRO, BayesianSignatureOptimizer)
c) TextGrad — text-based backpropagation for LLMs
d) ADAS (Automated Design of Agentic Systems) — Shengran Hu et al.
e) LATS (Language Agent Tree Search) — MCTS for LLM agents
f) Reflexion — verbal reinforcement learning
g) OPRO — DeepMind's prompt optimization
h) APE (Automatic Prompt Engineer)
i) EvoPrompt — evolutionary prompt optimization
j) AgentBench, SWE-bench, GAIA — evaluation benchmarks
k) Tree of Thoughts, Graph of Thoughts
l) AutoGen, MetaGPT, CrewAI, LangGraph
m) Google ADK
n) 2025-2026 papers on agent optimization
o) Constitutional AI and RLHF for safe agent optimization
p) Bayesian optimization for agent configs
q) Multi-objective optimization (NSGA-II, Pareto) in ML

PHASE 2 — GAP ANALYSIS (write ARCHITECTURE_ANALYSIS.md):
Compare AutoAgent v3 against state of the art. What does v3 do well? What's missing? Is BFS right? Is L1-L5 the right decomposition? Where is the defensible IP?

PHASE 3 — V4 PROPOSAL (write V4_PROPOSAL.md):
Propose specific architectural improvements based on research. New algorithms, evaluation dimensions, safety constraints, integration points, novel contributions.

PHASE 4 — EVALUATION FRAMEWORK (write EVALUATION_FRAMEWORK.md):
Design rigorous multi-dimensional evaluation methodology.

PHASE 5 — ANNOTATED BIBLIOGRAPHY (write RESEARCH_PAPERS.md):
Top 30+ papers with full citations, URLs, and annotations.

When completely finished, run: openclaw system event --text "Done: AutoAgent v4 Codex research complete" --mode now

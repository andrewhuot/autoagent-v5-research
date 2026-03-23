# AutoAgent v3 Systems Analysis

**Author:** Systems Architecture Review
**Date:** 2026-03-23
**Scope:** Exhaustive technical analysis of AutoAgent v3 architecture, algorithms, scalability, and production readiness
**Verdict:** Strong conceptual foundation with significant gaps between design intent and implementation reality. The architecture describes a sophisticated optimization system but ships scaffolding where the hard problems live.

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Component-by-Component Critique](#2-component-by-component-critique)
3. [BFS Tree Traversal Analysis](#3-bfs-tree-traversal-analysis)
4. [Pareto Scoring with Constraint Floors](#4-pareto-scoring-with-constraint-floors)
5. [Scoped Evaluation Mapping](#5-scoped-evaluation-mapping)
6. [Cross-Tree Validation](#6-cross-tree-validation)
7. [Computational Complexity Analysis](#7-computational-complexity-analysis)
8. [Scalability Bottlenecks](#8-scalability-bottlenecks)
9. [Massive Search Spaces (100+ Agents)](#9-massive-search-spaces-100-agents)
10. [Non-Stationary Objectives](#10-non-stationary-objectives)
11. [Production Deployment Gaps](#11-production-deployment-gaps)
12. [Recommendations for v4](#12-recommendations-for-v4)

---

## 1. Executive Summary

AutoAgent v3 is a multi-agent optimization platform that treats agent tree configurations as a search space and applies iterative hypothesis-test-score loops to improve them. The conceptual framing is sound: agent trees have tunable parameters (prompts, tools, routing logic, structure) across five optimization levels, and systematic experimentation should outperform manual tuning.

However, the gap between architecture document and implementation is the central finding of this analysis. The engine modules are placeholder implementations with hardcoded synthetic data. The BFS traversal is used only for tree profiling, not for search-space exploration. The Pareto scorer implements weighted-sum scalarization, not actual Pareto dominance. The cross-tree validator uses a strict pass-all gate with no nuance. The proposer generates hypotheses from a static diagnostic payload rather than from LLM-powered analysis.

This is not a criticism of the v3 delivery — it is a demo-quality prototype that successfully validates the UX and data model. But the path to a production optimization system requires replacing almost every engine component with real implementations. This document maps that path.

### Key Findings

1. **BFS is the wrong search strategy** for this problem. Agent optimization has heterogeneous payoff landscapes, and BFS wastes compute on low-value regions. MCTS with UCB1 or Bayesian Optimization would be materially better.

2. **Weighted-sum scalarization is not Pareto optimization.** The current scorer collapses a 5+ dimensional objective space into a single number, destroying the information that makes Pareto analysis valuable.

3. **15 scoped eval cases provide insufficient statistical signal.** At minimum 30-50 cases per scope are needed for reliable delta detection, and confidence intervals should replace point estimates.

4. **Cross-tree validation will become a combinatorial bottleneck.** The strict pass-all gate with 50 shared agents and 5 trees means up to 250 validation runs per shared-agent experiment.

5. **The system has no mechanism for learning from its own history.** Research memory is stored but never queried by the proposer. This is the single highest-leverage improvement for v4.

6. **Production deployment is missing fundamental safety infrastructure.** No circuit breakers, no budget controls, no drift detection, no audit trail beyond basic DB records.

---

## 2. Component-by-Component Critique

### 2.1 Agent Tree

**Design Intent:** Represent a hierarchy of Orchestrator, Specialist, and Workflow agents as a tree structure that can be analyzed, modified, and versioned.

**What's Good:**
- The tree-profile schema captures the essential dimensions: agent count, depth, routing paths, library agent references, tool inventory.
- The `AgentTree` ORM model correctly separates the imported profile (`tree_profile` JSON) from the normalized agent records, allowing both tree-level operations and per-agent queries.
- Parent-child relationships via `parent_agent_id` self-referential FK enable arbitrary nesting.

**What's Problematic:**
- The `tree_profile` JSON blob and the normalized `Agent` records can drift. There is no reconciliation mechanism. After `TreeAnalyzer.analyze()` runs, it overwrites `tree_profile` with its output, but this output is derived from the JSON blob's `root_agent` field — not from the normalized DB records. If someone updates an `Agent` row directly, the profile becomes stale.

```python
# Current: analyzer reads from JSON blob
root = tree.tree_profile.get("root_agent")
profile = TreeAnalyzer().analyze(root).profile
tree.tree_profile = profile  # overwrites with analysis of stale data
```

- The `Agent.config_snapshot` field is a free-form text field. For meaningful diffing and rollback, this needs to be structured JSON with a schema version.
- No versioning of tree configurations. When an experiment modifies an agent's instruction, there is no way to trace what the instruction was before, except through the `Experiment.config_diff` text field. This is insufficient for rollback.
- The `score` and `score_before` fields on `AgentTree` and `Agent` are scalar floats, but the system claims to optimize across 5+ dimensions. These fields can only store a single composite score, losing all dimensional information at the persistence layer.

**What's Missing:**
- **Configuration versioning.** Every mutation to any agent configuration should produce an immutable version record. Git-style content-addressable hashing would be ideal.
- **Tree diff computation.** Given two tree versions, produce a structured diff showing exactly which agents changed, what fields changed, and what the blast radius is.
- **Structural integrity constraints.** No validation that the tree is actually a tree (no cycles), that every specialist has a parent orchestrator, or that workflow agents reference valid children.
- **Agent capability manifests.** Each agent should declare its input/output schema, not just a list of tool names. This is critical for automated routing analysis.

### 2.2 Agent Library

**Design Intent:** A shared registry of reusable agent definitions consumed by multiple trees, enabling cross-tree optimization and consistent behavior.

**What's Good:**
- The `AgentLibraryConsumer` join table cleanly models the many-to-many relationship between shared agents and consuming trees.
- The `integration_point` field on the consumer link captures where in the tree the shared agent is plugged in, which is essential for blast-radius analysis.
- The library API correctly validates that only `AgentRole.SHARED` agents can be registered as library agents.

**What's Problematic:**
- Library agents are just `Agent` rows with `role=SHARED` and a `library_id` string. There is no separate versioning for library agents. When a library agent is modified as part of a cross-tree experiment, that modification is applied directly to the `Agent` row — there is no concept of "candidate version" vs "published version."
- The `library_id` field (`String(100)`) appears to be a human-readable identifier like `"auth-agent-v2"`, but there is no uniqueness constraint on it. Multiple agents could have the same `library_id`.
- No dependency graph computation. The system knows which trees consume a shared agent, but not which agents within those trees depend on the shared agent's behavior. If `AuthAgent` is consumed by `CustomerSupport` tree and is called by the orchestrator before routing to any specialist, changing `AuthAgent` effectively changes the behavior of every downstream path.

**What's Missing:**
- **Semantic versioning for library agents.** Major/minor/patch with breaking-change detection.
- **Compatibility contracts.** A shared agent should declare what it expects (input schema) and what it guarantees (output schema, SLA). Consuming trees should validate against these contracts.
- **Staged rollout for library updates.** Currently, a library agent change is either applied to all consumers or reverted. There should be a way to roll out a library change to one tree at a time.
- **Deprecation workflow.** No mechanism to mark a library agent version as deprecated and migrate consumers.

### 2.3 Five Optimization Levels

**Design Intent:** Stratify the search space into five levels of increasing blast radius: L1 (specialist instruction), L2 (specialist tools), L3 (orchestrator routing), L4 (shared agent), L5 (structure — add/remove/split/merge agents).

**What's Good:**
- The stratification is well-chosen. Each level has genuinely different risk profiles and evaluation requirements. L1 changes are local and cheap to test; L5 changes are global and expensive. This maps naturally to a curriculum: start with L1/L2, graduate to L3, only attempt L4/L5 after exhausting lower levels.
- The eval scope mapping in `ScopedEvalRunner.select_scope()` correctly increases regression coverage as the level increases. L1 runs unit tests + regression on routing; L3 runs routing + e2e + regression on all specialists.
- The proposer generates level-appropriate eval scopes per hypothesis, which is essential for cost management.

**What's Problematic:**
- The levels are treated as independent, but they interact. An L1 change to a specialist's instruction can alter which queries the orchestrator routes to it (because the LLM orchestrator reads the specialist's description, and the description might be derived from or correlated with the instruction). The system has no mechanism to detect or handle cross-level interactions.
- L5 (structural changes — add/remove/split/merge agents) is listed but has no implementation path. Structural changes require:
  1. Generating a new tree topology (which agents exist, parent-child relationships)
  2. Generating configurations for new agents from scratch
  3. Updating routing logic to account for new/removed agents
  4. Creating new eval cases for new agents
  5. Re-running the full eval suite since every path is affected

  This is an order of magnitude harder than L1-L4 and should probably be a separate system.

- The level selection is static per session (`allowed_levels` field). There should be an adaptive mechanism that promotes from L1 to L2 to L3 as lower levels plateau.

**What's Missing:**
- **Level interaction detection.** When an L1 change to `RefundAgent`'s instruction causes routing changes at the orchestrator level, the system should flag this as an L1 change with L3 side effects and expand the eval scope automatically.
- **Automatic level promotion.** After N consecutive experiments at level L_k yield less than epsilon improvement, automatically promote to L_{k+1}.
- **L5 implementation.** Even a basic version — e.g., "split BillingAgent into InvoiceAgent and DisputeAgent" — requires substantial new infrastructure.
- **Level cost budgets.** L4/L5 experiments are much more expensive than L1. The session should have per-level cost budgets, not just an overall budget.

### 2.4 BFS Tree Traversal

**Design Intent:** Systematically explore the agent tree to identify optimization opportunities, processing all agents at each depth level before moving deeper.

**What's Good:**
- BFS ensures complete coverage of the tree. Every agent is visited.
- The implementation in `TreeAnalyzer` is clean and correct — it uses a standard deque-based BFS to compute depth, paths, and library agent references.

**What's Problematic:**
- BFS is used only for tree profiling (static analysis), not for search-space exploration. The architecture document suggests BFS guides the optimization process, but in practice, the proposer generates hypotheses from a hardcoded diagnostic payload without consulting the BFS traversal order.
- Even if BFS were used for search ordering, it would be suboptimal. See Section 3 for detailed analysis.

**What's Missing:**
- **Priority-aware traversal.** Agents should be visited in order of expected optimization payoff, not in breadth-first order. An agent with score 0.50 has more room for improvement than one at 0.90.
- **Traversal history tracking.** The system should remember which agents have been optimized in the current session and how much improvement was achieved, to avoid revisiting exhausted nodes.

### 2.5 Scoped Evaluation Mapping

**Design Intent:** Map each optimization level and target agent to a specific subset of eval cases (primary scope) plus regression checks, enabling fast iteration without running the full suite every time.

**What's Good:**
- The scoping strategy is conceptually correct. L1 specialist changes run specialist unit tests as primary and routing tests as regression. L3 routing changes run routing + e2e as primary and specialist unit tests as regression. This minimizes eval cost while maintaining safety.
- The `passed_regression` check uses a tolerance (`next_score >= base_score - 0.01`) rather than strict equality, which is important for handling eval noise.

**What's Problematic:**
- The `ScopedEvalRunner.run()` method is entirely synthetic. It takes `base_score` and `lift` as inputs and computes `next_score = min(1.0, base_score + lift)`. In production, this method needs to actually execute eval cases against a candidate configuration, which involves:
  1. Deploying the candidate configuration to a sandbox
  2. Running each selected eval case through the agent tree
  3. Scoring each case with an LLM judge
  4. Aggregating scores with proper weighting

  None of this exists.

- The scoping is based on string patterns (`"unit_billing_*"`, `"routing_*"`) rather than actual eval case IDs. The mapping from pattern to cases is not implemented.
- There is no feedback loop from regression failures to scope expansion. If a L1 change causes a regression that the L1 regression scope misses, the system has no way to learn that this type of L1 change needs broader regression coverage.

**What's Missing:**
- **Actual eval execution engine.** The most important missing piece in the entire system.
- **Confidence intervals.** Point-estimate scores are meaningless without confidence bounds. See Section 5 for detailed analysis.
- **Adaptive scoping.** If a particular agent's changes frequently cause regressions in an unexpected area, the scope for that agent should be automatically expanded.
- **Eval case selection intelligence.** Not all 15 cases in a scope are equally informative. Active learning techniques could select the most informative subset.

### 2.6 Pareto Scoring

**Design Intent:** Rank experiment outcomes across multiple quality dimensions while enforcing hard safety and routing constraints.

**What's Good:**
- The constraint floors (safety >= 0.90, routing >= 0.70) are a sensible safety mechanism. An experiment that improves task completion but degrades safety below the floor is correctly rejected.
- The weighted dimensions (trajectory 0.25, response 0.2, task_completion 0.25, safety 0.2, efficiency 0.1) are reasonable defaults for a customer support use case.

**What's Problematic:**
- This is not Pareto scoring. It is weighted-sum scalarization. The difference matters enormously:

```
# What v3 does: scalarization
composite = trajectory * 0.25 + response * 0.2 + task_completion * 0.25 + safety * 0.2 + efficiency * 0.1

# What Pareto analysis does: identify non-dominated solutions
# Solution A dominates Solution B if A is >= B on ALL dimensions and > B on at least one
# The Pareto frontier is the set of all non-dominated solutions
```

Scalarization loses information. Two solutions might have the same composite score but completely different tradeoff profiles (e.g., high safety + low efficiency vs low safety + high efficiency). True Pareto analysis preserves this information and lets the user choose.

- The `impact_points = round(weighted * 10, 2)` transformation is a cosmetic scaling that adds no information. It just moves the score from [0, 1] to [0, 10].
- The constraint check is binary — pass or fail. There is no gradient. A solution with safety = 0.89 is treated identically to one with safety = 0.50, which prevents the optimizer from knowing it is "close" to feasibility.
- No per-agent scoring in the Pareto scorer. The scorer only handles global dimensions. Per-agent unit scores are computed elsewhere and never integrated into the ranking.

**What's Missing:**
- **True Pareto dominance computation.** See Section 4 for detailed analysis and algorithm recommendations.
- **Constraint relaxation / barrier methods.** Instead of hard binary constraints, use a penalty function that smoothly degrades as constraints are violated.
- **User-adjustable weights.** The weights are hardcoded. Different use cases (e.g., healthcare vs e-commerce) have radically different safety/efficiency tradeoff preferences.
- **Historical Pareto frontier tracking.** Over a session, the frontier should evolve. Visualizing this evolution tells the user whether optimization is converging.

### 2.7 Cross-Tree Validation

**Design Intent:** When a shared library agent is modified, validate that the modification does not regress any consuming tree.

**What's Good:**
- The design recognizes a real and important problem. Shared agent modifications have blast radii that extend beyond the tree being optimized.
- The implementation correctly computes per-tree deltas and produces a clear KEPT/REVERTED decision.
- The `AgentLibraryConsumer` table provides the lookup needed to identify which trees consume a given shared agent.

**What's Problematic:**
- The validation is strict pass-all: every consuming tree must not regress. This is arguably too conservative. Consider:
  - Tree A uses AuthAgent and has 10,000 daily conversations
  - Tree B uses AuthAgent and has 50 daily conversations
  - A change improves Tree A by +5% but regresses Tree B by -1%

  Under the current system, this change is REVERTED. Under a utility-weighted system, it would be KEPT because the net benefit is overwhelmingly positive.

- The comparison is `candidate_score >= baseline_score` with no tolerance. Given that eval scores have measurement noise, this means approximately 50% of genuinely neutral changes will be classified as regressions.
- Validation runs sequentially. Each consuming tree must be fully evaluated before the decision is made. With 5 consuming trees and 100 eval cases each, this could take 25+ minutes.

**What's Missing:**
- **Statistical significance testing.** A proper comparison requires running the eval multiple times and applying a paired t-test or bootstrap confidence interval. A single-run comparison is dominated by noise.
- **Weighted validation.** Trees should be weighted by traffic volume, business importance, or user-defined priority.
- **Incremental validation.** Run the highest-priority tree first; if it shows a large regression, skip the remaining trees and REVERT immediately.
- **Rollback granularity.** Currently the decision is all-or-nothing. There should be a mechanism to apply the change to some trees and not others.

### 2.8 Priority Queue with Overflow Handling

**Design Intent:** Manage experiment queuing when waves generate more hypotheses than can be executed in parallel.

**What's Good:**
- The concept of bounded parallelism (2-4 hypotheses per wave) is sound. Unbounded parallelism would waste compute on hypotheses that become irrelevant as the tree state changes.

**What's Problematic:**
- There is no priority queue implementation in the codebase. The `MultiAgentProposer.propose()` method generates exactly `branch_count` hypotheses and returns them. There is no queue, no overflow handling, no prioritization.
- The `propose_wave` API endpoint caps `branch_count` at 26 (the alphabet), which is a cute but arbitrary limit.

**What's Missing:**
- **Priority queue with expected-improvement scoring.** Hypotheses should be prioritized by expected impact, not just ordered by the diagnostic's opportunity list.
- **Overflow buffer.** When a wave generates 10 hypotheses but can only run 4, the remaining 6 should be buffered and re-prioritized after the wave completes (some may become irrelevant).
- **Starvation prevention.** Low-priority hypotheses should eventually be tested even if high-priority ones keep arriving. Aging-based priority boost.
- **Deduplication.** The proposer might generate the same hypothesis multiple times across waves. A content-hash-based deduplication layer would prevent wasted compute.

### 2.9 Wave-Based Parallel Execution

**Design Intent:** Execute 2-4 hypotheses per wave in parallel, targeting different agents/levels to maximize information gain per unit time.

**What's Good:**
- Parallel execution with different targets is smart. If hypothesis A targets BillingAgent (L1) and hypothesis B targets orchestrator routing (L3), they can run simultaneously without interference because their eval scopes are largely disjoint.
- The wave model naturally produces a training timeline that can be visualized in the UI.

**What's Problematic:**
- The Celery task `run_experiment_wave` is entirely synthetic:

```python
# Actual implementation: fake results
branch_results.append({
    "branch_id": hypothesis.get("branch_id", chr(65 + index)),
    "status": "kept" if index % 3 != 2 else "reverted",  # deterministic fake
    "impact_points": round(5.5 + (index * 1.2), 2),       # linearly increasing fake
})
```

- There is no conflict detection between parallel hypotheses. If hypothesis A modifies the orchestrator's routing instruction and hypothesis B modifies BillingAgent's instruction, they can run in parallel. But if both modify the orchestrator, they conflict. The system does not detect or handle this.
- No mechanism to merge successful parallel branches. If A and B both succeed, their changes need to be composed into a single tree state for the next wave. This composition might introduce interactions that neither A nor B exhibited alone.
- The wave completion logic is fire-and-forget. The Celery task returns results, but there is no callback that updates the session state, triggers the next wave, or logs results.

**What's Missing:**
- **Conflict detection matrix.** Before launching a wave, compute which hypotheses target overlapping agents/fields. Conflicting hypotheses should not run in the same wave.
- **Branch merging with interaction testing.** After a wave completes, merge all KEPT branches and run a full eval to detect interaction effects.
- **Adaptive wave sizing.** Early in a session when many opportunities exist, run 4 branches. Late in a session when improvements are marginal, run 2 to save compute.
- **Wave dependency tracking.** Wave N's hypotheses should be informed by wave N-1's results. The current system generates hypotheses from a static diagnostic.

### 2.10 Multi-Level Eval Generator

**Design Intent:** Automatically generate specialist unit, routing, end-to-end, and cross-tree eval cases from the tree profile.

**What's Good:**
- The four-level eval hierarchy is well-designed. Unit tests catch specialist competence issues, routing tests catch misrouting, e2e tests catch integration failures, and cross-tree tests catch shared-agent regressions.
- The generator correctly derives eval cases from the tree structure — one specialist unit test and one routing test per specialist, one e2e test per specialist path, one cross-tree test per library agent.

**What's Problematic:**
- The generated eval cases are templates, not actual tests. The `query` field contains placeholder text like `"Directly test {name} with a domain-specific prompt"` rather than actual test queries. In production, these templates need to be filled in by an LLM or a human.
- The generator only looks at direct children of the root agent (`root.get("sub_agents", [])`). It misses deeper nesting — agents like `EligibilityCheck` and `RefundExecution` that are children of `RefundAgent` get no unit tests generated.
- The generator produces one eval case per specialist for each level. For 5 specialists, that is 5 unit tests + 5 routing tests + 5 e2e tests + N cross-tree tests = ~20 total. This is far below the 100 cases needed for the full eval suite (per the performance targets). There is no mechanism to generate multiple cases per agent.
- No negative test cases. All generated cases test happy paths. Where are the adversarial inputs, edge cases, and robustness tests?

**What's Missing:**
- **LLM-powered case generation.** Use the proposer LLM to generate diverse, realistic test queries for each specialist based on its instruction and tools.
- **Recursive generation.** Generate tests for all agents at all depths, not just direct children of root.
- **Difficulty stratification.** Easy/medium/hard cases for each agent, to detect both baseline competence and edge-case handling.
- **Negative case generation.** "This query should NOT be routed to BillingAgent" tests are as important as "this query SHOULD be routed to BillingAgent" tests.
- **Coverage metrics.** Track which agent capabilities and tool paths are covered by the eval suite and flag gaps.

### 2.11 Research Memory

**Design Intent:** Persist reusable findings from experiment outcomes so the proposer can learn from history and transfer patterns across agents.

**What's Good:**
- The data model captures the right information: experiment context (target agent, level), outcome, insight, reusable pattern, anti-pattern, and transferability.
- The `transferable_to` field explicitly tags which other agents might benefit from a finding, enabling cross-agent knowledge transfer.
- The `tags` field enables retrieval by topic.

**What's Problematic:**
- **Research memory is write-only.** The `ResearchMemoryManager.build_entry()` creates entries, and the `sessions/{id}/research-memory` endpoint reads them, but the proposer NEVER QUERIES research memory. This is the most critical gap in the system. The entire point of research memory is to make the proposer smarter over time. Without read-side integration, it is a logging system, not a learning system.

```python
# Current proposer: no memory lookup
class MultiAgentProposer:
    def propose(self, diagnostic: dict, allowed_levels: list[str], branch_count: int = 3) -> dict:
        opportunities = diagnostic.get("opportunities", [])
        # ... generates hypotheses from opportunities only
        # NEVER reads research memory
```

- The `reusable_pattern` field is always the same hardcoded string: `"Encode explicit domain boundaries and ordered steps."` regardless of the actual experiment outcome.
- There is no similarity search or retrieval mechanism. Even if the proposer wanted to query memory, it would have to do full table scans.
- No confidence or reliability scoring on memories. A pattern that worked once is stored identically to one that worked 50 times.

**What's Missing:**
- **Proposer-memory integration.** The proposer should retrieve relevant memories (by target agent, level, and semantic similarity) and include them in its prompt context.
- **Embedding-based retrieval.** Store vector embeddings of insights for semantic search. "Explicit tool usage instructions improve accuracy" should be retrievable when optimizing any specialist with tools.
- **Memory consolidation.** Periodically merge similar memories, increase confidence scores for repeatedly validated patterns, and prune memories that led to reverted experiments.
- **Anti-pattern enforcement.** When the proposer generates a hypothesis that matches a known anti-pattern, flag it before wasting compute.

### 2.12 Proposer (Hypothesis Generation)

**Design Intent:** Use an LLM (Gemini 2.5 Pro) to analyze diagnostic signals and generate targeted hypotheses with blast radius awareness.

**What's Good:**
- The proposer correctly maps optimization levels to eval scopes. An L3 hypothesis gets routing and e2e primary evals; an L1 hypothesis gets unit tests for the target agent.
- The blast radius field on each hypothesis enables downstream impact analysis.
- The branch ID system (A, B, C...) enables clear wave-level tracking.

**What's Problematic:**
- **The proposer does not use an LLM.** Despite the architecture document specifying Gemini 2.5 Pro, the actual `MultiAgentProposer` class is pure Python that mechanically transforms diagnostic opportunities into hypotheses:

```python
# What's specified: LLM-generated hypotheses
# What's implemented: template fill-in
hypotheses.append({
    "branch_id": branch_id,
    "target_agent": target,
    "level": level,
    "title": opp.get("title", f"Improve {target}"),
    "changes": [{
        "agent": target,
        "field": "instruction",
        "action": "append",
        "content": "Clarify operating steps, boundaries, and handoff requirements.",
    }],
})
```

Every hypothesis proposes the same change: append `"Clarify operating steps, boundaries, and handoff requirements."` to the target agent's instruction. This is not optimization; it is a template.

- The diagnostic input to the proposer is hardcoded in the `propose_wave` endpoint, not computed from actual tree state or eval results.
- There is no exploration mechanism. The proposer always picks the top-N opportunities by impact. It never tries something unexpected, revisits a previously reverted approach with a variation, or explores an under-tested region of the search space.
- The `changes` field structure (`agent`, `field`, `action`, `content`) is only meaningful for instruction changes. Tool modifications (L2), routing changes (L3), and structural changes (L5) need fundamentally different change representations.

**What's Missing:**
- **LLM integration.** The proposer needs to call Gemini Pro with a prompt that includes: tree profile, current scores, diagnostic signals, research memory, and wave history. The LLM generates specific, contextual hypotheses.
- **Change application engine.** Given a hypothesis's `changes` list, actually mutate the agent configuration and produce a testable candidate tree.
- **Exploration budget.** Reserve 20-30% of wave slots for exploratory hypotheses that don't target the highest-impact opportunities.
- **Hypothesis diversity enforcement.** Within a wave, hypotheses should target different agents and different levels. The current implementation already does this via the opportunity list ordering, but there is no explicit constraint.
- **Self-critique.** After generating hypotheses, the proposer should critique them against research memory anti-patterns before submitting them for execution.

### 2.13 Granular Deployment

**Design Intent:** Support per-agent, per-tree, or full-tree deployment with canary rollout.

**What's Good:**
- The three deployment scopes (FULL_TREE, SINGLE_AGENT, LIBRARY_AGENT) cover the main use cases.
- Canary deployment with configurable percentage (0-100%) is the right approach for production safety.
- The `rollback_configs` field stores previous configurations for rollback, and `cross_tree_health_checks` captures post-deployment validation.
- The deployment status lifecycle (DEPLOYING -> ACTIVE -> PROMOTED | ROLLED_BACK) is clean.

**What's Problematic:**
- Deployment is modeled but not implemented. The API creates a deployment record in the database but does not actually deploy anything. There is no integration with any agent runtime.
- The canary mechanism has no progression logic. There is no automated flow from DEPLOYING to ACTIVE to PROMOTED based on canary metrics. A human has to manually update the status.
- `rollback_configs` maps agent IDs to config version strings, but there is no mechanism to actually apply a rollback. The config_snapshot field on Agent is a text string, not a structured format that can be restored.
- No deployment dependency ordering. If deploying a tree with a shared agent, the shared agent should be deployed and validated before tree-specific agents.

**What's Missing:**
- **Runtime integration.** Connect to the actual agent deployment infrastructure (e.g., Google ADK runtime, custom orchestration layer).
- **Automated canary progression.** Define metrics gates: if canary metrics hold for N minutes at X% traffic, automatically promote to 25%, then 50%, then 100%.
- **Rollback automation.** If post-deployment metrics degrade below a threshold, automatically roll back without human intervention.
- **Blue-green deployment.** For zero-downtime updates, run the old and new configurations simultaneously and switch traffic atomically.
- **Deployment locking.** Prevent concurrent deployments to the same tree or shared agent.

---

## 3. BFS Tree Traversal Analysis

### 3.1 Why BFS is Suboptimal

BFS (Breadth-First Search) explores all nodes at depth d before any node at depth d+1. Applied to agent tree optimization, this means: optimize all top-level specialists before looking at any sub-agents. This is wrong for several reasons:

**Heterogeneous payoff landscapes.** Not all agents at the same depth have equal optimization potential. A specialist at score 0.50 has much more room for improvement than one at 0.90. BFS treats them equally.

**Depth-dependent payoff structures.** In many trees, the highest-value optimization targets are not at the top level. The orchestrator's routing logic (depth 0) might be good, while a deeply nested sub-agent (depth 2-3) might be terrible. BFS would exhaustively optimize every depth-1 node before reaching the critical depth-3 node.

**Non-uniform costs.** Optimizing different agents costs different amounts. An L1 change to a leaf specialist requires running 15 scoped eval cases. An L3 change to the orchestrator requires running 100+ cases across all paths. BFS does not account for cost-per-node.

**No exploitation of early wins.** If the first agent optimized at depth 1 yields a massive improvement, that improvement might change the optimal strategy for other agents. BFS cannot capitalize on this; it mechanically continues to the next breadth-first node.

### 3.2 Alternative Search Strategies

#### Beam Search (Keep Top-k)

Beam search maintains a set of k best partial solutions and expands each one at every step.

**Pros:**
- Focuses compute on the most promising configurations
- Naturally prunes low-value regions
- Parallelizable (each beam can be evaluated independently)

**Cons:**
- Requires a heuristic to estimate the value of partial solutions
- Risk of premature convergence if k is too small
- Does not distinguish between exploitation and exploration

**Applicability to AutoAgent:** Moderate. Beam search makes sense if we frame the problem as: "starting from the current tree, apply one optimization at a time, keeping the k best configurations after each step." The beam width k maps naturally to the wave size (2-4 branches). However, beam search does not handle the multi-level structure well — it treats all possible next optimizations as interchangeable.

```python
# Beam search for agent optimization (sketch)
class BeamSearchOptimizer:
    def __init__(self, beam_width: int = 4):
        self.beam_width = beam_width

    def optimize(self, tree_config: TreeConfig, budget: int) -> TreeConfig:
        beam = [(tree_config, 0.0)]  # (config, cumulative_score)

        for step in range(budget):
            candidates = []
            for config, score in beam:
                hypotheses = self.proposer.generate(config, n=self.beam_width * 2)
                for h in hypotheses:
                    new_config = apply_hypothesis(config, h)
                    new_score = self.evaluator.evaluate(new_config)
                    candidates.append((new_config, new_score))

            # Keep top-k
            beam = sorted(candidates, key=lambda x: x[1], reverse=True)[:self.beam_width]

        return beam[0][0]
```

#### Monte Carlo Tree Search (MCTS) with UCB1

MCTS builds a search tree incrementally, using random rollouts to estimate node values and UCB1 to balance exploration and exploitation.

**Pros:**
- Explicitly manages the exploration-exploitation tradeoff via UCB1: `UCB1(node) = Q(node)/N(node) + C * sqrt(ln(N(parent))/N(node))`
- Anytime algorithm — can be stopped at any point and returns the best solution found so far
- Handles large branching factors well because it focuses on promising regions
- Naturally handles the multi-level structure: different levels are different types of moves in the tree

**Cons:**
- Each "rollout" requires a full eval run, which is expensive (5+ minutes per the performance targets)
- UCB1 assumes stationary rewards, which may not hold if the eval distribution changes
- Requires many iterations to converge; may need 100+ rollouts per node

**Applicability to AutoAgent:** High. This is the best fit among classical search methods. The search tree has a natural structure:
- Root = current tree configuration
- Children = all possible single-level optimizations
- Depth = number of optimizations applied in sequence
- Reward = composite eval score

The key insight is that MCTS can allocate more rollouts to promising subtrees (agents/levels where optimization has historically yielded large improvements) while still exploring under-visited subtrees.

```python
# MCTS node for agent optimization
@dataclass
class MCTSNode:
    config: TreeConfig
    parent: 'MCTSNode | None'
    children: list['MCTSNode']
    visits: int = 0
    total_reward: float = 0.0
    hypothesis: Hypothesis | None = None  # the optimization that produced this node

    @property
    def average_reward(self) -> float:
        return self.total_reward / max(self.visits, 1)

    def ucb1(self, exploration_constant: float = 1.41) -> float:
        if self.visits == 0:
            return float('inf')
        exploitation = self.average_reward
        exploration = exploration_constant * math.sqrt(math.log(self.parent.visits) / self.visits)
        return exploitation + exploration

class MCTSOptimizer:
    def __init__(self, proposer: Proposer, evaluator: Evaluator, iterations: int = 100):
        self.proposer = proposer
        self.evaluator = evaluator
        self.iterations = iterations

    def optimize(self, initial_config: TreeConfig) -> TreeConfig:
        root = MCTSNode(config=initial_config, parent=None, children=[])

        for _ in range(self.iterations):
            # 1. Selection: walk down tree using UCB1
            node = self._select(root)

            # 2. Expansion: generate a new hypothesis and create child node
            hypothesis = self.proposer.generate_single(node.config)
            new_config = apply_hypothesis(node.config, hypothesis)
            child = MCTSNode(config=new_config, parent=node, children=[], hypothesis=hypothesis)
            node.children.append(child)

            # 3. Simulation: evaluate the new configuration
            reward = self.evaluator.evaluate(new_config)

            # 4. Backpropagation: update visit counts and rewards
            self._backpropagate(child, reward)

        # Return the most-visited child of root (robust child selection)
        best = max(root.children, key=lambda c: c.visits)
        return best.config
```

#### LATS (Language Agent Tree Search)

LATS extends MCTS by using an LLM to both generate actions (hypotheses) and evaluate them, creating a tighter loop between search and intelligence.

**Pros:**
- The LLM can use semantic understanding to generate better hypotheses than random rollouts
- Self-reflection: after a rollout fails, the LLM analyzes why and generates a better alternative
- Can leverage research memory naturally (include memories in the LLM prompt)
- Aligns well with AutoAgent's architecture since the proposer is already LLM-based

**Cons:**
- Very LLM-call intensive: each MCTS node requires proposer + evaluator + reflector calls
- Quality depends heavily on the LLM's ability to reason about agent configurations
- Harder to parallelize than standard MCTS because the LLM calls are sequential

**Applicability to AutoAgent:** Very high. LATS is arguably the ideal search strategy for AutoAgent because the search space (agent configurations) is best understood by LLMs, not by mathematical optimization algorithms.

```python
# LATS for agent optimization (sketch)
class LATSOptimizer(MCTSOptimizer):
    def __init__(self, llm: LLM, evaluator: Evaluator, memory: ResearchMemory, iterations: int = 50):
        self.llm = llm
        self.evaluator = evaluator
        self.memory = memory
        self.iterations = iterations

    def _expand(self, node: MCTSNode) -> MCTSNode:
        # Use LLM to generate a hypothesis informed by:
        # - current config state
        # - node's score history
        # - relevant research memories
        # - reflection on why previous siblings failed

        memories = self.memory.retrieve(
            target_agent=node.config.weakest_agent(),
            level=node.config.suggested_level(),
            limit=5,
        )

        failed_siblings = [c for c in node.children if c.average_reward < node.average_reward]

        hypothesis = self.llm.generate_hypothesis(
            config=node.config,
            memories=memories,
            failures=[s.hypothesis for s in failed_siblings],
        )

        new_config = apply_hypothesis(node.config, hypothesis)
        return MCTSNode(config=new_config, parent=node, children=[], hypothesis=hypothesis)

    def _reflect(self, node: MCTSNode, reward: float) -> None:
        """After evaluation, use LLM to extract insights and store in memory."""
        if reward > node.parent.average_reward:
            insight = self.llm.reflect_on_success(node.hypothesis, reward)
            self.memory.store(insight, pattern_type="reusable")
        else:
            insight = self.llm.reflect_on_failure(node.hypothesis, reward)
            self.memory.store(insight, pattern_type="anti_pattern")
```

#### Evolutionary Approaches (NSGA-II, CMA-ES)

**NSGA-II (Non-dominated Sorting Genetic Algorithm II):**

**Pros:**
- Directly handles multi-objective optimization (no scalarization needed)
- Maintains diversity along the Pareto frontier via crowding distance
- Well-studied convergence properties

**Cons:**
- Requires a population of solutions (20-100+), each requiring a full eval
- Crossover/mutation operators for agent configurations are hard to define meaningfully
- Designed for continuous parameters; agent configs are largely discrete/text

**CMA-ES (Covariance Matrix Adaptation Evolution Strategy):**

**Pros:**
- Excellent for continuous parameter optimization (temperature, confidence thresholds)
- Self-adapting step sizes and search distributions
- Handles noisy objectives well

**Cons:**
- Only works for continuous parameters; cannot optimize prompts or tool selections
- Requires O(d^2) space for the covariance matrix where d is the number of parameters
- Population size must scale with dimensionality

**Applicability to AutoAgent:** Low for the full problem (agent configs are not continuous vectors), but potentially useful as a sub-optimizer for continuous parameters within a given level. For example, use CMA-ES to optimize the orchestrator's confidence threshold while holding prompts fixed.

#### Bayesian Optimization (Gaussian Processes)

**Pros:**
- Designed specifically for expensive black-box optimization (which is exactly what agent eval is)
- Sample-efficient: typically finds good solutions in 20-50 evaluations
- Uncertainty-aware: the GP posterior gives confidence intervals on untested configurations
- Naturally handles the exploration-exploitation tradeoff via acquisition functions (Expected Improvement, UCB)

**Cons:**
- GP inference is O(n^3) where n is the number of evaluations, limiting scalability
- Requires a meaningful distance metric between agent configurations
- Struggles with high-dimensional spaces (>20 parameters)
- Assumes a smooth objective function, which may not hold for discrete config changes

**Applicability to AutoAgent:** Moderate for parameter-level optimization, low for the full problem. If we can define a meaningful embedding of agent configurations into a continuous space, BO becomes very attractive. The key challenge is defining the kernel function: what does it mean for two agent configurations to be "similar"?

```python
# Bayesian Optimization for agent temperature/threshold tuning
from sklearn.gaussian_process import GaussianProcessRegressor
from sklearn.gaussian_process.kernels import Matern

class BayesianAgentOptimizer:
    def __init__(self, param_bounds: dict[str, tuple[float, float]]):
        self.param_bounds = param_bounds
        self.gp = GaussianProcessRegressor(kernel=Matern(nu=2.5), alpha=1e-6)
        self.X_observed = []
        self.y_observed = []

    def suggest(self) -> dict[str, float]:
        """Suggest next configuration to evaluate using Expected Improvement."""
        if len(self.X_observed) < 5:
            # Random exploration for initial points
            return {k: np.random.uniform(lo, hi) for k, (lo, hi) in self.param_bounds.items()}

        self.gp.fit(np.array(self.X_observed), np.array(self.y_observed))

        # Maximize Expected Improvement
        best_y = max(self.y_observed)
        candidates = self._generate_candidates(1000)
        mu, sigma = self.gp.predict(candidates, return_std=True)

        z = (mu - best_y) / (sigma + 1e-8)
        ei = sigma * (z * norm.cdf(z) + norm.pdf(z))

        best_candidate = candidates[np.argmax(ei)]
        return dict(zip(self.param_bounds.keys(), best_candidate))

    def observe(self, params: dict[str, float], score: float) -> None:
        self.X_observed.append([params[k] for k in self.param_bounds])
        self.y_observed.append(score)
```

### 3.3 Recommendation

**Use LATS (Language Agent Tree Search) as the primary search strategy, with Bayesian Optimization as a sub-optimizer for continuous parameters.**

Rationale:
1. Agent configuration spaces are best navigated by LLMs, not by mathematical optimization. The proposer LLM can reason about prompt content, tool relevance, and routing logic in ways that no BO kernel or NSGA-II crossover operator can.
2. LATS inherits MCTS's exploration-exploitation balance (via UCB1) while adding LLM intelligence to expansion and reflection steps.
3. LATS naturally integrates with research memory: memories are part of the LLM context during hypothesis generation.
4. The "anytime" property of MCTS is critical: AutoAgent sessions have time budgets, and the system should return the best solution found so far when time runs out.
5. For continuous parameters (temperature, confidence thresholds, routing weights), BO is strictly better than random search and can run within the LATS framework as a specialized expansion strategy.

**Implementation priority:** Replace the current BFS profiling + static proposer with an MCTS loop. The BFS traversal can remain as a profiling utility, but the search strategy should be UCB1-guided tree search with LLM-powered expansion.

---

## 4. Pareto Scoring with Constraint Floors

### 4.1 The Scalarization Problem

The current implementation reduces 5+ dimensional objectives to a single weighted sum:

```python
weighted = (
    trajectory * 0.25
    + response * 0.2
    + task_completion * 0.25
    + safety * 0.2
    + efficiency * 0.1
)
```

This is the simplest form of multi-objective optimization and it has well-known limitations:

**Information loss.** Two solutions with the same composite score can have radically different profiles:
- Solution A: trajectory=0.90, response=0.90, task_completion=0.90, safety=0.90, efficiency=0.90 -> composite = 0.90
- Solution B: trajectory=1.00, response=1.00, task_completion=1.00, safety=1.00, efficiency=0.00 -> composite = 0.90

These are not equivalent solutions. A would be preferred in almost all real scenarios, but scalarization rates them identically.

**Sensitivity to weight selection.** Small changes in weights can dramatically change the ranking. If safety weight increases from 0.2 to 0.3, the ranking of all solutions changes. The weights are currently hardcoded, giving the user no control.

**Inability to discover the tradeoff frontier.** Scalarization finds one point on the Pareto frontier per weight vector. To map the full frontier, you need to run the optimizer multiple times with different weights. True multi-objective methods find the entire frontier in a single run.

### 4.2 How Constraint Floors Interact with Pareto Dominance

The current system applies constraints as a binary filter: `safety >= 0.90 AND routing >= 0.70`. This creates two classes of solutions: feasible (passes both) and infeasible (fails either). All infeasible solutions are rejected regardless of how close they are to feasibility.

In true Pareto analysis, constraints interact with dominance in nuanced ways:

**Constrained Pareto dominance:** Solution A dominates Solution B if:
1. A satisfies all constraints and B does not, OR
2. Both satisfy all constraints, and A Pareto-dominates B on objectives, OR
3. Neither satisfies all constraints, and A is closer to feasibility than B

The current system implements only rules 1 and 2 (binary feasibility check). Rule 3 is important because it allows the optimizer to learn how to "approach" feasibility. A solution with safety=0.89 is much more informative than one with safety=0.50, but the current system treats both as equally failed.

### 4.3 Alternative Multi-Objective Formulations

#### NSGA-II (Non-dominated Sorting)

NSGA-II maintains a population of solutions and sorts them into Pareto fronts:
- Front 1: non-dominated solutions (the Pareto frontier)
- Front 2: solutions dominated only by Front 1 members
- Front 3: solutions dominated only by Front 1 or Front 2 members
- And so on

Within each front, solutions are ranked by crowding distance (how isolated they are in objective space) to maintain diversity.

**Application to AutoAgent:**

```python
class NSGAIIScorer:
    def __init__(self, objectives: list[str], constraints: dict[str, float]):
        self.objectives = objectives  # ["trajectory", "response", "task_completion", "safety", "efficiency"]
        self.constraints = constraints  # {"safety": 0.90, "routing_accuracy": 0.70}

    def dominates(self, a: dict, b: dict) -> bool:
        """True if solution a Pareto-dominates solution b."""
        a_feasible = all(a.get(k, 0) >= v for k, v in self.constraints.items())
        b_feasible = all(b.get(k, 0) >= v for k, v in self.constraints.items())

        if a_feasible and not b_feasible:
            return True
        if not a_feasible and b_feasible:
            return False

        at_least_one_better = False
        for obj in self.objectives:
            if a.get(obj, 0) < b.get(obj, 0):
                return False
            if a.get(obj, 0) > b.get(obj, 0):
                at_least_one_better = True
        return at_least_one_better

    def rank(self, solutions: list[dict]) -> list[list[dict]]:
        """Sort solutions into Pareto fronts."""
        remaining = list(range(len(solutions)))
        fronts = []

        while remaining:
            front = []
            for i in remaining:
                dominated = False
                for j in remaining:
                    if i != j and self.dominates(solutions[j], solutions[i]):
                        dominated = True
                        break
                if not dominated:
                    front.append(i)
            fronts.append([solutions[i] for i in front])
            remaining = [i for i in remaining if i not in front]

        return fronts
```

#### Epsilon-Constraint Method

Fix all objectives except one as constraints, optimize the remaining one. Repeat with different constraint levels to trace the Pareto frontier.

**Application to AutoAgent:** Run the optimizer with:
- Maximize task_completion subject to safety >= 0.90, routing >= 0.70, trajectory >= 0.80, response >= 0.75
- Maximize task_completion subject to safety >= 0.90, routing >= 0.70, trajectory >= 0.85, response >= 0.80
- ... (vary constraint levels)

Each run produces one Pareto-optimal point. The frontier is traced by systematic variation.

**Downside:** Requires many optimizer runs, each of which is expensive in AutoAgent's context.

#### Lexicographic Ordering

Define a strict priority ordering among objectives. Optimize the highest-priority objective first; among solutions that are equal (within epsilon) on the highest priority, optimize the second-priority; and so on.

**Application to AutoAgent:**
1. First priority: safety (must be >= 0.90)
2. Second priority: routing_accuracy (must be >= 0.70)
3. Third priority: task_completion (maximize)
4. Fourth priority: response quality (maximize)
5. Fifth priority: efficiency (maximize)

This is actually a reasonable approach for AutoAgent because safety and routing constraints have clear priority over quality-of-life metrics. The lexicographic ordering makes the constraint floors emerge naturally from the priority structure.

### 4.4 Should Constraints Be Learned?

The current constraint floors (safety >= 0.90, routing >= 0.70) are hardcoded. Should they be learned or adaptive?

**Arguments for fixed constraints:**
- Safety floors are often regulatory or policy requirements, not optimization targets
- Fixed floors provide predictable behavior and are easier to audit
- Users can set them explicitly based on domain knowledge

**Arguments for learned/adaptive constraints:**
- The optimal routing accuracy threshold depends on the tree topology. A tree with 2 specialists needs higher routing accuracy than one with 10 specialists (because the base rate for random routing is different).
- As the optimizer improves a tree, previously binding constraints may become slack, and new constraints may become binding. Adaptive constraints would shift attention to the actual bottleneck.
- In multi-tree optimization, the appropriate safety floor might differ per tree (healthcare vs e-commerce).

**Recommendation:** Keep constraints user-configurable (already supported via `EvalSuite.safety_floor` and `EvalSuite.routing_floor`) but add a suggestion engine that recommends constraint levels based on tree topology and domain. Also add constraint-sensitivity analysis: "if you relaxed the safety floor from 0.90 to 0.88, these additional solutions would become feasible."

### 4.5 Curse of Dimensionality in Pareto Frontiers

With 5 global dimensions + N per-agent dimensions (where N could be 20+), the Pareto frontier becomes pathologically large. In d dimensions, the expected fraction of non-dominated solutions in a random sample grows as O(1 - 1/(ln n)^{d-1}), which approaches 1 as d increases. In plain language: with 25 dimensions, almost every solution is Pareto-optimal, making the frontier useless for decision-making.

**Mitigation strategies:**

1. **Objective reduction.** Many of the 5+ dimensions are correlated. Use PCA or factor analysis to identify the 2-3 independent dimensions that explain most of the variance, and compute Pareto dominance in the reduced space.

2. **Hierarchical Pareto.** Compute Pareto fronts at two levels:
   - Level 1 (global): 5 dimensions (trajectory, response, task_completion, safety, efficiency)
   - Level 2 (per-agent): for each solution on the global front, examine per-agent scores to break ties

3. **User-guided preference learning.** Instead of computing the full Pareto frontier, learn the user's implicit preference function from their approval/rejection decisions on past experiments. Then use this learned preference to rank future solutions.

4. **Weighted Tchebycheff decomposition.** Instead of weighted sum, use:
   ```
   minimize max_i { w_i * |f_i(x) - z_i*| }
   ```
   where z* is the ideal point (best achievable on each dimension). This produces well-distributed solutions on the Pareto frontier.

**Recommendation for v4:** Implement hierarchical Pareto with 5 global dimensions + per-agent drill-down. Use objective reduction (PCA) if per-agent dimensions exceed 10. Support user preference learning as a future enhancement.

---

## 5. Scoped Evaluation Mapping

### 5.1 Per-Node Eval vs End-to-End Eval: Tradeoffs

| Property | Per-Node (Scoped) | End-to-End (Full) |
|---|---|---|
| Speed | Fast (15 cases, <45s target) | Slow (100 cases, <5 min target) |
| Isolation | High — changes to one agent are clearly attributed | Low — changes affect the whole system |
| Emergent behavior detection | None | Good — catches interaction effects |
| Cost | Low (few LLM calls per case) | High (full agent tree execution per case) |
| Statistical power | Low (15 cases) | Higher (100 cases) |
| False negatives | High — misses cross-agent interactions | Low |
| False positives | Low — clean signal for target agent | Moderate — noise from unrelated agents |

The scoping strategy of "primary evals on target + regression checks on related areas" is the right structural choice. But the specific parameters need work.

### 5.2 Statistical Significance: Is 15 Cases Enough?

No. 15 cases are insufficient for reliable signal, particularly for detecting small improvements (deltas of 0.02-0.05).

**Power analysis for paired comparison:**

For a two-sided paired t-test detecting an effect size of 0.05 (5% improvement) with:
- Standard deviation of eval scores: ~0.15 (typical for LLM eval)
- Significance level alpha = 0.05
- Desired power (1 - beta) = 0.80

Required sample size: n = (z_alpha/2 + z_beta)^2 * sigma^2 / delta^2 = (1.96 + 0.84)^2 * 0.15^2 / 0.05^2 = 7.84 * 0.0225 / 0.0025 = 70.56

**You need approximately 71 eval cases per scope to reliably detect a 5% improvement with 80% power.** With 15 cases, you can only reliably detect effect sizes of ~0.11 (11% improvement or larger).

This means the system is blind to incremental improvements. An L1 change that improves a specialist by 3-5% — which is a meaningful and common improvement — would be undetectable with 15 cases and would be classified as noise.

**Recommendations:**

1. Increase minimum scoped eval to 30-50 cases (achievable within the 45s target by running cases in parallel).
2. Report confidence intervals, not point estimates: "score improved from 0.72 [0.68, 0.76] to 0.77 [0.73, 0.81]" rather than "score improved from 0.72 to 0.77".
3. Use bootstrap resampling (1000 bootstraps of the eval case set) to compute confidence intervals without distributional assumptions.
4. For the KEPT/REVERTED decision, use a one-sided test: "is the candidate significantly better than baseline?" with alpha = 0.05. Only KEEP if the improvement is statistically significant, not just numerically positive.
5. Implement sequential testing (SPRT — Sequential Probability Ratio Test) to enable early stopping. If after 20 cases the candidate is clearly better or clearly worse, stop early without running all 50 cases.

```python
# Bootstrap confidence interval for score comparison
import numpy as np

class StatisticalEvalRunner:
    def compare(self, baseline_scores: list[float], candidate_scores: list[float],
                n_bootstrap: int = 1000, alpha: float = 0.05) -> dict:
        """Compare baseline and candidate with bootstrap confidence intervals."""

        deltas = np.array(candidate_scores) - np.array(baseline_scores)
        observed_delta = np.mean(deltas)

        # Bootstrap
        bootstrap_deltas = []
        for _ in range(n_bootstrap):
            sample = np.random.choice(deltas, size=len(deltas), replace=True)
            bootstrap_deltas.append(np.mean(sample))

        bootstrap_deltas = sorted(bootstrap_deltas)
        ci_lower = bootstrap_deltas[int(n_bootstrap * alpha / 2)]
        ci_upper = bootstrap_deltas[int(n_bootstrap * (1 - alpha / 2))]

        # Decision: KEEP only if entire CI is above a minimum improvement threshold
        min_improvement = 0.01
        is_significant = ci_lower > min_improvement

        return {
            "delta": round(observed_delta, 4),
            "ci_lower": round(ci_lower, 4),
            "ci_upper": round(ci_upper, 4),
            "is_significant": is_significant,
            "decision": "KEPT" if is_significant else "REVERTED",
            "n_cases": len(deltas),
            "power_warning": len(deltas) < 30,
        }
```

### 5.3 Emergent Behaviors and the Credit Assignment Problem

Scoped evaluation has a fundamental blind spot: emergent behaviors that only appear in full-system evaluation.

**Example:** Improving RefundAgent's instruction (L1 change) to be more precise about eligibility checks causes it to reject more refund requests. This is a correct behavior change from RefundAgent's perspective. But the orchestrator was routing certain billing disputes to RefundAgent (because of description overlap), and those billing customers were previously getting refunds they should not have gotten. After the L1 change, these customers are correctly rejected by RefundAgent but get no resolution because the orchestrator does not re-route them to BillingAgent. The customer experience degrades even though RefundAgent's unit scores improve.

A scoped eval targeting RefundAgent would show improvement. The regression check on routing would show no change (the orchestrator's routing behavior did not change). Only a full end-to-end eval with billing-dispute test cases would catch the customer experience degradation.

**Credit assignment** is the inverse problem: when full-system evaluation shows a score change, which agent caused it?

**Approaches to credit assignment:**

1. **Ablation studies.** After an experiment, temporarily revert each individual change and re-run the full eval. The component whose reversion causes the largest score change gets the most "credit." Expensive but rigorous.

2. **Shapley values.** Compute the marginal contribution of each change to the overall improvement, averaged over all possible orderings of changes. Even more expensive (2^N evaluations for N changes) but theoretically optimal for fair credit assignment.

3. **Gradient-based attribution.** Not directly applicable since agent configs are discrete, but the concept of "sensitivity to perturbation" can be approximated: for each agent, slightly perturb its config and measure the change in e2e score. Agents with high sensitivity deserve more credit.

4. **Proxy credit via scope match.** If an experiment's primary scope shows improvement and its regression scope shows no degradation, attribute the improvement to the target agent. If the regression scope shows unexpected changes, flag for deeper analysis. This is the cheapest option and what AutoAgent should do by default.

**Recommendation:** Implement proxy credit by default, with a periodic full-system evaluation (every 3-5 waves) to catch emergent behaviors. When a discrepancy is detected between scoped and full-system results, trigger ablation analysis for the involved experiments.

### 5.4 Adaptive Scope Refinement

The scoping strategy should evolve during a session based on observed patterns:

1. **Scope expansion triggers:**
   - If a scoped eval shows improvement but the next full-system eval shows regression, the scope was too narrow. Automatically add the missing eval cases to the scope for similar future experiments.
   - If a regression check on routing shows unexpected changes after an L1 experiment, expand L1 scopes to include routing tests.

2. **Scope reduction triggers:**
   - If certain eval cases always pass regardless of the experiment, they are not informative. Reduce their weight or remove them from the scope.
   - If scoped eval and full-system eval consistently agree, the scope is sufficient and does not need expansion.

3. **Active case selection:**
   - Not all eval cases are equally informative. Cases where the current configuration barely passes are more informative than cases where it passes by a wide margin.
   - Use uncertainty sampling: select cases where the model's confidence is lowest.

---

## 6. Cross-Tree Validation

### 6.1 Is Pass-All Too Conservative?

The current implementation requires every consuming tree to not regress:

```python
def validate(self, baseline_by_tree, candidate_by_tree):
    for tree_name, baseline_score in baseline_by_tree.items():
        candidate_score = candidate_by_tree.get(tree_name, baseline_score)
        passed = candidate_score >= baseline_score  # strict non-regression
        all_passed = all_passed and passed
    return {"kept": all_passed}
```

This is demonstrably too conservative. Consider the algebra:

- N = number of consuming trees
- P(regression on any given tree) = small positive number, even for genuinely beneficial changes, due to eval noise
- P(pass all trees) = (1 - P(regression per tree))^N

If P(regression per tree) = 0.1 (10% chance of noise-driven regression on a neutral change) and N = 5 consuming trees:
- P(pass all) = 0.9^5 = 0.59

A genuinely neutral shared-agent change has a **41% chance of being rejected** due to noise across 5 trees. For genuinely positive changes where 4 out of 5 trees improve, the probability of rejection is still significant because one tree might regress by noise.

### 6.2 Weighted Validation Approaches

**Traffic-weighted validation:**
```python
def validate_weighted(self, results: dict[str, dict], tree_weights: dict[str, float]) -> dict:
    """Accept if weighted net benefit is positive."""
    weighted_delta = sum(
        results[tree]["delta"] * tree_weights.get(tree, 1.0)
        for tree in results
    )
    # Veto only if a critical tree has significant regression
    veto_trees = [
        tree for tree, r in results.items()
        if r["delta"] < -0.05 and tree_weights.get(tree, 1.0) > 0.5
    ]

    return {
        "kept": weighted_delta > 0 and len(veto_trees) == 0,
        "weighted_delta": round(weighted_delta, 4),
        "veto_trees": veto_trees,
    }
```

**Statistical validation:**
```python
def validate_statistical(self, results: dict[str, dict], alpha: float = 0.05) -> dict:
    """Accept unless any tree shows statistically significant regression."""
    decisions = {}
    any_significant_regression = False

    for tree, r in results.items():
        # r["delta_ci_lower"] comes from bootstrap analysis
        significant_regression = r.get("delta_ci_upper", 0) < -0.01  # entire CI below threshold
        decisions[tree] = {
            "significant_regression": significant_regression,
            **r,
        }
        if significant_regression:
            any_significant_regression = True

    return {
        "kept": not any_significant_regression,
        "decisions": decisions,
    }
```

### 6.3 Cascade Failure Analysis

When many trees depend on the same shared agent, a bad update can cascade:

```
AuthAgent (shared)
├── CustomerSupport (critical, 10K conversations/day)
├── AccountManagement (high, 5K conversations/day)
├── SalesQualification (medium, 2K conversations/day)
├── Onboarding (low, 500 conversations/day)
└── InternalTools (low, 100 conversations/day)
```

**Risk factors:**
1. **Blast radius scales linearly** with consumer count. Each additional consumer adds validation cost and failure risk.
2. **Common-mode failures.** If the shared agent update has a systematic flaw (e.g., introduces a latency regression), ALL consumers are affected simultaneously. This is worse than independent failures because there is no healthy baseline to compare against.
3. **Testing combinatorics.** The shared agent might interact differently with each consuming tree's orchestrator. A change that works well when AuthAgent is called before routing (CustomerSupport pattern) might fail when AuthAgent is called after routing (AccountManagement pattern). To be thorough, you need to test each unique interaction pattern.

**Mitigation strategies:**

1. **Staged rollout across trees.** Deploy the shared agent update to the lowest-traffic consumer first. Monitor for 1 hour. If stable, deploy to the next consumer. If any stage fails, revert and investigate.

2. **Interaction pattern testing.** For each consuming tree, identify how the shared agent is called (pre-routing, post-routing, inline, as a tool). Group consumers by interaction pattern and test one representative from each group.

3. **Dependency graph circuit breakers.** If a shared agent has more than K consumers (e.g., K=10), automatically require staged rollout and block single-shot deployment.

4. **Shared agent interface contracts.** Define the expected input/output behavior of shared agents as a formal contract (schema + behavioral assertions). Validate the contract before testing with consumers. If the contract is violated, skip consumer testing and revert immediately.

---

## 7. Computational Complexity Analysis

### 7.1 Per-Component Complexity

| Component | Time Complexity | LLM Calls | Notes |
|---|---|---|---|
| Tree Analyzer | O(N) where N = total agents | 0 | Simple BFS traversal |
| Eval Generator | O(S) where S = specialist count | 0 | Template generation only |
| Strategy Generator | O(O*log(O)) where O = opportunities | 0 | Sort + template |
| Proposer | O(B) where B = branch count | 0 (should be B) | Currently template; should be B LLM calls |
| Scoped Eval Runner | O(1) synthetic | 0 (should be C*B) | Currently fake; should be C cases * B branches |
| Pareto Scorer | O(1) per solution, O(n^2) for dominance | 0 | Weighted sum is O(1); dominance checking is O(n^2) |
| Cross-Tree Validator | O(T) where T = consuming trees | 0 (should be T*C) | Currently comparison; should be T*C eval runs |
| Briefing Generator | O(E) where E = experiments | 0 | Data assembly |

### 7.2 Real Cost Per Experiment (Production Estimate)

For a single experiment (one hypothesis, one evaluation):

```
Phase 1: Hypothesis Generation
  - Proposer LLM call (Gemini 2.5 Pro): 1 call, ~2K input tokens, ~1K output tokens
  - Cost: ~$0.02
  - Time: ~3s

Phase 2: Configuration Application
  - Apply changes to agent config: negligible
  - Deploy candidate to sandbox: ~5s

Phase 3: Scoped Evaluation (30 cases)
  - Per case: agent tree execution (1-3 LLM calls) + judge scoring (1 LLM call)
  - Assuming Gemini 2.5 Flash for agent + judge:
    - 30 cases * 3 agent calls * ~$0.001/call = $0.09
    - 30 cases * 1 judge call * ~$0.001/call = $0.03
  - Total: ~$0.12
  - Time: 30 cases / 5 parallel = 6 batches * ~3s = ~18s

Phase 4: Scoring and Decision
  - Pareto scoring: negligible
  - Cross-tree validation (if L4, 3 trees): 3 * 30 cases * 4 calls = 360 calls * $0.001 = $0.36, ~36s
  - Cross-tree validation (if not L4): $0, 0s

Phase 5: Memory and Logging
  - Research memory extraction (1 LLM call): ~$0.02, ~3s
  - DB writes: negligible

Total per experiment:
  - L1/L2: ~$0.16, ~30s
  - L3: ~$0.16, ~30s (but larger primary scope)
  - L4: ~$0.52, ~70s (cross-tree validation adds cost)
```

### 7.3 Cost Per Wave (4 Branches)

```
Wave with 4 parallel branches, no L4:
  - 4 * $0.16 = $0.64
  - Time: ~30s (parallel execution)

Wave with 4 branches, 1 L4:
  - 3 * $0.16 + 1 * $0.52 = $1.00
  - Time: ~70s (bottlenecked by L4 branch)
```

### 7.4 Cost Per Session (50 Waves, 200 Experiments)

```
Conservative estimate (mostly L1/L2):
  - 200 * $0.16 = $32
  - Total LLM calls: 200 * (1 proposer + 120 eval + 30 judge + 1 memory) = ~30,400 calls
  - Time: 50 waves * 30s = 25 minutes (excluding setup)

Aggressive estimate (mixed levels, frequent L4):
  - 150 * $0.16 + 50 * $0.52 = $50
  - Total LLM calls: ~45,000
  - Time: ~60 minutes
```

### 7.5 Scaling Laws

**With tree size (N agents):**
- Eval cost scales linearly: O(N) routing test cases needed as specialists increase
- E2E cost scales linearly: O(N) end-to-end paths
- Proposer cost is independent of N (fixed number of hypotheses per wave)
- Cross-tree validation cost scales as O(N * T) where T = consuming trees

**With eval suite size (C cases):**
- Scoped eval cost scales linearly: O(C) calls per experiment
- Full eval cost scales linearly: O(C) calls per full-suite run
- The performance target of <5 min for 100 cases implies ~3s per case with 10-way parallelism

**With number of waves (W):**
- Total cost scales linearly: O(W * B * C) where B = branches per wave
- Session time scales linearly with W (assuming fixed wave size)
- Research memory grows as O(W * B), which affects proposer prompt size over time

**With shared agent consumer count (T trees):**
- L4 validation cost scales as O(T * C_per_tree)
- This is the most concerning scaling dimension. At T=50 trees with C=100 cases each, a single L4 experiment costs 5000 eval runs (~$5, ~500s).

---

## 8. Scalability Bottlenecks

### 8.1 What Breaks First

In order of likelihood:

**1. Cross-tree validation at scale (T > 10 trees)**
- At 10+ consuming trees, L4 experiments become prohibitively expensive
- 10 trees * 100 cases * 4 LLM calls = 4,000 calls per L4 experiment
- Mitigation: sampling-based validation (test a representative subset of trees), incremental validation (stop at first regression)

**2. Eval suite growth (C > 200 cases)**
- The full eval suite runs as part of cross-tree validation and periodic full-system checks
- At 500 cases, a full eval takes 500 * 3s / 10-parallel = 150s = 2.5 minutes (within target but leaving no margin)
- Mitigation: case importance sampling, early stopping for clearly-passing cases

**3. Research memory context overflow (>100 memories)**
- If the proposer includes all relevant memories in its prompt, the context window fills up
- At 200 experiments per session with ~50% producing useful memories, that is 100 memories * ~200 tokens each = 20K tokens of memory context
- Mitigation: retrieval-based memory (embed and retrieve top-K most relevant), memory consolidation

**4. Database query latency (>500 experiments)**
- Experiment listing, session summary, and briefing generation query all experiments
- At 500 experiments per session with JSON columns (scores, per_agent_scores, config_diffs), full-table scans become slow
- Mitigation: add indexes on session_id + wave_number + status; use materialized views for aggregates

**5. WebSocket broadcast scaling (>50 concurrent viewers)**
- The `LiveConnectionManager` iterates over all connections and sends to each one sequentially
- At 50 connections, a broadcast takes 50 * ~5ms = 250ms, blocking the event loop
- Mitigation: use Redis pub/sub for WebSocket fan-out; batch updates (aggregate multiple events into a single broadcast)

### 8.2 100+ Agent Configurations

With 100+ agents:

**Tree profile computation:** O(N) BFS remains linear, no issue.

**Eval suite size explosion:** 100 agents * 3 eval cases per agent (unit + routing + e2e) = 300 baseline cases. Add cross-tree and negative cases: ~500 cases. Manageable but requires efficient parallel execution.

**Proposer overwhelm:** The proposer must analyze 100 agents and identify the best optimization targets. This requires either:
- A diagnostic pass that scores all 100 agents and surfaces the top-K (K=10-20)
- Hierarchical analysis: first identify weak subtrees, then analyze agents within weak subtrees

**Per-agent scoring dimensionality:** With 100 per-agent dimensions + 5 global dimensions, Pareto analysis becomes meaningless (see Section 4.5). Hierarchical scoring is mandatory.

**Memory and state:** Each experiment stores `per_agent_scores` and `per_agent_config_diffs` as JSON. With 100 agents, each experiment's JSON payload is ~50KB. 500 experiments = ~25MB of JSON, which is manageable in PostgreSQL but will cause slow queries without careful indexing.

### 8.3 50+ Shared Agents with Complex Dependencies

This is where the architecture faces its most serious scaling challenge.

**Dependency graph complexity:**
- 50 shared agents, each consumed by 2-5 trees = 100-250 consumer links
- Some shared agents may depend on other shared agents (e.g., AuthAgent calls TokenValidator which is also a shared agent)
- Changes to deeply-shared agents cascade through multiple layers

**Validation explosion:**
- If shared agent S is consumed by trees T1...T5, and S depends on shared agent S2 which is consumed by T3...T7, changing S2 requires validating T1...T7 (union of S and S2's consumers)
- With 50 shared agents and complex dependency graphs, a single change could require validating 20+ trees

**Mitigation strategies:**

1. **Dependency-aware grouping.** Cluster shared agents by their consumer sets. Agents with identical consumers can be co-optimized and co-validated.

2. **Interface contracts (again).** If shared agents declare their contracts and changes are verified to not break contracts, consumer validation can be skipped for contract-preserving changes.

3. **Tiered validation:**
   - Tier 1: Run shared agent's own unit tests (fast, seconds)
   - Tier 2: Run contract compliance tests (moderate, tens of seconds)
   - Tier 3: Run consumer integration tests for top-K consumers by traffic (expensive, minutes)
   - Tier 4: Full consumer validation (very expensive, only for major changes)

4. **Dependency graph visualization.** The UI should show the full dependency graph with validation costs annotated, so operators can understand the blast radius before approving L4/L5 changes.

### 8.4 Long Training Sessions (500+ Experiments)

**State accumulation:**
- 500 experiments, each with config diffs, scores, and per-agent data
- The briefing generator queries all experiments in a session to compute aggregates
- The proposer (in production) would need to consider all previous experiments to avoid repeating failed approaches

**Memory pressure:**
- SQLAlchemy session with 500 loaded experiment objects, each containing JSON blobs
- Recommend: use server-side pagination for all list endpoints; implement session state snapshots rather than querying the full history

**Convergence detection:**
- After 200+ experiments, improvement rate typically drops below noise level
- The system needs an automatic convergence detector: "the last 20 experiments yielded <0.5% aggregate improvement; consider stopping or escalating to the next optimization level"

```python
class ConvergenceDetector:
    def __init__(self, window_size: int = 20, min_improvement_rate: float = 0.005):
        self.window_size = window_size
        self.min_improvement_rate = min_improvement_rate

    def check(self, experiment_scores: list[float]) -> dict:
        if len(experiment_scores) < self.window_size:
            return {"converged": False, "reason": "insufficient_data"}

        recent = experiment_scores[-self.window_size:]
        trend = (recent[-1] - recent[0]) / max(abs(recent[0]), 1e-8)

        if abs(trend) < self.min_improvement_rate:
            return {
                "converged": True,
                "reason": f"improvement_rate_{trend:.4f}_below_threshold",
                "recommendation": "escalate_level_or_stop",
            }

        return {"converged": False, "improvement_rate": round(trend, 4)}
```

---

## 9. Massive Search Spaces (100+ Agents)

### 9.1 Feasibility of Current Approach

At 100 agents, the search space is:
- L1 (instruction changes): 100 agents * ~unlimited instruction variations = effectively infinite
- L2 (tool changes): 100 agents * 2^T possible tool subsets (T = available tools per agent) = exponentially large
- L3 (routing changes): depends on orchestrator topology but easily 10^6+ combinations for 100-agent routing tables
- L4 (shared agent changes): affects all consumers, multiplying the effective search space
- L5 (structural changes): combinatorially explosive (add/remove/split/merge across 100 agents)

**BFS + Pareto at 100 agents: NOT feasible** as a complete exploration. The system must adopt a sampling-based approach that intelligently selects which agents and levels to explore.

### 9.2 Hierarchical Decomposition

**Level 1: Subtree identification.** Partition the 100-agent tree into 10-20 subtrees based on orchestrator routing boundaries. Each subtree has one orchestrator and 5-10 specialists.

**Level 2: Subtree prioritization.** Rank subtrees by:
- Average agent score (lower = higher priority)
- Traffic volume (higher = higher priority)
- Variance of agent scores (higher variance = more optimization headroom)
- Recency of last optimization (older = higher priority, for freshness)

**Level 3: Within-subtree optimization.** Apply LATS or MCTS within the prioritized subtree, treating it as an independent optimization problem. Fix all agents outside the subtree.

**Level 4: Cross-subtree interaction testing.** After optimizing each subtree, run full-system evals to detect cross-subtree interactions. If interactions are detected, expand the optimization scope to include both subtrees.

```python
class HierarchicalOptimizer:
    def __init__(self, tree: AgentTree, budget: int):
        self.tree = tree
        self.budget = budget
        self.subtree_optimizer = LATSOptimizer(...)

    def optimize(self) -> AgentTree:
        subtrees = self._partition_into_subtrees(self.tree)
        ranked = self._prioritize_subtrees(subtrees)

        budget_per_subtree = self.budget // len(ranked)

        for subtree in ranked:
            optimized = self.subtree_optimizer.optimize(
                subtree,
                budget=budget_per_subtree
            )
            self.tree = self._merge_subtree(self.tree, optimized)

            # Cross-subtree interaction check
            interaction_score = self._check_interactions(self.tree)
            if interaction_score < threshold:
                # Interaction detected; expand scope
                self._expand_optimization_scope(subtree, interaction_score)

        return self.tree
```

### 9.3 Agent Clustering

Agents can be clustered by behavioral similarity to reduce the effective search space:

**Clustering dimensions:**
- Role (orchestrator, specialist, workflow)
- Domain (billing, refunds, auth, tech support)
- Tool overlap (agents with similar tools likely have similar optimization needs)
- Score profile (agents with similar strength/weakness patterns)
- Instruction similarity (embedding-based clustering of instruction text)

**Cluster-level optimization:** If agents A, B, C are in the same cluster and an L1 optimization works for A, try transferring it to B and C. This is exactly what the research memory's `transferable_to` field is designed for, but the implementation is missing.

```python
from sklearn.cluster import KMeans
from sentence_transformers import SentenceTransformer

class AgentClusterer:
    def __init__(self):
        self.encoder = SentenceTransformer('all-MiniLM-L6-v2')

    def cluster(self, agents: list[Agent], n_clusters: int = 10) -> dict[int, list[Agent]]:
        # Encode agent characteristics into vectors
        features = []
        for agent in agents:
            # Combine instruction embedding with structural features
            instruction_embedding = self.encoder.encode(agent.instruction)
            structural_features = [
                float(agent.role == AgentRole.ORCHESTRATOR),
                float(agent.role == AgentRole.SPECIALIST),
                float(agent.role == AgentRole.SHARED),
                len(agent.tools) / 10.0,  # normalized tool count
                agent.score / 100.0,       # normalized score
            ]
            combined = np.concatenate([instruction_embedding, structural_features])
            features.append(combined)

        features = np.array(features)
        kmeans = KMeans(n_clusters=n_clusters, random_state=42)
        labels = kmeans.fit_predict(features)

        clusters = {}
        for agent, label in zip(agents, labels):
            clusters.setdefault(int(label), []).append(agent)

        return clusters
```

### 9.4 Dimensionality Reduction

For 100+ agents with 5 scoring dimensions each, the optimization landscape is 500+ dimensional. Direct optimization in this space is infeasible. Dimensionality reduction approaches:

**1. PCA on agent scores.** Compute PCA across all agents' score vectors. Typically, 2-3 principal components explain 80%+ of variance. Optimize in the reduced space.

**2. Factor analysis.** Identify latent factors (e.g., "overall quality," "safety vs speed tradeoff," "routing competence") that drive agent scores. These factors become the optimization targets.

**3. Attention-based selection.** At each optimization step, use an attention mechanism to select which agents/dimensions to focus on. The attention weights are learned from previous experiment outcomes.

**4. Information-theoretic selection.** Compute the mutual information between each agent's score and the overall system score. Agents with high mutual information are "critical" and should be optimized first. Agents with low mutual information can be deferred.

---

## 10. Non-Stationary Objectives

### 10.1 Changing User Preferences

During a multi-hour optimization session, the user's priorities might shift:
- Initially focused on routing accuracy, later shifts to safety
- New business requirement emerges mid-session (e.g., "compliance team says we need 95% safety, not 90%")
- A competitor launches a feature that changes what "good" looks like

**Current handling:** None. The `category_weights` and constraint floors are set during configuration and never updated during a session.

**Recommendations:**
1. Allow mid-session weight adjustment via the config wizard. Re-score all experiments with new weights without re-running them.
2. Implement a "what-if" mode: show how the experiment rankings would change under different weight profiles.
3. Constraint floor changes should trigger re-validation of all KEPT experiments against new floors. Some may need to be REVERTED retroactively.

### 10.2 Concept Drift in Production Conversations

Agent configurations optimized on today's eval suite may degrade over time as:
- Customer vocabulary shifts (new products, new terminology)
- Business processes change (new refund policies, new escalation procedures)
- User demographics shift (different support patterns)

The eval suite becomes stale. An agent that scores 0.90 on the eval suite might score 0.70 on real production conversations.

**Detection mechanisms:**
1. **Production eval sampling.** Periodically sample production conversations and score them with the same judge. Compare production scores to eval scores. Divergence indicates drift.
2. **Eval case freshness tracking.** Track when each eval case was last updated. Flag cases older than N days for review.
3. **Distribution monitoring.** Track the distribution of user queries in production and compare to the eval suite. If new query clusters emerge that are not covered by eval cases, auto-generate new cases.

```python
class DriftDetector:
    def __init__(self, window_size: int = 100, threshold: float = 0.05):
        self.window_size = window_size
        self.threshold = threshold
        self.production_scores = []
        self.eval_scores = []

    def observe_production(self, score: float) -> None:
        self.production_scores.append(score)
        if len(self.production_scores) > self.window_size:
            self.production_scores.pop(0)

    def observe_eval(self, score: float) -> None:
        self.eval_scores.append(score)
        if len(self.eval_scores) > self.window_size:
            self.eval_scores.pop(0)

    def check_drift(self) -> dict:
        if len(self.production_scores) < self.window_size or len(self.eval_scores) < self.window_size:
            return {"drift_detected": False, "reason": "insufficient_data"}

        prod_mean = np.mean(self.production_scores)
        eval_mean = np.mean(self.eval_scores)
        gap = eval_mean - prod_mean

        if gap > self.threshold:
            return {
                "drift_detected": True,
                "eval_mean": round(eval_mean, 4),
                "production_mean": round(prod_mean, 4),
                "gap": round(gap, 4),
                "recommendation": "update_eval_suite_with_production_samples",
            }

        return {"drift_detected": False, "gap": round(gap, 4)}
```

### 10.3 Online vs Batch Optimization

**Batch optimization (current model):** Collect an eval suite, configure a session, run many experiments, deploy the best result. Then repeat.

**Online optimization (future model):** Continuously monitor production performance, automatically propose and test improvements, deploy small changes incrementally.

**Hybrid approach (recommended for v4):**
1. Batch sessions for major optimization campaigns (new tree, major policy change)
2. Online monitoring + automatic small adjustments between sessions (L1 instruction refinements based on production failures)
3. Automatic eval suite update from production samples
4. Alert-triggered sessions: when production metrics degrade below a threshold, automatically start a targeted optimization session

```
Production Traffic
     │
     ▼
┌─────────────┐     ┌──────────────────┐
│  Monitoring  ├────►│  Drift Detector   │
│  Pipeline    │     └────────┬─────────┘
└─────────────┘              │
                              │ drift_detected
                              ▼
                    ┌──────────────────┐
                    │  Auto-Session     │
                    │  (L1 scope only)  │
                    └────────┬─────────┘
                              │
                              ▼
                    ┌──────────────────┐
                    │  Canary Deploy    │
                    │  (5% traffic)     │
                    └────────┬─────────┘
                              │ pass?
                              ▼
                    ┌──────────────────┐
                    │  Auto-Promote     │
                    │  or Revert        │
                    └──────────────────┘
```

### 10.4 Eval Distribution Shifts

Even within a single session, the eval distribution changes as the tree improves:
- Cases that were hard become easy after optimization
- Cases that were easy might become harder if a change has unexpected side effects
- The informational value of each case changes with every experiment

**Active eval management:**
1. After each wave, re-score a random sample of the full eval suite (not just the scoped subset) to detect distribution shifts.
2. Maintain a "difficulty score" per eval case (based on historical pass rates). Use this to select informative cases for future scoped evals.
3. Generate new eval cases targeting discovered weaknesses, not just the original eval suite.
4. Retire eval cases that have been trivially passing for the last K experiments (they no longer contribute useful signal).

---

## 11. Production Deployment Gaps

### 11.1 Monitoring, Alerting, Observability

**What exists:** WebSocket-based live updates during training sessions. Per-experiment scores in the database. A briefing generator for post-session summaries.

**What's missing:**

1. **Structured logging.** No structured logging framework. Engine operations, API calls, and eval results should emit structured logs (JSON) with correlation IDs for tracing.

2. **Metrics pipeline.** No Prometheus/DataDog/CloudWatch integration. Key metrics to track:
   - Experiments per minute (throughput)
   - Eval case execution latency (p50, p95, p99)
   - LLM API error rate and retry count
   - Active WebSocket connection count
   - Database query latency
   - Session convergence rate (improvement per wave)

3. **Distributed tracing.** A single experiment touches the proposer, eval runner, scorer, and potentially cross-tree validator. Without tracing (OpenTelemetry), debugging a slow or failed experiment requires manual log correlation.

4. **Alerting rules:**
   - Alert if eval latency exceeds 2x the target (<90s scoped, <10 min full)
   - Alert if LLM API error rate exceeds 5%
   - Alert if a session has 5+ consecutive REVERTED experiments (stuck in a local minimum)
   - Alert if database storage exceeds 80% capacity
   - Alert if WebSocket connections exceed 100 (fan-out bottleneck)

5. **Production agent monitoring.** After deployment, the system should monitor production agent performance:
   - Real-time routing accuracy (does the orchestrator route correctly?)
   - User satisfaction proxies (conversation length, escalation rate, repeat contacts)
   - Safety incident rate
   - Latency per agent in the chain

### 11.2 Cost Management and Budget Controls

**What exists:** `Experiment.tokens_used` field tracks per-experiment token consumption.

**What's missing:**

1. **Session budgets.** A training session should have a maximum cost budget (in dollars or tokens). The system should stop proposing new waves when the budget is exhausted.

```python
class BudgetManager:
    def __init__(self, max_cost_usd: float):
        self.max_cost_usd = max_cost_usd
        self.spent_usd = 0.0

    def record_cost(self, cost_usd: float) -> None:
        self.spent_usd += cost_usd

    def can_proceed(self) -> bool:
        return self.spent_usd < self.max_cost_usd

    def remaining(self) -> float:
        return max(0, self.max_cost_usd - self.spent_usd)

    def estimated_waves_remaining(self, avg_cost_per_wave: float) -> int:
        return int(self.remaining() / max(avg_cost_per_wave, 0.01))
```

2. **Per-level cost tracking.** Report how much was spent on L1 vs L2 vs L3 vs L4 experiments. This informs budget allocation for future sessions.

3. **Cost-adjusted scoring.** An experiment that yields +0.02 improvement for $0.10 is more efficient than one that yields +0.03 for $5.00. The Pareto scorer should optionally include cost as a dimension.

4. **Rate limiting.** Protect against runaway sessions that make excessive LLM API calls. Implement token-bucket rate limiting on the proposer and eval runner.

5. **Cost forecasting.** Before starting a session, estimate the total cost based on tree size, eval suite size, and allowed levels. Surface this estimate in the UI.

### 11.3 Multi-Tenancy

**What exists:** No multi-tenancy support. The system assumes a single user/team.

**What's missing:**

1. **Tenant isolation.** Each organization or team should only see their own trees, sessions, and experiments. Implement row-level security or separate schemas per tenant.

2. **Resource quotas.** Per-tenant limits on trees, agents, sessions, experiments, eval cases, and LLM API usage.

3. **Authentication and authorization.** No auth layer exists. Need OAuth2/OIDC integration with role-based access:
   - Admin: create trees, start sessions, deploy
   - Operator: start sessions, view results
   - Viewer: read-only access to briefings and results

4. **Audit logging.** Every state-changing operation (create tree, start session, deploy, rollback) should be logged with who did it and when.

### 11.4 A/B Testing Integration

**What exists:** Canary deployment with percentage-based traffic splitting.

**What's missing:**

1. **Statistical A/B test framework.** The canary deployment needs to collect metrics from both control (current) and treatment (candidate) groups and compute statistical significance.

2. **Automated experiment duration calculation.** Given the required minimum detectable effect (MDE), daily traffic volume, and baseline conversion rate, calculate how long the A/B test needs to run.

3. **Guardrail metrics.** In addition to the primary metric (composite score), monitor guardrail metrics (safety, latency, error rate) that should not degrade beyond a threshold, even if the primary metric improves.

4. **Multi-armed bandit option.** For fast-moving environments, Thompson Sampling or UCB-based traffic allocation can outperform fixed-percentage A/B tests by automatically routing more traffic to the winning variant.

### 11.5 Rollback Safety

**What exists:** `Deployment.rollback_configs` field stores previous configs. `DeploymentStatus.ROLLED_BACK` status.

**What's missing:**

1. **Automated rollback triggers.** Define conditions under which the system automatically rolls back without human intervention:
   - Safety score drops below 0.85 (below the 0.90 floor with margin)
   - Error rate exceeds 5%
   - P95 latency exceeds 2x baseline
   - Any production safety incident is flagged

2. **Rollback verification.** After rolling back, verify that the previous configuration is restored correctly by running a quick health check.

3. **Rollback chain.** If the previous config was also problematic (e.g., you deployed A, rolled back to B, but B also has issues), the system needs to support rolling back to C (the config before B). This requires a full deployment history chain.

4. **Partial rollback.** If a full-tree deployment regresses one agent but improves others, roll back only the regressed agent while keeping the improvements.

### 11.6 Compliance and Audit Trails

**What exists:** `created_at` timestamps on most entities. `Deployment.approved_by` field.

**What's missing:**

1. **Immutable audit log.** Every experiment configuration change, eval result, scoring decision, and deployment action should be written to an append-only audit log. This log should be tamper-resistant (e.g., hash-chained entries).

2. **Configuration provenance.** For any deployed agent configuration, trace back to: which experiment produced it, what eval cases were run, what scores were achieved, who approved it.

3. **Eval case provenance.** Track whether eval cases were auto-generated, manually created, or derived from production data. For compliance, certain industries require that test cases be reviewed by humans.

4. **Data retention policies.** How long are experiment results, eval scores, and configuration snapshots retained? This matters for regulated industries.

5. **Bias and fairness auditing.** The eval suite should include demographic fairness tests (does the agent treat different user groups equitably?). The system should track fairness metrics alongside performance metrics.

6. **Explainability reports.** For each deployed change, generate a human-readable explanation: "We changed BillingAgent's instruction to explicitly require invoice lookup before responding. This was tested against 50 eval cases and improved billing accuracy from 58% to 85% without regressing safety (maintained at 93%)."

---

## 12. Recommendations for v4

### 12.1 Critical Path (Must Have)

1. **Implement actual eval execution engine.** This is the single most important missing piece. Without real evaluation, everything else is theater. Integrate with Gemini Flash for agent execution and an LLM judge for scoring.

2. **Integrate LLM into the proposer.** Call Gemini 2.5 Pro with tree profile, diagnostics, research memory, and wave history. Generate contextual, specific hypotheses.

3. **Connect proposer to research memory.** Embed memories for retrieval, include top-K relevant memories in the proposer prompt, enforce anti-patterns.

4. **Replace weighted-sum scoring with proper Pareto analysis.** Implement NSGA-II-style non-dominated sorting for experiment ranking. Present the Pareto frontier to users, not a single composite number.

5. **Add statistical significance to eval comparisons.** Bootstrap confidence intervals. Only KEEP experiments with statistically significant improvement. Report confidence intervals in the UI.

6. **Implement configuration versioning.** Every agent config mutation creates an immutable version. Support diff between any two versions. Enable full rollback to any historical version.

### 12.2 High Priority (Should Have)

7. **Replace BFS exploration with LATS.** Implement MCTS with UCB1 for search, LLM for expansion/reflection. Integrate with research memory for informed hypothesis generation.

8. **Implement statistical cross-tree validation.** Replace strict pass-all with significance testing. Support traffic-weighted validation.

9. **Add convergence detection.** Automatically detect when a session has plateaued and recommend level escalation or termination.

10. **Implement session budgets.** Token and cost tracking with enforced limits. Cost-adjusted scoring as an optional Pareto dimension.

11. **Add structured logging and metrics.** OpenTelemetry tracing, Prometheus metrics, structured JSON logging.

12. **Implement wave conflict detection.** Before launching parallel branches, verify they target non-overlapping agents. Merge successful branches with interaction testing.

### 12.3 Medium Priority (Nice to Have)

13. **Hierarchical decomposition for large trees.** Subtree partitioning, prioritization, and independent optimization.

14. **Agent clustering for knowledge transfer.** Embedding-based clustering of agents. Automatic transfer of successful patterns to cluster peers.

15. **Adaptive scoping.** Expand eval scopes based on observed cross-scope interactions. Shrink scopes when consistently unnecessary.

16. **Online monitoring pipeline.** Production performance tracking, drift detection, automatic session triggering.

17. **Multi-tenancy and auth.** Row-level isolation, RBAC, audit logging.

18. **Bayesian sub-optimizer for continuous parameters.** GP-based optimization of temperature, confidence thresholds, routing weights.

### 12.4 Future Exploration

19. **L5 structural optimization.** Agent splitting, merging, addition, and removal. Requires topology search and automated agent bootstrap.

20. **Multi-armed bandit deployment.** Thompson Sampling for automatic traffic allocation during canary phases.

21. **Fairness-aware optimization.** Include demographic fairness metrics in the Pareto analysis.

22. **Federated optimization.** Multiple organizations optimizing shared library agents collaboratively without sharing proprietary tree data.

23. **Self-improving eval suites.** Automatically generate new eval cases from production failures and discovered weaknesses. Retire stale cases.

---

## Appendix A: Glossary

| Term | Definition |
|---|---|
| Agent Tree | A hierarchical configuration of orchestrator, specialist, and workflow agents |
| Blast Radius | The set of agents and eval scopes affected by a proposed change |
| Cross-Tree Validation | Evaluating a shared agent change against all consuming trees |
| Eval Case | A single test scenario with input, expected output, and scoring criteria |
| Eval Suite | A collection of eval cases organized by level and category |
| Experiment | A single hypothesis execution: propose change, apply, evaluate, score |
| Impact Points | The Pareto score of an experiment result (currently weighted-sum * 10) |
| KEPT | An experiment that passed all constraints and improved the tree |
| LATS | Language Agent Tree Search — MCTS enhanced with LLM reasoning |
| MCTS | Monte Carlo Tree Search — search algorithm balancing exploration and exploitation |
| Optimization Level | L1-L5 stratification of change types by scope and blast radius |
| Pareto Frontier | The set of solutions where no solution is strictly better on all dimensions |
| Research Memory | Persistent storage of experiment insights for proposer reuse |
| REVERTED | An experiment that failed constraints or regressed performance |
| Scoped Eval | Running a subset of the eval suite targeted to the change's blast radius |
| UCB1 | Upper Confidence Bound — exploration-exploitation formula for MCTS |
| Wave | A batch of 2-4 parallel experiments targeting different agents/levels |

## Appendix B: Data Model Gaps

Missing tables/fields identified during analysis:

| Entity | Missing Field/Table | Purpose |
|---|---|---|
| Agent | `version_id` (FK to AgentVersion) | Configuration versioning |
| NEW: AgentVersion | `agent_id`, `version_number`, `config_json`, `created_at` | Immutable config snapshots |
| TrainingSession | `budget_usd`, `spent_usd`, `budget_tokens`, `spent_tokens` | Cost management |
| TrainingSession | `convergence_status`, `convergence_wave` | Convergence tracking |
| Experiment | `confidence_interval_lower`, `confidence_interval_upper` | Statistical significance |
| Experiment | `cost_usd` | Cost tracking (not just tokens) |
| EvalCase | `difficulty_score`, `last_passed_at`, `pass_rate` | Active case management |
| EvalCase | `production_source_id` | Provenance from production |
| NEW: AuditLog | `entity_type`, `entity_id`, `action`, `actor`, `payload`, `timestamp` | Compliance |
| NEW: DriftCheck | `tree_id`, `eval_mean`, `production_mean`, `gap`, `checked_at` | Drift detection |
| Deployment | `auto_rollback_threshold`, `monitoring_duration_minutes` | Automated rollback |
| ResearchMemory | `confidence_score`, `validation_count` | Memory reliability |
| ResearchMemory | `embedding_vector` | Semantic retrieval |

## Appendix C: Performance Budget Breakdown

Target: Single experiment completes in <2 minutes.

```
Phase                          Target    Current (synthetic)
─────────────────────────────────────────────────────────
Hypothesis generation           5s        <1s (no LLM)
Config application              2s        <1s (no application)
Sandbox deployment              10s       0s (no sandbox)
Scoped eval (30 cases, 5||)     30s       <1s (fake scores)
Scoring + constraint check      1s        <1s
Cross-tree validation (if L4)   60s       <1s (comparison only)
Memory extraction               5s        <1s (no LLM)
DB persistence                  2s        <1s
─────────────────────────────────────────────────────────
Total (L1/L2)                   55s       ~2s
Total (L4)                      115s      ~2s
Budget remaining for overhead   5-25s     N/A
```

The 2-minute budget is tight for L4 experiments. Optimization levers:
- Parallel eval case execution (5-10 way parallelism)
- Cached eval results for unchanged agent paths
- Early stopping when a constraint violation is detected
- Incremental cross-tree validation (stop at first regression)

## Appendix D: LLM Cost Model

Assumptions based on Gemini 2.5 pricing (March 2026):

| Model | Input (per 1M tokens) | Output (per 1M tokens) | Typical call |
|---|---|---|---|
| Gemini 2.5 Pro | $1.25 | $10.00 | 2K in, 1K out = $0.0125 |
| Gemini 2.5 Flash | $0.15 | $0.60 | 1K in, 500 out = $0.00045 |

Per-experiment costs (estimated):

```
Component          Model       Calls    Cost/call    Total
────────────────────────────────────────────────────────
Proposer           Pro         1        $0.013       $0.013
Agent execution    Flash       90       $0.0005      $0.045
Judge scoring      Flash       30       $0.0005      $0.015
Memory extraction  Pro         1        $0.013       $0.013
────────────────────────────────────────────────────────
Total per experiment (L1-L3)                         $0.086
Cross-tree (3 trees, L4)      Flash    360    $0.0005     $0.180
Total per experiment (L4)                             $0.266

Session (200 experiments, 20% L4):
  160 * $0.086 + 40 * $0.266 = $13.76 + $10.64 = $24.40
```

This is very economical. A full optimization session costs less than $25 in LLM calls. The primary cost driver is cross-tree validation for L4 experiments. Cost optimization should focus on reducing cross-tree validation calls through sampling and early stopping.

---

*End of analysis. This document should be revisited after each major v4 milestone to update findings and track resolution of identified gaps.*

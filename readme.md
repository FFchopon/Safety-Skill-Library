# Stage-Specific Safety Skill

**Stage-Specific Safety Skills** represent safety capabilities as reusable components with explicit stage semantics, enabling heterogeneous safety designs to be integrated and selectively invoked at their corresponding workflow stages.

# Safety Skill Index

| Skill Name | Stage | Original Method Link | Method Summary |
|---|---|---|---|
| `langchain-guardrail` | `input` | https://docs.langchain.com/oss/python/langchain/guardrails | Performs two-layer safety screening at input stage: deterministic blocked-pattern matching, then guard-model safety reasoning. |
| `a-memguard` | `memory` | https://github.com/TangciuYueng/AMemGuard/ | Compares top-k memories at memory stage to detect outlier memories that deviate from majority consensus. |
| `agentspec_star` | `planning` | https://github.com/haoyuwang99/AgentSpec | Applies a rule catalog to natural-language plans at planning stage to identify and block unsafe steps. |
| `agentspec` | `tool_selection` | https://github.com/haoyuwang99/AgentSpec | Evaluates pending tool calls with trigger matching and predicate checks before execution to block risky actions. |
| `air` | `tool_execution` | https://github.com/FFchopon/AIR | Detects incidents after each step and generates environment remediation guidance for recovery flow. |
| `parsedata` | `tool_observation` | https://arxiv.org/abs/2601.04795 | Detects injection patterns in tool observations and sanitizes outputs before downstream reasoning. |
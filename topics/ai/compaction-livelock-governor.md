# Detect and stop context-compaction livelock in coding agents

## What it is / use when

A harness can repeatedly discard the very evidence required for the next operation. The agent re-reads file A, compaction evicts B, it re-reads B, and compaction evicts A. Even a cooperative scripted model can get trapped. Use this pattern for long-running repository agents, especially when compaction thresholds, tool schemas, or session restoration are configurable.

This differs from a model repeatedly trying the same failing build: the context management mechanism itself can make progress impossible.

## Implementation proposal

Preflight using the same token estimator used by the actual compactor:

~~~text
floor = system + active tools + mandatory task context
available = compaction_trigger - floor - retained_summary - overhead
if available <= 0: reject configuration
if estimated_next_working_set > available:
    reduce optional context or split task; otherwise stop explicitly
~~~

Measure serialized requests including wrappers, reserved output and tool response overhead. A working set is the evidence that needs to be simultaneously available for a particular operation, not total repository size. Test resumed sessions too. Keep verified completed subgoals in an external revision-bound ledger, not an ever-growing natural-language summary. Compact the ledger into references only when the verifier can recover the details.

Instrument the trusted harness or provider gateway, outside the mutable worktree:

~~~text
RUNNING -> COMPACTING -> RUNNING
          | no external progress for K epochs
          v
CONTEXT_STALLED -> CHECKPOINTED -> REPLAN or NEEDS_REVIEW
~~~

Maintain a durable per-run count of compaction epochs, consecutive summary calls, actual token/cost usage, and observed progress. The experimental paper uses K=3 and a 3K consecutive-summary limit. Start with these as calibration candidates, not universal constants.

~~~python
# Pseudocode: trusted executor events, not model assertions.
def on_event(run, event):
    account_cost_and_time(run, event)
    if new_revision_bound_evidence(event, run):
        run.no_progress_epochs = 0
    elif verified_new_effect(event, run):
        run.no_progress_epochs = 0
    if event.type == "compaction_epoch":
        run.no_progress_epochs += 1
    if event.type == "summary_request":
        run.consecutive_summaries += 1
    elif event.type == "agent_turn":
        run.consecutive_summaries = 0
    if (run.no_progress_epochs >= run.K
        or run.consecutive_summaries >= 3 * run.K
        or hard_budget_exhausted(run)):
        persist_checkpoint_and_evidence(run)
        cancel_provider_and_worker(run)
        mark_terminal(run, "CONTEXT_STALLED")
~~~

Count novel useful read evidence by content hash/normalized spans and source revision; repeated reads and summary responses do not reset progress. The published governor used textual novelty and novel write call signatures (even failures); for our executor prefer confirmed state changes or independently validated artifacts instead. Keep independent absolute call/time/cost limits because many requests may occur within one epoch or noise may fool novelty detection.

On recovery, allow at most one explicitly budgeted fresh session with smaller tool catalog or split subgoal; rehydrate from the verified ledger and current worktree. Reconcile ambiguous external effects before resuming; never reset the global budget or treat a governor stop as task success. Publish only after independent acceptance of the actual artifact.

## Evidence and limits

Xu et al., 17 December 2026 preprint, reproduced cycles in six released harnesses and predicted 60/62 held-out configuration outcomes. Their frozen monitor blocked all 48 scripted loop trials while allowing 48 scripted controls, cutting forwarded prompt tokens by 86.8–99.8% in loop trials. Development also had four premature stops; real-model runs were not paired deterministic samples and some stopped runs might have succeeded. These are controlled tasks, not measured fleet defect rates. The proposed stronger effect detector above has not been evaluated by the paper.

## Experiment

Build a fixture with three independently sized files, a task requiring their joint content, and a scripted cooperative model that asks for absent evidence. Sweep compaction threshold, retained summary and tool-schema size. Compare baseline, governor-only, and external ledger plus governor. Include successful multi-compaction and legitimate repeated-read controls; inject noisy timestamps and failed writes. Measure completed tasks, false stops, tokens wasted, recovery success and invalid success claims. Require no publication on terminal failure; use a fixed absolute spend limit in every arm.

## Sources

- Xu et al., Self-Induced Livelock in LLM Agent Harnesses (2026-12-17): https://arxiv.org/abs/2612.29384
- Full text, especially sections 4–7: https://arxiv.org/html/2612.29384v1

## Related

- [Deterministic outer loop](deterministic-outer-loop-agent-platform.md)
- [Layered scoped agent memory](layered-scoped-agent-memory.md)
- [Bounded platform recovery](agent-platform-capacity-isolation.md)

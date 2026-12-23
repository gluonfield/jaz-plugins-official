---
name: agent-council
description: Run independent Jaz threads with strong, distinct models selected from the live catalog and synthesize their findings. Use for requested councils or multiple model perspectives, open-ended architecture and product decisions, and high-stakes questions where fresh analysis can catch blind spots. Skip for narrow edits and simple lookups.
---

# Agent Council

A council gives the same problem to strong models working independently. Each seat is a full agent run, so convene one when more perspectives can change the outcome.

## Select the models

1. Call `list_agent_options({})` to find candidates. Apply the user's model, provider, reasoning and cost overrides, and account for access and quota limits. If the shortlist leaves gaps, use any model search advertised by the catalog within those constraints.
2. Rank eligible candidates by capability, flagship tier and task fit. Count the same base model once across aliases, variants, agents and routing providers. Select up to three models, giving comparably strong candidates from unrepresented model providers or families priority. Break ties in favor of families outside your own.
3. Pass the user's required effort as `thinking` where it applies, otherwise use the highest setting the model supports in `reasoning.efforts`. Leave `thinking` unset when the model has no selectable effort.

## Run the council

- Give each seat the same self-contained task with the goal, inputs, file paths and expected result. Ask for evidence, assumptions, confidence, risks and what would change the conclusion. Encourage calculations, scripts or other verification when they help.
- Reuse an idle thread when its model and effort match and it can still give an independent view. Otherwise call `create_thread` for each authorized seat with the catalog's agent name, exact model ID, a task-specific slug and the prompt. Pass the model's `model_provider` as `modelProvider` when supplied. Seats that edit code need `worktree: true` and disjoint file scopes.
- Use returned `threadId` values with `wait_threads` and `read_thread`. `wait_threads` waits up to 50 seconds and can return when one seat finishes or needs input. Address seats that need input and continue waiting on active seats. Use `send_message_to_thread` for follow-ups and `stop_thread` to end a seat that is no longer useful.
- If a seat cannot run, use the same selection rules to fill the vacancy. If fewer than three can run, report the coverage gap and proceed with the available perspectives. Do your own analysis while seats work.

## Synthesize

1. Compare claims, supporting evidence, assumptions and blind spots across the reports and your own analysis.
2. Give the best-placed seat a targeted follow-up when evidence is missing or conclusions conflict. Share the exact evidence and ask what it supports, including plausible dissenting views.
3. Lead with one integrated answer and an actionable conclusion. Resolve disagreements by weighing the evidence. If a disagreement remains, explain the deciding question and why it matters. Give individual reports only when the user requests them or the disagreement itself is the deliverable.

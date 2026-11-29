# Tapedeck

Tapedeck is a planned local proxy for testing LLM agent harnesses. It sits between an agent and the model API, so an agent joins by changing its base URL, with no change to its code. It speaks two API formats: Anthropic Messages and OpenAI-compatible.

**Status: planning.** There is no code yet. Everything below describes what Tapedeck is meant to do, not what it does today.

## Planned features

1. **Fault injection.** Make the model API or the agent's tools misbehave on purpose:
   - from the model API: timeouts, 429 and 5xx responses, a streamed response cut off part way, truncated output, malformed tool-call JSON, context that is too long, high latency;
   - from tools: errors, empty results, timeouts, output that is too large.
2. **Recording and deterministic replay.** Record the requests and responses of a run and replay them exactly, with detection of the point where a replayed run diverges from the recording.
3. **Profiling.** Break a run down by tokens, latency, tool time and retries.

## What it is for

Comparing harnesses fairly: the same tasks, the same model and the same faults, with only the harness changed. Questions it should answer include whether a harness retries without end, whether it writes truncated output into a file, whether it crashes on malformed tool-call JSON, and how many extra tokens and how much extra cost a fault causes.

A fault configuration and its random seeds are held back during development and run only at the end, so no harness, including the author's own, is tuned to the faults it will be measured on.

## Related project

The first harness it will test is Wippen, a coding agent harness written alongside it in [LLM-Applications-and-Agents](https://github.com/Sumire-no-kai/LLM-Applications-and-Agents), starting with that repository's hand-written agent loop (`Harness/01-agent-loop/agent.py`). The two projects share a task set and its graders but no code: they work together only through the model's base URL, the harness's command-line interface and plain JSON files.

## Language

TypeScript.

# Repository guidance

- Tapedeck is a local proxy for testing LLM agent harnesses: fault injection, recording and deterministic replay, and profiling. It speaks Anthropic Messages and OpenAI-compatible APIs. Written in TypeScript.
- It is developed alongside Wippen, the coding agent harness in `../LLM-Applications-and-Agents` (`wippen/`, Python). The two repositories share no code. They meet only through interfaces: the harness's configurable model base URL, its command-line interface (evaluations run the harness as a command, never import it), and plain JSON files. The harness's transcript and Tapedeck's recordings are separate formats for separate purposes; do not merge them.
- Keep comparisons fair: the same tasks, the same model and the same faults, with only the harness changed. Say in any report that the author's own harness takes part. Keep a held-out fault configuration and seeds that are not used during development.
- Do not state numbers that were not measured, and say how and when any measurement was made.
- The README describes what readers will find here. Keep it to the project itself.
- The author writes the code, so prefer guidance, skeletons and review over writing whole features unasked.

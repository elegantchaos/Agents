# Evaluation Evidence Reconciliation

[Agents PR #55](https://github.com/elegantchaos/Agents/pull/55) retains three observations from the original November evaluation. The later private archive on the Models volume records different configurations, tasks and isolation controls.

- The [256k Coder Next run](../evaluations/results/2026-11-19-qwen-coder-next-stopped.md) establishes how that configuration behaved up to an operator stop. It records paging, very slow generation and a test crash in the unfinished candidate.
- The [direct-server calibration](../evaluations/results/2026-11-19-qwen36-direct-64k.md) records the system-message ordering failure and successful tool round trip after normalization. Later Claude Code and Ollama coding runs exercise a different transport.
- The [64k Ollama run](../evaluations/results/2026-11-19-qwen36-ollama-64k-coding.md) ties signal 5 to reproducible parser traps in that candidate. In the 4 December 96k Qwen3.6 MLX fractional run, the independent test processes also exited with signal 5. The cause of that later failure remains open. The later result also records changes to original tests.

The isolated runner and separate grader supersede the early manual procedure for local Claude Code and Ollama runs. The 2 December Muse fractional retest passed both independent validation steps. Its AgentTools test log shows the independent fractional suite running. The [evaluation guide](../documentation/Coding%20Harness%20Evaluation.md) now requires evidence that the intended suite ran. The original November suite selection problem stays in the historical report.

No candidates were rerun or changed in this reconciliation. Results apply to the recorded model, configuration, task and harness.

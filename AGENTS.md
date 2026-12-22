<!-- BEGIN kaggle-strategy-sources -->
## Private validation and original work

Use our own research, code and experiments on competition-authorized inputs. Judge models and submissions only by private validation. Never retrieve, record or use public leaderboard scores, standings or rankings. Do not run leaderboard probes or use standings to prioritize work. A submission receipt may record the file digest, entry ID, time and processing status.

- Freeze the metric, splits, comparison and decision rule before an experiment. For tabular tasks use fold-honest out-of-fold predictions. For simulators or exact objectives use private matched trials or the official local verifier. Keep model selection inside the appropriate training partitions. Report negative results.
- Chris Deotte's own Kaggle and GitHub work is the sole exception for external competition ideas. Check authorship, trace the mechanism and write an independent implementation. Exclude other competition sources, solution imports, derived copies, third-party predictions, public ensembles and pretrained competition weights. Do not follow links to other competitors' work.
- Official rules, competition data, host clarifications, scoring tools and software documentation remain available for factual checks. Where commissioned, academic sources may explain methods and validation principles. Test any hypothesis in our own implementation.
- Apply these rules to every directory, agent, script and scheduled workflow. They override older directions about competition sources, harvesting, public scores, probes and filling submission quotas. Keep stricter project data, safety and resource limits.

### Reusable Kaggle skills

Use the relevant repository skill under `.agents/skills/`. Each folder contains a `SKILL.md`.

| Task | Skill |
|---|---|
| Trace a method to its source, check transfer assumptions and record a private experiment | `kaggle-deotte-research` |
| Audit digits, bins, nested target encodings and interaction shrinkage | `kaggle-encoding-ladder` |
| Test conditional residuals, unusual values and dependence beyond marginals | `kaggle-context-residuals` |
| Compare causal row likelihood, order pooling and discriminative refinement | `kaggle-conditional-rows` |
| Verify incremental gains, nesting and export integrity | `kaggle-private-blends` |

Apply the tabular skills only to relevant problems. Keep private run records out of reusable guidance.
<!-- END kaggle-strategy-sources -->

# NeuroGolf Lab Agent Notes

Use this repo as an ARC/NeuroGolf solving workbench, not as a place to hand-write ONNX files directly.

## Primary Workflow

1. Inspect task JSON in `client/dist/tasks/` or `client/public/tasks/`.
2. Form a transformation hypothesis.
3. Build a graph using the same node JSON shape the GUI emits.
4. Submit through `/api/export`.
5. Treat backend validation as the gate. A graph is not successful unless validation passes.
6. Hugging Face upload happens only after validation passes.

## Human + Agent Collaboration

- The human uses the browser GUI to inspect grids, connect nodes, edit constants/attributes, and export.
- The agent may use `scripts/agent_export.py` for headless attempts.
- If the agent finds a useful graph, explain the node/edge recipe so the human can recreate or inspect it in the GUI.
- Do not bypass the compiler by writing ONNX directly except for diagnostic comparison.

## Headless Export

Color remap shortcut:

```bash
python3 scripts/agent_export.py --task task276 --color-remap '{"6":2}'
```

Graph JSON:

```bash
python3 scripts/agent_export.py --task task010 --graph graph.json
```

The helper posts to the same `/api/export` endpoint as the GUI.

## Safety

- Do not print `.env` values.
- Do not commit secrets, tokens, logs, build output, archives, or dependency folders.
- Keep runtime hosts and tunnels in local deployment notes, not public source docs.
- Run `python3 -m pytest -q` and `cd client && npm run build` before commits.

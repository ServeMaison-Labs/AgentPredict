# AgentPredict
Measure how well agents predict simulated peers and where predictions fail on unfamiliar agents.

## Experiment v0.1
Learn a binary peer transition model from a fixed training prefix, then evaluate frozen predictions on familiar and shifted peers. No future observations enter training.

Open play.html directly or serve with python3 -m http.server 8000. Run node --test test.mjs and node scripts/benchmark.mjs. See docs/RESEARCH.md. MIT license.

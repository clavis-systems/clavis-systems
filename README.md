# Hi, I'm Emanuele

I'm an independent researcher in Italy. Most of my work is on one question: what can the software around an AI
agent, the host, know and do so that the model makes fewer avoidable mistakes? I also work on problems in
mathematics, with computer searches and proofs checked in Lean.

## Mathematics

Two OEIS entries in my name, reviewed and approved by the OEIS editors:

- [A400942](https://oeis.org/A400942): the minimum number of clues for a Numbrix puzzle with a unique solution on an
  n X k grid. These values show that two conjectures of Hanson and Nash (2017) are false. Code and checks:
  [numbrix-minimum-clues](https://github.com/clavis-systems/numbrix-minimum-clues).
- [A402224](https://oeis.org/A402224): how many sets of clues of that minimum size there are on an n X n grid, up to
  rotations and reflections.

I also wrote a [note](https://doi.org/10.5281/zenodo.24167505) on the σ⁻ game (pressing a cell flips its neighbours,
not the cell itself) on grids with all sides odd. Its main theorem is proved in Lean 4:
[sigma-minus-odd-grids-lean](https://github.com/clavis-systems/sigma-minus-odd-grids-lean).

## AI research

- **Time outside the model.** Models often ignore the timestamps in their context. In
  [clock-outside-the-model](https://github.com/clavis-systems/clock-outside-the-model) I show that a simple rule in
  the host, "call the tool again when its last result is older than 30 minutes", reaches 96.3% on the TicToc test
  split. It is a benchmark-specific shortcut, not a general freshness policy, and I explain why. I also sketch
  freshness hints for tool results.
- **Wasted edits in coding agents.** In [versions-not-actions](https://github.com/clavis-systems/versions-not-actions)
  I look at edits that fail, change nothing, or bring a file back to a version that already failed. With short notes
  from the host, a small local model (Gemma 4 E4B) had 58% fewer repeated edit failures on 144 tasks. Solved tasks
  went from 117 to 124, which is not significant.
- **Same weights, different model.** In
  [same-weights-different-model](https://github.com/clavis-systems/same-weights-different-model) I looked at the
  200 most-downloaded text models on Hugging Face: 58 of 189 changed how they behave after release (chat template,
  end-of-sequence token or generation defaults) while their weights stayed byte-identical.
- **Robots in simulation.** [libero-mujoco-drift-atlas](https://github.com/clavis-systems/libero-mujoco-drift-atlas)
  checks, in all 40 LIBERO tasks, how the start scene changes with the MuJoCo version.
- **Careful comparisons.** [evalstats](https://github.com/clavis-systems/evalstats) compares evaluation results of
  language models with confidence intervals and paired tests.

I also publish the tests that failed, like [slow-robot-brain](https://github.com/clavis-systems/slow-robot-brain)
and the ten quick tests in [agent-self-knowledge-dead-ends](https://github.com/clavis-systems/agent-self-knowledge-dead-ends),
and a register of 444 problems that second checks found in my projects:
[what-the-second-check-caught](https://github.com/clavis-systems/what-the-second-check-caught).

## How I work

I write down what I will measure before I look at the test data, and I publish the code and the exact commands.
I use AI assistants: Claude helps me write code and draft text, and Codex reviews the work and rechecks key
results. I make the decisions and I check the results.

To contact me, open an issue in one of my repositories.

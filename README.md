# Hi, I'm Emanuele

I'm an independent researcher in Italy. Most of my work is on one question: what can the software around an AI
agent, the host, know and do so that the model makes fewer avoidable mistakes? I also work on problems in
mathematics, with computer searches and proofs checked in Lean.

## Mathematics

Two OEIS entries I wrote, reviewed and approved by the OEIS editors:

- [A400942](https://oeis.org/A400942): the minimum number of clues for a Numbrix puzzle with a unique solution on an
  n X k grid. These values show that two conjectures of Hanson and Nash (2017) are false. Code and checks:
  [numbrix-minimum-clues](https://github.com/clavis-systems/numbrix-minimum-clues).
- [A402224](https://oeis.org/A402224): how many sets of clues of that minimum size there are on an n X n grid, up to
  rotations and reflections.

I also extended [A193752](https://oeis.org/A193752) (the number of triangular 0/1 arrays of side n in which no entry
equals the sum mod 2 of its neighbours) from 21 to 65 terms, and added a table of its values up to n = 8189. The
entry also includes a comment and a formula from my [note](https://doi.org/10.5281/zenodo.24726464) on the Lights Out
puzzle on a triangular board. If all the lights start on, the number of solutions is always a power of 4, and the
formula gives the number for side 2n+2 from the one for side n.

In the [table of optimization constants](https://teorth.github.io/optimizationproblems/) maintained by Terence Tao and
others, five lower bounds for constant 49 (3-sunflower-free capacity) were marked with an asterisk, as not yet
verified. I rechecked them independently, with two implementations that share no code. Two other contributors
rechecked them too, and my [pull request](https://github.com/teorth/optimizationproblems/pull/235) removing the
asterisks was merged. Code: [c49-sunflower-replay](https://github.com/clavis-systems/c49-sunflower-replay).

I wrote a [note](https://doi.org/10.5281/zenodo.24167505) on the σ⁻ game (pressing a cell flips its neighbours,
not the cell itself) on grids with all sides odd. Its main theorem is proved in Lean 4:
[sigma-minus-odd-grids-lean](https://github.com/clavis-systems/sigma-minus-odd-grids-lean). Frédéric Meunier,
who wrote a 2010 paper with Mathieu Florence on these games, links to the note from his
[publications page](https://fred-meunier.github.io/Publications.html).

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
  checks, in the 40 tasks of the four standard LIBERO suites, how the start scene changes with the MuJoCo version.
  A pull request by another contributor, [huggingface/LIBERO#6](https://github.com/huggingface/LIBERO/pull/6),
  merged on 10 December 2026, keeps MuJoCo below 3.4 and links to it as a wider drift audit.
  [metaworld-mujoco-drift-atlas](https://github.com/clavis-systems/metaworld-mujoco-drift-atlas) compares the 50
  MetaWorld tasks on MuJoCo 3.3.7 and 3.8.1. In two of them, with 3.8.1, the robot hand hits a thermos during reset and
  the thermos keeps sliding.
- **Careful comparisons.** [evalstats](https://github.com/clavis-systems/evalstats) compares evaluation results of
  language models with confidence intervals and paired tests.

I also publish the tests that failed, like [slow-robot-brain](https://github.com/clavis-systems/slow-robot-brain)
and the ten quick tests in [agent-self-knowledge-dead-ends](https://github.com/clavis-systems/agent-self-knowledge-dead-ends),
and a register of the problems that second reviews raised in my projects (444 entries):
[what-the-second-check-caught](https://github.com/clavis-systems/what-the-second-check-caught).

## How I work

I write down what I will measure before I look at the test data, and I publish the code and the exact commands.

To contact me, open an issue in one of my repositories.

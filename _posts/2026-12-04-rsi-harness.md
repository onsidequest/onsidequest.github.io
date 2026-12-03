---
title: "RSI-Harness: Optimizing the Harness Optimizer via Recursive Self-Improvement"
math: true
---

## Relative Research Trajectory

{% include stop-lineage.html focus="rsi-harness" %}

{% include timeline.html name="stop" fold="Timeline" %}

---

Link : [openreview.net/forum?id=EOrtreQLbv](https://openreview.net/forum?id=EOrtreQLbv)

venue : ICLR 2027 (under review)

author : Anonymous (double-blind review)

---

## What the paper wants to say

- In a self-referential system, the improver analyzes the agent's trajectory and suggests a better task harness
- So, to make a better task harness, we need a better improver
- In the experiments, a loop that improves the improver together with the task harness gives better task performance, and the gain carries over to new settings through the improver

## Finding

- The improver transfers across domains, but the task harness does not
- Strategies of the improved improver
  1. Group failures by error type, instead of taking only the lowest-scoring ones, and read the full trajectories of each group
  2. Pick one failure group first and ask the model for edits aimed at it, then drop near-duplicate edits before they reach the gate
  3. Decide how the gate's rollout budget is split among the candidate edits

## Method

![RSI-Harness overview]({{ '/assets/img/rsi-harness/overview.png' | relative_url }})
_Figure 1 of the paper._

- the task agent is the model running inside the task harness, and the improver is a program that calls the same model to write harness edits
- The improver at outer iteration $$k$$ is $$I_k$$
- The task harness at outer iteration $$k$$ is $$T_k$$

### Main goal of the improver

$$
I^\star \in \underset{I \in \mathcal{I}}{\arg\max}\; \mathbb{E}\left[ J_{\mathcal{D}_{\text{test}}}(T(I)) - J_{\mathcal{D}_{\text{test}}}(T_0) \right]
$$

- The task performance of a harness $$T$$ on a task distribution $$\mathcal{D}$$ is $$J_{\mathcal{D}}(T)$$
- The initial harness is $$T_0$$, and $$T(I)$$ is the harness that the improver $$I$$ produces from $$T_0$$ on the training tasks $$\mathcal{D}_{\text{train}}$$
- The tasks are split into $$\mathcal{D}_{\text{train}}$$ for the inner loop, $$\mathcal{D}_{\text{val}}$$ for the acceptance gates, and $$\mathcal{D}_{\text{test}}$$ for the final evaluation
- The task execution trajectory is $$\tau$$
- The accumulated optimization experience is $$\mathcal{H}$$

$$
T' \leftarrow I(T, \tau), \qquad I' \leftarrow I(I, \mathcal{H})
$$

### Inner Loop

$$
\tilde{T}_{m+1} \leftarrow I_k(T_m, \tau_m)
$$

- The inner-loop step is $$m$$, and $$\tilde{T}_{m+1}$$ is a candidate update to the current harness $$T_m$$
- The trajectory $$\tau_m$$ records
  - the model's interaction with the harness and the task environment
  - intermediate actions, tool use, errors, and final task outcomes
- The improver diagnoses failures from the trajectory and proposes two candidate updates to the current harness
- A candidate replaces $$T_m$$ only if it scores higher on $$\mathcal{D}_{\text{val}}$$. otherwise $$T_m$$ stays unchanged
- Each attempt is added to $$\mathcal{H}$$, providing evidence for subsequent task-harness updates and improver self-modifications

### Outer Loop

- The improver $$I_k$$ identifies recurring search bottlenecks, such as repetitive patch rejections, diagnostic blind spots, or plateaued task gains, and then performs parent selection

$$
I'_k \leftarrow I_k(I_{\text{base}}, \mathcal{H}_k), \qquad I_{\text{base}} \in \{I_0, \dots, I_k\}
$$

- The history at outer iteration $$k$$ is $$\mathcal{H}_k$$, and $$I'_k$$ is the candidate improver
- Parent selection
  - The parent $$I_{\text{base}}$$ can be any archived improver from $$I_0$$ to $$I_k$$, not only the current one, which allows the search to branch from earlier states and revisit promising designs using newly accumulated experience
  - The archive $$\mathcal{A}_k$$ keeps, for each archived improver $$I_i$$, its parent $$p_i$$, its diff from the parent $$\Delta_i$$, and the validation score $$s_i$$ of the harness it produced:

    $$
    \mathcal{A}_k = \left\{ (I_i,\; p_i,\; \Delta_i,\; s_i) \right\}_{i=0}^{k}, \qquad s_i = J_{\mathcal{D}_{\text{val}}}(T(I_i))
    $$

- Acceptance gate
  - The candidate $$I'_k$$ must first pass a compile check
  - After that, If $$I'_k$$ achieve a higher validation score on $$\mathcal{D}_{\text{val}}$$ than $$I_k$$, $$I'_k$$ is accepted
  - To compare them, the gate runs both improvers from identical copies of the current task harness and history, on the same training tasks and budget

$$
I_{k+1} =
\begin{cases}
I'_k, & \text{if } J_{\mathcal{D}_{\text{val}}}(T(I'_k)) > J_{\mathcal{D}_{\text{val}}}(T(I_k)) \\
I_k, & \text{otherwise}
\end{cases}
$$

<div class="ai-written" markdown="1">

### Experiment Setup

- Five agentic benchmarks, each split into train, validation, and test tasks in a 7:1:2 ratio
- Three frozen backbones: gpt-5.5, Qwen3.5-122B, and Gemma-4-31B
- Every method starts from the same task-specific harness $$T_0$$
- Budget: $$N = 50$$ task-harness optimization steps
- RSI-Harness revises its improver every $$M = 3$$ steps

![Benchmark splits]({{ '/assets/img/rsi-harness/table13.png' | relative_url }}){: width="560"}
_Table 13 of the paper. Number of tasks in each split._

| Split | When | How |
|---|---|---|
| $$\mathcal{D}_{\text{train}}$$ (70%) | Every inner step | $$T_m$$ runs on one training task, and the improver reads the trajectory to propose two candidate edits |
| | Every 3 steps, in the outer gate | $$I'_k$$ and $$I_k$$ each optimize a copy of the current harness on the same training tasks and budget |
| $$\mathcal{D}_{\text{val}}$$ (10%) | Every inner step, in the inner gate | Both candidate edits are scored, and one replaces $$T_m$$ only if it scores higher |
| | Every 3 steps, in the outer gate | The harnesses produced by $$I'_k$$ and $$I_k$$ are scored, and $$I'_k$$ is accepted only if its harness scores higher |
| $$\mathcal{D}_{\text{test}}$$ (20%) | Once, at the end of a run | The final harness is scored to give the reported number. No accept or reject decision reads a test task |

## Results

### Main results

![Main results]({{ '/assets/img/rsi-harness/table1.png' | relative_url }})
_Table 1 of the paper. Test scores (%) averaged over three runs. The number in parentheses is the difference from $$T_0$$._

- RSI-Harness has the best average on all three backbones, and it is the only method that improves on $$T_0$$ on every benchmark
- The test sets of Terminal-Bench and τ³-bank have only 18 and 19 tasks, so the margin over the strongest baseline is within the uncertainty

![Learning curves and token cost]({{ '/assets/img/rsi-harness/fig2.png' | relative_url }})
_Figure 2 of the paper. Qwen3.5-122B, averaged over the five benchmarks and 3 seeds. Diamonds mark accepted improver updates._

### Ablation

![Component ablation]({{ '/assets/img/rsi-harness/table2.png' | relative_url }}){: width="420"}
_Table 2 of the paper. Qwen3.5-122B on SpreadsheetBench. Improver gain is how much the run's final improver, frozen and restarted from $$T_0$$, improves over $$T_0$$._

- **RSI-Harness (full)**: the inner loop and the outer loop as described in Method
- **w/o outer loop (fixed $$I_0$$)**: the improver is never revised. The seed improver $$I_0$$ runs all 50 inner steps
- **w/o recursion ($$I_0$$ edits $$I$$)**: the outer loop still revises the improver, but $$I_0$$ writes every new improver. The current improver $$I_k$$ does not revise itself
- **w/o parent selection (greedy)**: every candidate is built from the current improver $$I_k$$. It cannot branch from an earlier improver in the archive
- **w/o outer gate (accept all)**: every candidate $$I'_k$$ replaces $$I_k$$ without the comparison on $$\mathcal{D}_{\text{val}}$$

![Robustness to the initial task harness]({{ '/assets/img/rsi-harness/table3.png' | relative_url }}){: width="380"}
_Table 3 of the paper. Each run starts from a different seed harness $$T_0$$, with Qwen3.5-122B._

### Improver capability

![Frozen improver checkpoints]({{ '/assets/img/rsi-harness/fig3.png' | relative_url }})
_Figure 3 of the paper. $$I_t$$ is the improver after $$t$$ task-harness steps. Each checkpoint is frozen and restarted from the same $$T_0$$ with 50 steps._

- **HImp@50** (harness improvement at 50 steps)
  - The test score of the harness that a frozen improver reaches after 50 steps from $$T_0$$, minus the test score of $$T_0$$
  - A frozen improver can edit the task harness but not itself, so the number measures the improver, not the harness
- **Error bars**
  - Each bar is the mean of 3 runs, and the error bar is the spread between them
  - The runs differ because the model samples different trajectories and edits each time, and the gate decides on a small validation set
- **Budget $$K$$**
  - The number of task-harness optimization steps the frozen improver is given
  - One step runs the harness on one training task, proposes two edits, and scores them on $$\mathcal{D}_{\text{val}}$$, so a larger budget means more attempts to edit the harness
- **Why the curves flatten as $$K$$ grows**
  - A frozen improver applies the same search procedure at every step. Once it has fixed the failures it can diagnose, the gate rejects its later edits and the harness stops changing
  - The gate accepts 6.1% of the candidates of $$I_0$$ and 17.3% of those of $$I_{\text{final}}$$ (Table 5 of the paper), so later checkpoints flatten at a higher score
  - The full RSI-Harness gets past this point by revising the improver, which is where its curve rises in Figure 2

### Transfer

![Transfer of the learned improver]({{ '/assets/img/rsi-harness/fig4.png' | relative_url }})
_Figure 4 of the paper. The improver learned on SWE-bench Pro with gpt-5.5 is applied without further updates. Bars show the gain over each target's $$T_0$$._

### Case study

![Case study on SpreadsheetBench]({{ '/assets/img/rsi-harness/fig5.png' | relative_url }})
_Figure 5 of the paper. GEPA and RSI-Harness on the same SpreadsheetBench failures._

- The agent writes a correct formula but reads the cells before the workbook is recalculated, so it sees empty values. GEPA reads 3 trajectories, blames the formula, and adds a prompt rule to write simpler formulas, which solves 1 of the 14 tasks
- The learned improver groups all 14 similar failures and sees that they span 4 different formulas, so the formula is not the cause. It adds code that recalculates after writing and reads the cells back, which solves 12 of the 14 tasks

</div>

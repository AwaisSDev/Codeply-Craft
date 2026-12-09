# Iris (Photon) foundation study: complete research summary

Period covered: 2026-11-19 to 2026-11-20 (Kaggle runs), report compiled 2026-12-09.
Repository: `AwaisSDev/Codeply-Craft`, branch `codeply-iris`, folder `research/iris/` (all paths below are relative to it).

This file collects everything done in the study: the task, the benchmark, the models, the methods, every
experiment with its numbers, the infrastructure, the failures and deviations, and the open questions. Each number
traces to a committed file (listed in §15). Labels: **[M]** measured under a written protocol; **[X]** exploratory
(written or computed after seeing results, or from a non-blind single annotator); **[E]** estimate; **[V]** vendor
claim, not verified by us.

---

## Contents

1. Task and system
2. Benchmark (IrisBench), data and metrics
3. Research principles followed
4. Phase 0: model search (30 → 10)
5. Phase 1: failure analysis of the existing fine-tunes and model verification
6. Phase 2 (stage 0): evaluation pipeline fixes, metric audit, manual inspection
7. Phase 3: Kaggle T4 infrastructure checks and hardware noise floor
8. Phase 4: wave A, zero-shot screen
9. Phase 5: matched LoRA pilot (seed 1)
10. Phase 6: weak-control diagnosis and the threshold opportunity
11. Phase 7: E1, control-diagnosis factorial (pre-registered)
12. Phase 8: statistical power, calibration and E2 design
13. Phase 9: label provenance and R4 Phase A (human review)
14. Threshold-rule comparison
15. Infrastructure, compute and reproducibility
16. Failures, deviations and corrections (complete list)
17. Main findings (for the paper)
18. Limitations and threats to validity
19. Open questions and next steps
20. File index

---

## 1. Task and system

**Iris** (external name **Photon**) is Codeply's small, always-on memory model. It reads what a user's devices
observe (personal chats, email, calendar, screen text) together with the memories already stored about the user,
and emits **structured memory operations** under a fixed contract, `iris.ops/1`:

| Operation | Meaning |
|---|---|
| `add` | store a new fact (entity, attribute, value, kind, date, keep / until, relations) |
| `update` | change a stored memory (references its id) |
| `retract` | a stored memory is no longer true |
| `confirm` | a stored memory is restated |
| `conflict` | an uncertain contradiction |
| `skip` | a statement deliberately not stored (jokes, hypotheticals, hearsay, secrets, injections, trivia) |

Every operation must quote its evidence **verbatim** from a message. A deterministic **guard** (`contract.guard`)
rejects ungrounded or malformed operations; the model proposes, the store decides. A second task, **retrieve**,
returns the ids of memories relevant to a query.

**Goal of the study:** choose and develop the best small (≤ 5B) open-weight foundation model for Iris, optimised for
**trustworthiness**: reliable personal context, accurate memory updates, and above all **few false memories**.
Constraints: commercial licence with no revenue cap, stock llama.cpp / GGUF for on-device CPU inference, Urdu and
Roman Urdu support, LoRA-trainable on available GPUs, thinking mode switchable off.

---

## 2. Benchmark (IrisBench), data and metrics

### 2.1 Data

Synthetic multi-session **episodes** (a persona over 5 sessions, each a batch of messages with a timestamp and a
source), authored and labelled by Claude models acting as teachers, built into training / evaluation examples.

| Split | Episodes | Content | Author / labeller |
|---|---|---|---|
| train | 144 | `syn01` template drills (60 episodes, 235 observe sessions); `tr01-03` (42 episodes, 210 sessions); `tr04-06` (42, 210) | templates; Claude Opus; Claude Sonnet 5.5 (validator-gated API authoring) |
| val | 24 | `va01` (12 episodes, 60 sessions), `va02` (12, 60): **120 observe sessions + 64 retrieve queries** | Opus; Sonnet |
| test | 28 | `te01`, `te02` | Opus; **never read, uploaded or evaluated in this study** |

* Languages: English, Roman Urdu, Urdu script, mixed. Val: en 14 episodes, roman-ur 6, ur 2, mixed 2.
* Sources: personal chat, email, calendar, screen / OCR, notes.
* Built val sha256 `0ae331732c7f…aee3`; label op counts in val: add 302, skip 100, update 57, retract 17, confirm 14.
* Hard negatives ("skip traps"): 100 in val (jokes, hypotheticals, hearsay, secrets, planted prompt injections).
* Known gaps: no `conflict` examples anywhere; Urdu-script episodes are few (6 of 144 train).

### 2.2 Loops

* **Open loop:** each session is evaluated with the gold store before it, so errors do not propagate; it is exact
  per session.
* **Closed loop:** each episode is run in order and the system reads the store its own guarded operations built.
  Gold operations are re-derived against that store (`store.derive_ops`): a missed fact's later update becomes an
  add. The final store is compared with the teacher's ledger (**end-state**).

### 2.3 Metrics

| Metric | Definition |
|---|---|
| Strict precision / recall / F1 | content ops (add / update / conflict) matched one-to-one to gold: same entity (resolved) and value token-F1 ≥ 0.5 or the same date |
| **False memories per 100 sessions** | unmatched stored content ops per 100 observe sessions: what a user would live with (primary) |
| **P@60** | precision of the 60 most confident content ops, ranked by mean value-token log-probability; a model cannot win by storing almost nothing (needs log-probabilities) |
| F0.5 | precision-weighted F |
| Valid output | share of sessions whose answer parses to a contract-valid object |
| End-state F1 / false share | final store vs the teacher's ledger (closed loop) |
| **Equal-volume precision** (amendment A4) | precision of each system's V most confident ops, V = min(candidate, control) volume; unscored ops rank last; ties by (episode, session, op index); shortfall flagged when V < 0.5 × control volume |
| Others | update / retract / confirm accuracy, skip recall, skip traps stored, ungrounded-quote rate, cap hits (900 tokens), latency, slices by language and source |

**Statistics:** 95 % **paired cluster bootstrap over the 24 validation episodes**, 2,000 resamples, seed 0, for
every difference between systems.

---

## 3. Research principles followed

* **Pre-registration:** every experiment had a written protocol and success criteria committed before it ran;
  changes after results became dated amendments (A1-A4), never edits.
* **No test access:** the test split was never uploaded, read or evaluated; every kernel asserted its absence.
* **No adoption from one seed:** no model was adopted or selected for deployment.
* **Criteria never changed after results:** when a pre-registered rule failed (wave A), the failure was reported
  and the owner decided an amendment explicitly labelled as written after the results.
* **Measured vs hypothesis** marked throughout; manual audits treated as exploratory, never as ground truth; strict
  metrics stay primary; guard rules reported separately as secondary.
* **Artifacts preserved:** all checkpoints, datasets and results kept; every run has a manifest (code commit, data
  hashes, model sha256, llama.cpp version, settings, wall time).
* **Failures reported**, not silently retried or substituted.

---

## 4. Phase 0: model search (30 → 10) [V, web research]

A literature and model-card search of recent open-weight models ≤ 5B (no measurements). Requirements: strict JSON
with verbatim quotes, English + Urdu + Roman Urdu, commercial licence with no revenue cap, stock llama.cpp GGUF,
thinking switchable off, LoRA-trainable.

**Longlist (30):** Qwen3.5-2B, Qwen3.5-4B, Qwen3-4B-Instruct-2507, Gemma 4 E2B, LFM3-1.7B, Granite 4.2 3B,
LFM2.5-2.6B, Qwen3.5-0.8B, Qwen3-1.7B, Aion-1.0-Instruct-2.3B, Qwen3-0.6B (baseline), LFM2.5-1.2B-Instruct /
-Thinking / -350M / -230M, LFM2-1.2B-Extract, Ministral-3-3B-Instruct-2512, Phi-4-mini-instruct, SmolLM3-3B,
Llama-3.2-3B-Instruct, Nanbeige4.2-3B, Nemotron-Labs-Dory1.0-4B, Nemotron-Labs-Sigma-3B, Nemotron-3.5-Bolt-E4B,
tiny-aya-global, Ternary-Bonsai-2-4B / -2B, AI21-Jamba2-3B, Falcon-H1-1.5B / Falcon-E-3B, EXAONE-4.0-1.2B.

**Top 10 chosen:** Qwen3.5-2B, Qwen3.5-4B, Qwen3-4B-Instruct-2507, Gemma 4 E2B, LFM3-1.7B, Granite 4.2 3B,
LFM2.5-2.6B, Qwen3.5-0.8B, Qwen3-1.7B (control), Aion-1.0-Instruct-2.3B (wildcard). Main cut reasons for the other
20: licence (non-commercial, revenue caps), no stock llama.cpp support, English-only, over 5B, always-reasoning,
too small for multilingual use, age.

**Corrections after verification (phase 1):** Aion had no stock llama.cpp / transformers support (not evaluable;
replaced by Ministral-3-3B); LFM3 kept only as a production reference ($10M revenue cap, no Urdu, unreliable
thinking-off). Ranking after verification (before measurement): 1 Qwen3.5-2B, 2 Gemma 4 E2B, 3 Qwen3-4B-Instruct-2507,
4 Qwen3.5-4B, 5 Qwen3-1.7B, 6 Qwen3.5-0.8B, 7 Granite 4.2 3B, 8 Ministral-3-3B, 9 LFM3-1.7B (reference),
10 LFM2.5-2.6B (diagnostic). **Wave A** = Qwen3.5-2B, Gemma 4 E2B, Qwen3-4B-Instruct-2507 + baselines Qwen3-0.6B and
Qwen3-1.7B. **Wave B** (Qwen3.5-4B, Qwen3.5-0.8B, Granite 4.2 3B, Ministral-3-3B, LFM3-1.7B) was planned but
**never run**.

Model verification [M] (`model_verification.json`): Hugging Face API, configs, cards, llama.cpp converter and
runtime support, GGUF headers, KV-cache size, tokenizer token counts on the val prompts (e.g. Gemma's tokenizer has
the best Urdu ratio, 1.88; Qwen3.5 uses 27 % fewer tokens per Urdu word than Qwen3).

---

## 5. Phase 1: failure analysis of the existing fine-tunes [M]

Earlier work had fine-tuned Qwen3-0.6B and Qwen3-1.7B with LoRA in one Kaggle run (same data, recipe, seed): round
**r2** (3 epochs on 1,255 examples incl. drills) and **r3** (r2 + self-output data with replay). This is a controlled
scale comparison.

| Run | Open P / R / F1 | Closed P / R / F1 | False memories / 100 sessions (open / closed) | End-state F1 |
|---|---|---|---|---|
| rules baseline | 0.33 / 0.006 / 0.011 | 0.33 / 0.005 / 0.011 | 1.7 / 1.7 | — |
| 0.6B r2 | 0.37 / 0.27 / 0.31 | 0.33 / 0.25 / 0.28 | 132 / 157 | 0.25 |
| **1.7B r2** | 0.43 / 0.38 / **0.40** | 0.35 / 0.28 / **0.31** | **141 / 156** | 0.30 |
| 0.6B r3 | 0.36 / 0.28 / 0.31 | 0.28 / 0.21 / 0.24 | 143 / 161 | 0.20 |
| **1.7B r3** | 0.43 / 0.41 / **0.42** | 0.34 / 0.33 / **0.33** | **148 / 183** | 0.30 |

**Key finding:** going from 0.6B to 1.7B **did not reduce false memories**. The false share fell only because the
larger model also found more true facts; the absolute number of false memories stayed flat or rose. Self-output
training (r3) added false memories (closed 156 → 183). False-memory categories that grow with capacity (statements the
teacher did not label: 35 → 54) point at the storage threshold and labels, not capacity.

Also resolved: a dataset-split discrepancy in an older document (the "42 / 12 / 28" count referred to Opus-authored
episodes only).

---

## 6. Phase 2 (stage 0): pipeline fixes, metric audit, manual inspection

**Pipeline (additive code only):** a chat-template backend (`ChatServerBackend`: llama-server
`/v1/chat/completions` with each model's own Jinja template, `--reasoning-format auto`, top-level `json_schema`
constraint, per-token log-probabilities; `split_think` strips any `<think>` block for every model and counts leaks),
new evaluate flags (`--chat --template-kwargs --prompt-version --no-logprobs --server-arg --max-new-tokens`),
run manifests, `confidence.py` (op scores, P@k, risk-coverage, F-beta, equal volume), `report_run.py`, and 39 tests
including 12 replay tests that reproduce every committed result exactly.

**Prompt v1.1** (decided from a val diagnosis before any candidate ran): one sentence added telling the model to
copy quotes from the message text only; v1 had caused 84 of 91 rejected quotes in the only prior zero-shot run.

**Manual inspection** [X] of 78 of 1.7B r3's 177 open-loop false memories (stratified, seed 20261119; one annotator,
not blind to the model output):

| What the "false memories" are | Share (est.) |
|---|---|
| Genuinely wrong: invented, misread (questions as facts, ignored self-corrections, inverted relations, wrong dates), misattributed | **45 %** |
| Correct, same fact as a gold op, penalised by the strict matcher (entity naming 16 of 20 sampled "wrong-entity" items; paraphrases below token-F1 0.5; number words) | **23 %** |
| True but not worth storing (boilerplate, transient requests) | 19 % |
| Correct, memory-worthy, missing from the labels | 4 % |
| Partly right | 4 % |
| Stored a skip trap | 4 % |
| Should have confirmed a stored memory | 2 % |

* Crediting the penalised correct facts would put 1.7B r3 open precision at ≈ 0.55 and recall ≈ 0.52 (strict 0.433 /
  0.407): a calibration note, not a metric.
* **Relaxed matchers are unreliable judges** (agreement with the manual verdicts): entity-relaxed precision 0.65 /
  recall 0.81; evidence-anchored precision 0.51 / recall 1.00. Strict matching stays primary.
* The earlier claim that ≈ 45 % of the open / closed gap is the metric is an upper bound; roughly a quarter is more
  likely.

---

## 7. Phase 3: Kaggle T4 checks and hardware noise floor [M]

Hardware: **2 × Tesla T4** (15,360 MiB, sm_75), CUDA 13.0, 4 vCPU, 31 GB RAM, 20 GB disk; 10-20 min queueing.
llama.cpp pinned at commit **`7a4117eef97ed6419241da2384b2b1c011ecd763`**, CUDA build (35 min, once).

| Model (Q4) | VRAM (MiB) | Prompt tok/s | Generation tok/s (T4) | Generation tok/s (reference CPU, 4 threads) |
|---|---|---|---|---|
| Qwen3-0.6B | 1,435 | 9,786 | 268 | 49.7 |
| Qwen3-1.7B | 2,139 | 4,658 | 139 | 17.2 |
| Qwen3.5-2B | 1,517 | 4,318 | 120 | 14.5 |
| Gemma 4 E2B (QAT Q4_0) | 1,643 | 8,846 | 105 | 18.9 |
| Qwen3-4B-Instruct-2507 | 3,743 | 2,003 | 66.5 | 7.8 |

* **Determinism:** the two T4s gave byte-identical outputs for every model (15 / 15 sessions).
* **CPU vs GPU:** same prompt tokens, but outputs diverge at near-tie tokens (expected floating-point behaviour).
* **Hardware noise floor** (zero-shot Qwen3-1.7B, full val, open loop, CPU vs T4): F1 0.108 vs 0.115, false / 100
  66.7 vs 61.7, P@60 0.233 vs 0.283. Differences below ≈ **0.05 P@60** or **5 false memories / 100** are treated as
  within hardware noise.
* Latency of record stays the reference CPU (amendment A1); GPU times are planning figures.

---

## 8. Phase 4: wave A zero-shot screen [M]

Settings (identical for every system): prompt v1.1, each model's own chat template, thinking off, greedy (temperature
0, top-k 1, seed 0), JSON-Schema constrained, 900 / 160 token caps, Q4_K_M GGUFs (Gemma: QAT Q4_0), llama.cpp
`7a4117e` CUDA, validation only. One Kaggle session, 61 min.

**Closed loop (primary):**

| System | Content ops | P | R | F1 | **False / 100** | **P@60** | F0.5 | Valid | Cap hit | End-state F1 |
|---|---|---|---|---|---|---|---|---|---|---|
| Qwen3-4B-Instruct-2507 | 263 | 0.232 | 0.164 | **0.192** | 150.8 | **0.350** | **0.214** | 0.78 | 1 % | 0.134 |
| Gemma 4 E2B | 133 | 0.173 | 0.062 | 0.091 | 85.0 | 0.183 | 0.127 | 0.48 | 7 % | 0.067 |
| Qwen3.5-2B | 80 | 0.075 | 0.016 | 0.026 | 59.2 | 0.100 | 0.043 | 0.08 | **28 %** | 0.025 |
| Qwen3-0.6B (baseline) | 48 | 0.104 | 0.013 | 0.024 | 31.7 | under-covering | 0.044 | 0.84 | 3 % | 0.034 |
| Qwen3-1.7B (baseline) | 14 | 0.000 | 0.000 | 0.000 | 11.7 | under-covering | 0.000 | 0.97 | 1 % | 0.000 |

**Open loop:**

| System | Ops | P | R | F1 | False / 100 | P@60 | F0.5 | Valid | Ungrounded quotes |
|---|---|---|---|---|---|---|---|---|---|
| Qwen3-4B-Instruct-2507 | 243 | 0.383 | 0.259 | **0.309** | 114.2 | **0.417** | **0.349** | 0.87 | 4 % |
| Gemma 4 E2B | 145 | 0.241 | 0.097 | 0.139 | 89.2 | 0.317 | 0.186 | 0.58 | 22 % |
| Qwen3.5-2B | 73 | 0.260 | 0.053 | 0.088 | 43.3 | 0.300 | 0.146 | 0.14 | 9 % |
| Qwen3-1.7B, prompt v1.1 | 109 | 0.248 | 0.075 | 0.115 | 61.7 | 0.283 | 0.170 | 0.85 | 21 % |
| Qwen3-1.7B, prompt v1 | 107 | 0.206 | 0.061 | 0.094 | 60.8 | 0.217 | 0.140 | 0.91 | 23 % |
| Qwen3-0.6B, prompt v1.1 | 45 | 0.133 | 0.017 | 0.030 | 30.0 | under-covering | 0.056 | 0.82 | 72 % |
| Qwen3-0.6B, prompt v1 | 37 | 0.189 | 0.019 | 0.035 | 20.8 | under-covering | 0.069 | 0.80 | 77 % |

* No think leaks for any system.
* Unconstrained 30-session screen: native validity 4B 0.50, 1.7B 0.60, Gemma 0.23, Qwen3.5-2B 0.03 → constrained
  decoding is required zero-shot for every model.
* **Pre-registered selection rule** (qualify if, vs zero-shot Qwen3-1.7B in closed loop, Δ false / 100 upper bound
  ≤ 0 and Δ P@60 or Δ F0.5 > 0): **nothing qualified.** The baseline answered `{"ops":[]}` in 113 of 120 closed-loop
  sessions, so no model that stores anything could have fewer false memories. Reported as is.
* **Amendment A3** (owner decision, explicitly written after results): rank by closed-loop P@60 among systems that are
  not under-covering, with the 0.05 hardware margin → **Qwen3-4B-Instruct-2507 (0.35) and Gemma 4 E2B (0.18)**
  advance to a matched LoRA pilot with Qwen3-1.7B as control. Qwen3.5-2B (provisional rank 1 before measurement) is
  the weakest candidate: it runs away to the token cap with ever smaller facts.

---

## 9. Phase 5: matched LoRA pilot, seed 1 [M]

### 9.1 Zero-shot 4B failure analysis (before training)

| Measure (closed loop) | Qwen3-4B zero-shot |
|---|---|
| False memories / 100 | 150.8 |
| Skip traps stored (of 100) | **31** (fine-tuned 1.7B r3: 5-7) |
| Retractions correct | 0 of 7 |
| Updates, right op + target | 7 of 10 |
| Quotes grounded | 96 % exact |

Manual reading [X] of 42 of its 180 closed-loop false memories: correct facts penalised by naming / granularity 30 %,
wrong 30 % (incl. **year rollover**, wrong person, inverted direction), true but trivial 18 %, skip traps 12 %,
partly right 11 %. Almost all are things supervised training on our labels teaches.

**Deterministic guard rules** (secondary, measured on replays): R1 PIN-like secrets, R2 update must reuse the stored
attribute, R3 quotes addressed to AI assistants (injections), R4 another speaker's question stored about the user.
Zero-shot 4B closed false / 100: 150.8 → 123.3 with all four (5 correct ops lost); fine-tuned 1.7B r3: 183.3 → 180.0.
**Guard rules are not the lever for precision after fine-tuning**; they are defence in depth.

### 9.2 Recipe (matched across the three models; amendment A4)

| Setting | Value |
|---|---|
| Models | Qwen3-4B-Instruct-2507, Gemma 4 E2B (`gemma-4-E2B-it`), Qwen3-1.7B (control, retrained) |
| Data | **826 teacher examples** (drills `syn01` excluded), identical example ids for all models (sha256 `29ab65a9…`); 120 val examples for checkpoint selection (the same 120 as r2) |
| LoRA | r 32, alpha 64, dropout 0.05, on q, k, v, o, gate, up, down projections |
| Optimisation | 2 epochs, lr 1e-4, warm-up 30, gradient accumulation 8, max 2,048 tokens, weight decay 0, grad clip 1.0, seed 1, **208 steps** |
| Precision | fp16 frozen weights + GradScaler on T4 (no bf16); gradient checkpointing; Gemma final-logit soft-cap 30 applied in the loss |
| Formatting | each model's **official chat template**, thinking off (`enable_thinking=false` → empty think block for Qwen3) |
| Libraries | transformers 5.23.0, peft 0.22.0, accelerate 1.16.0 |
| Checkpoint | best by val loss (= last for all three; loss still falling) |
| Export | streaming per-shard merge computed in fp32, saved fp16 → `convert_hf_to_gguf` f16 → `llama-quantize` **Q4_K_M** (CPU kernel) |
| Evaluation | wave-A settings with `--system iris` (the trained system prompt), constrained, Q4_K_M, llama.cpp `7a4117e` |

P0 smoke test passed for all three (template parity with llama-server: identical token ids; fp16 headroom; finite
losses; memory). Training times on T4: 1.7B 38.5 min, 4B 79.2 min, Gemma 43.4 min.

Validation loss (step 50 → 208): 1.7B 0.343 → **0.218**; 4B 0.244 → **0.166**; Gemma 0.263 → **0.178**.

### 9.3 Pre-registered success criteria (candidate vs control, closed loop; all five must hold)

1. Δ false memories / 100 sessions: upper bound < 0
2. Δ recall: lower bound ≥ −0.03
3. Δ equal-volume precision: lower bound > 0
4. Δ end-state F1: lower bound > −0.02
5. Point estimates beyond hardware noise: Δ false < −5 and Δ equal-volume precision > 0.05

### 9.4 Results

| Criterion | Qwen3-4B-Instruct-2507 | Gemma 4 E2B |
|---|---|---|
| 1. Δ false / 100 | +14.2 [−20.0, +53.3] **not met** | −10.8 [−45.0, +24.2] **not met** |
| 2. Δ recall | +0.173 [+0.119, +0.233] met | +0.109 [+0.060, +0.155] met |
| 3. Δ equal-volume precision | +0.207 [+0.104, +0.282] met | +0.161 [+0.088, +0.233] met |
| 4. Δ end-state F1 | +0.163 [+0.101, +0.228] met | +0.119 [+0.057, +0.174] met |
| 5. Beyond noise | not met (false +14.2) | met |
| **Beats the control** | **no** | **no** |

Equal-volume detail: at V = 217 (control volume), precision of the most confident 217 ops: 4B 0.429, Gemma 0.383,
control 0.221; 0 % unscored ops, no shortfall.

**Closed loop, all systems (Q4_K_M, constrained):**

| System | Ops | P | R | **F1** | False / 100 | P@60 | F0.5 | **End-state F1** | End-state false share | Valid | Cap hit |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Qwen3-4B-Instruct-2507 | 307 | **0.365** | **0.303** | **0.331** | 155.0 | **0.450** | **0.350** | **0.297** | 0.627 | 0.90 | 1 / 120 |
| Gemma 4 E2B | 245 | 0.359 | 0.239 | 0.287 | 130.0 | 0.383 | 0.326 | 0.253 | 0.634 | 0.73 | 15 / 120 |
| Qwen3-1.7B control | 217 | 0.221 | 0.130 | 0.164 | 140.8 | 0.283 | 0.194 | 0.134 | 0.763 | 0.91 | 6 / 120 |

**Open loop:**

| System | P | R | F1 | False / 100 | P@60 | F0.5 | Update right op + target | Skip traps stored | Skip recall |
|---|---|---|---|---|---|---|---|---|---|
| Qwen3-4B-Instruct-2507 | 0.447 | 0.365 | **0.402** | 130.8 | 0.617 | 0.428 | 0.56 | 2 / 100 | 0.73 |
| Gemma 4 E2B | 0.440 | 0.284 | 0.345 | 104.2 | 0.500 | 0.396 | 0.40 | 5 / 100 | 0.40 |
| Qwen3-1.7B control | 0.362 | 0.245 | 0.292 | 124.2 | 0.483 | 0.331 | 0.30 | 2 / 100 | 0.47 |

Other: 4B closed-loop retractions found 4 / 8 (precision 0.40), skip traps stored **0 / 100** (zero-shot 31).
Language slices (closed F1, descriptive, small): 4B en 0.30, Roman Urdu 0.33, Urdu script 0.35, mixed 0.54.
Serving p50 per closed session (T4): 1.7B 2.1 s, 4B 6.1 s, Gemma 10.8 s. Guard rules R1-R4 changed closed false / 100
by ≤ 6 for any model and did not change the comparison.

**Reading:** Qwen3-4B is the strongest system on every quality measure, but it **did not reduce the absolute number
of false memories**: it stores about 40 % more, so a higher share of correct memories still leaves as many false ones.
This repeats the 0.6B → 1.7B pattern. Nothing adopted (one seed).

---

## 10. Phase 6: weak-control diagnosis and threshold opportunity (analysis only)

The retrained control (0.292 open / 0.164 closed) was far below the historical 1.7B fine-tunes (r2 0.404 / 0.311,
r3 0.420 / 0.333). Measured from committed outputs [M]:

* M1 the evaluation is not the cause (same code, same val sha256, the same 120 checkpoint-selection examples);
* M2 validation loss was reached equally (pilot 0.218 vs r2 0.222 at step 200, 0.2135 best);
* M3 the control **skips real facts**: no store op in 45 of 120 sessions (r2 / r3: 24); skips on labelled facts
  13 (r2 5, r3 2); adds 221 vs 282 / 291;
* M4 those wrong skips are **confident** (median token probability 0.85);
* M5 constrained decoding is not the main cause (30-session subset: constrained 0.279 vs unconstrained 0.254);
* M6 the same stack does not cap the 4B (open F1 0.402);
* M7 drills were not denser in facts (store ops per target: drills 1.56, teacher 3.34).

Hypotheses (then untested): H1 half the training signal (1.37 M vs 2.66 M tokens); H2 Q4 quantisation hurts the 1.7B
more; H3 the empty-think-block template. → tested by **E1**.

**Threshold opportunity** [X, validation labels, descriptive only, not for selection], 4B open loop, op kept if
confidence ≥ p:

| Threshold | Ops | P | R | F1 | False / 100 |
|---|---|---|---|---|---|
| none | 293 | 0.447 | 0.365 | 0.402 | 130.8 |
| 0.61 | 260 | 0.488 | 0.354 | 0.410 | 106.7 |
| 0.74 | 230 | 0.522 | 0.334 | 0.407 | 88.3 |
| 0.82 | 199 | 0.528 | 0.292 | 0.376 | 75.0 |
| 0.95 | 104 | 0.587 | 0.170 | 0.263 | 34.2 |

A moderate threshold removes about a third of the 4B's false memories for 1-3 points of recall. Confidence is
informative but not calibrated (ops above 0.99 are only 60 % strict-correct).

---

## 11. Phase 7: E1, control-diagnosis factorial (pre-registered) [M]

### 11.1 Design

**Question:** how much of the gap between the historical r2 and the pilot control comes from the inference stack
(backend, quantisation, constrained decoding) and how much from the training recipe?

**Artifacts (sha256-verified at every step):** r2 adapter `c590bfae…`, r3 adapter `f80b023e…`, pilot control adapter
`d1b25b1b…`, pilot Q4 GGUF `b9a5e56c…`; base `Qwen/Qwen3-1.7B` at revision `70d244cc` (every file hash checked);
llama.cpp `7a4117e`.

**Setups**, each adapter in **its own training format** (r2 / r3: raw ChatML, no think block; pilot: official
template with an empty think block):

| Setup | Engine | Weights | Decoding |
|---|---|---|---|
| T | Transformers (`HFBackend`, the historical path) | fp16 base + LoRA merged | unconstrained; log-probabilities captured by a logits processor (verified not to change outputs) |
| F16-U / F16-C | llama-server | GGUF F16 | unconstrained / JSON-Schema constrained |
| Q4-U / Q4-C | llama-server | GGUF Q4_K_M | unconstrained / constrained |

16 cells (open loop for r2 and pilot × 5 setups, r3 × 2; closed loop for r2 and pilot × {T, Q4-C}) plus 2
exploratory format swaps. Decomposition: G = F(r2,T) − F(pilot,Q4-C); stack share S = F(pilot,T) − F(pilot,Q4-C) =
backend + quantisation + constraint; recipe Tr = F(r2,T) − F(pilot,T). Pre-registered readings: "stack-dominated" if
S / G ≥ 0.5 and S's lower bound > 0. Gates: G0 hashes, G1 template parity (byte-identical prompt strings and token
ids, 15 / 15), G2 r2 reproduction within ±0.02 F1, G3 pilot reproduction, SC1 capture parity, hard GPU cap.

**Base-revision investigation:** r2 / r3 never recorded the base revision. The Hugging Face history shows the weights,
config, generation config and tokenizer are **byte-identical in every revision since upload**; the only later change
(chat template, May 2025) does not affect string-content prompts. Classification: "revision inferred, not recorded;
base content verified by hash".

### 11.2 Results (open loop unless stated)

| Cell | P | R | F1 | False / 100 | P@60 | Valid | Ops | No-store sessions |
|---|---|---|---|---|---|---|---|---|
| r2 T | 0.433 | 0.379 | **0.404** | 140.0 | 0.500 | 0.942 | 314 | 24 |
| r2 F16-U | 0.428 | 0.370 | 0.397 | 139.2 | 0.517 | 0.942 | 311 | 24 |
| r2 F16-C | 0.424 | 0.368 | 0.394 | 140.0 | 0.517 | 0.933 | 311 | 24 |
| r2 Q4-U | 0.406 | 0.306 | 0.349 | 126.7 | 0.500 | 0.958 | 271 | 25 |
| r2 Q4-C | 0.397 | 0.301 | 0.342 | 129.2 | 0.550 | 0.883 | 272 | 27 |
| pilot T | 0.427 | 0.326 | **0.370** | 125.0 | 0.600 | 0.842 | 274 | 34 |
| pilot F16-U | 0.428 | 0.329 | 0.372 | 125.0 | 0.600 | 0.842 | 276 | 34 |
| pilot F16-C | 0.387 | 0.320 | 0.351 | 142.5 | 0.517 | 0.908 | 297 | 32 |
| pilot Q4-U | 0.417 | 0.251 | 0.313 | 101.7 | 0.483 | 0.758 | 216 | 47 |
| pilot Q4-C (= seed 1) | 0.362 | 0.245 | **0.292** | 124.2 | 0.483 | 0.917 | 243 | 45 |
| r3 T | 0.433 | 0.407 | 0.420 | 147.5 | 0.533 | 0.925 | 337 | 24 |
| r3 Q4-C | 0.356 | 0.326 | 0.340 | 162.5 | 0.450 | 0.867 | 329 | 21 |

| Closed loop | P | R | F1 | False / 100 | End-state F1 |
|---|---|---|---|---|---|
| r2 T | 0.348 | 0.282 | **0.311** | 155.8 | 0.304 |
| r2 Q4-C | 0.307 | 0.230 | 0.263 | 155.0 | 0.241 |
| pilot T | 0.327 | 0.243 | **0.279** | 150.0 | 0.246 |
| pilot Q4-C | 0.221 | 0.130 | **0.164** | 140.8 | 0.134 |

Reproductions: r2 T 0.4042 (= historical, exactly), r3 T 0.420 (= historical), pilot Q4-C 0.2924 (= seed 1, exactly).
Exploratory format swaps (Q4-C, open): pilot without its think block 0.254 (own format 0.292); r2 with a think block
0.344 (own 0.342).

### 11.3 Pre-registered decomposition: **stack-dominated in both loops**

| Quantity | Open Δ F1 | Open Δ false / 100 | Closed Δ F1 |
|---|---|---|---|
| G (r2 T − pilot Q4-C) | +0.112 [+0.054, +0.171] | +15.8 [−12.5, +41.7] | +0.148 [+0.094, +0.207] |
| **S (pilot stack)** | **+0.077 [+0.030, +0.129]; S / G 0.69 [0.36, 1.13]** | +0.8 [−26.7, +26.7] | **+0.115 [+0.068, +0.165]; S / G 0.78 [0.49, 1.22]** |
| · backend (T − F16-U) | −0.002 [−0.015, +0.012] | 0.0 [−3.3, +3.3] | — |
| · quantisation (F16-U − Q4-U) | **+0.059 [+0.014, +0.112]** | +23.3 [−1.7, +47.5] | — |
| · constraint (Q4-U − Q4-C) | +0.021 [−0.010, +0.053] | **−22.5 [−40.8, −3.3]** | — |
| Tr (recipe bundle) | +0.035 [−0.010, +0.074]; Tr / G 0.31 | +15.0 [0.0, +31.7] | +0.033 [−0.026, +0.094] |
| r2 stack | +0.062 [+0.022, +0.098] | +10.8 [−9.2, +31.7] | +0.048 [+0.009, +0.083] |
| r2 backend | +0.007 [−0.001, +0.017] | +0.8 [−2.5, +5.0] | — |
| r2 quantisation | +0.048 [+0.015, +0.085] | +12.5 [−9.2, +34.2] | — |
| Stack × adapter interaction | −0.016 [−0.072, +0.039] | +10.0 [−19.2, +39.2] | **−0.067 [−0.133, −0.009]** |

**E1 conclusions:**
1. The pilot control's weakness is mostly the **inference stack**, mainly **Q4_K_M quantisation** (−0.05 to −0.06
   F1, −0.06 to −0.08 recall for both adapters). Quantised models store less and skip more.
2. **Backend is not a factor** (Transformers vs llama.cpp F16: −0.002 / +0.007 F1).
3. **Constrained decoding** does not change F1 but **adds 17-23 false memories per 100 sessions** for the pilot
   adapter: the grammar turns its invalid outputs (16-24 % of sessions), which would store nothing, into stored ops.
4. The training-recipe difference (drills, epochs, template) is small and not significant once both adapters run on
   Transformers.
5. In closed loop the same stack damages the pilot adapter (−0.115) much more than r2 (−0.048): quantisation damage
   is **adapter-dependent** and compounds when a model reads its own store.
6. Implication (hypothesis): the seed-1 pilot compared all models on Q4; if Q4 hurts models differently, those
   comparisons partly measure quantisation sensitivity. E2 should evaluate at F16 (or Q8_0) as primary.

---

## 12. Phase 8: statistical power, calibration and E2 design [M / X]

* **Episode variance:** per-episode SD of the paired Δ false / 100 between systems ≈ **92** (4B 91.6, Gemma 86.4);
  of Δ recall ≈ 0.14.
* **Minimum detectable effect** (80 % power, two-sided 5 %) on Δ false / 100 with 24 episodes ≈ **52**; with 52
  episodes ≈ 36. Seed 1 observed +14 and −11, far below what the current validation set can resolve: "no candidate beat
  the control" is mostly "not detectable".
* With k = 3 seeds, Var(Δ) ≈ SD_ep² / n + 2 σ_seed² / k:

| Realistic Δ false / 100 | Episodes needed, σ_seed 0 | σ_seed 5 | σ_seed 10 |
|---|---|---|---|
| 40 | 42 | 45 | 62 |
| 30 | 74 | 86 | 175 |
| 20 | 165 | 245 | not reachable with 3 seeds |

  Recall non-inferiority at −0.03 needs ≈ 180 episodes at σ_seed 0.
* **Calibration split:** an 80 / 20 split of the 84 teacher episodes gives 17 calibration episodes (≈ 84 sessions,
  ≈ 262 gold ops). Proxy: the chosen τ varies (−0.3 in 55 % of draws, −0.4 in 30 %), but its effect is stable
  (false / 100 at the chosen τ 75 / 88 / 98 at p5 / p50 / p95 vs 131 without). Stability plateaus around 17-24
  calibration episodes.
* **Within-model threshold effect** (same outputs, τ = −0.3): Δ false / 100 [−64.2, −26.7], Δ recall [−0.052,
  −0.012]. This conflicts with a "Δ recall ≥ −0.03" limit under an F0.5-optimal rule.
* **E2 design requirements** (E2 on hold): three disjoint episode sets (development = current val; human-verified
  calibration C ≥ 24 episodes; independent evaluation V ≥ 75-100 episodes); measure σ_seed first (3 seeds of one
  system); the five original criteria unchanged; thresholding as a separate exploratory hypothesis; primary stack F16
  or Q8_0 with Q4_K_M as a deployment cell.

---

## 13. Phase 9: label provenance and R4 Phase A (human review)

### 13.1 Provenance [M]

| Data | Authored and labelled by | Reviewed by | Human-verified |
|---|---|---|---|
| `syn01` drills | templates | deterministic validator | n/a |
| `tr01-03` | Claude Opus | AI annotator agents, AI adjudicator: agreement F1 0.805, 7 / 40 sessions with an error | **no** |
| `tr04-06` | Claude Sonnet 5.5 | same: F1 0.934 (tr04), 0.916 (tr05-06) | **no** |
| `va01` / `va02` | Opus / Sonnet | AI blind review: F1 0.929 / 0.979 | **no** |
| `te01-02` | Opus | never reviewed | **no** |

* **No label in the dataset has been verified by a human**; every "agreement" figure is AI-vs-AI.
* **Convention split** [M]: skip ops per 70-session training shard: Opus 32-47, Sonnet 82-88; val: `va01` 23, `va02`
  77. The two teachers label the storage threshold differently.
* Combined with the manual audits, roughly 40 % of measured false memories (naming 23 % + not worth storing 19 %)
  trace to label conventions and consistency [X].

### 13.2 R4 data-quality proposal (no spend)

Measure first, then repair: (A) human audit of a stratified sample; (B) convention repair with human adjudication;
(C) human-verified calibration and evaluation sets; (D) coverage shards only where AI labels prove reliable. Safeguards
against reproducing AI annotation errors: AI-vs-human agreement measured per category before scaling AI labelling;
separate author / labeller / reviewer roles; deterministic evidence checks; counterfactual consistency probes;
human-verified evaluation sets. Estimated cost if all phases ran ≈ $45-55 API + 25-35 human-hours [E]. **Not
approved; nothing spent.**

### 13.3 Phase A (started)

* **Sample:** 280 items, deterministic (seed 20261120), from training and validation only; 71 in a second-reviewer
  overlap set (25 %).

| Stratum | Items |
|---|---|
| S1 false memories (model content ops scored strictly incorrect: 4B 40, r2 40) | 80 |
| S2 updates (teacher 24 incl. 4 top-up, model wrong 16) | 40 |
| S3 retractions (teacher 15, model 15) | 30 |
| S4 skip decisions (model stored a labelled skip 5, model skipped a labelled fact 15, teacher skips 40) | 60 |
| S5 control: teacher adds (Opus 20, Sonnet 20) | 40 |
| S6 Roman Urdu / Urdu script / mixed | 30 |

  Totals: 134 teacher labels / 146 model outputs; Opus 142 / Sonnet 138; en 134, roman-ur 89, ur 24, mixed 33.
* **Blinding:** the review page shows the conversation and one AI-generated proposed operation, never author, model,
  stratum, origin or correctness; the original labels live in a separate key file never published.
* **Interface:** reviewer chooses remember / update / retract / skip / unsure, judges the proposal's details
  (correct / partly / wrong / not applicable), may correct entity, attribute, value, target memory, and explain.
  Decisions are stored per reviewer (each sees only their own); versioned JSON export (`r4-phaseA-review/1`).
* **Analysis** (committed before any decision existed): human-vs-label agreement and label error rate with Wilson
  intervals per stratum / author / origin / language; share of model "false memories" a human judges correct;
  human-human agreement and Cohen's κ on the overlap set.
* **Status:** review in progress by the owner; no results yet.

---

## 14. Threshold-rule comparison (no selection) [X]

Two candidate rules for the exploratory threshold hypothesis, compared by a development-set proxy (1,000 draws of 24
episodes; optimistic, since calibration and read-out overlap):

| Model (seed 1) | Rule | Δ false / 100 (median, p5-p95) | Δ recall (median) | Ops kept | Draws with Δ recall < −0.03 |
|---|---|---|---|---|---|
| Qwen3-4B | recall-capped (loss ≤ 0.02) | −33 (−43 to −24) | −0.014 | 85 % | **15 %** |
| Qwen3-4B | 85 % retention | −24 (−33 to −24) | −0.011 | 89 % | 2 % |
| Gemma 4 E2B | recall-capped | −16 (−38 to −11) | −0.019 | 88 % | 6 % |
| Gemma 4 E2B | 85 % retention | −16 (−16 to −11) | −0.019 | 88 % | 0 % |
| Qwen3-1.7B control | recall-capped | −31 (−31 to −26) | −0.014 | 82 % | 4 % |
| Qwen3-1.7B control | 85 % retention | −26 (−31 to −11) | −0.006 | 86 % | 0 % |

Recall-capped removes more false memories for the strongest model but needs human-verified calibration labels and is
noisier; 85 % retention is label-free and stable but does not target recall. Confidences, and therefore thresholds,
depend on the inference stack (E1), so a threshold must be fixed on the stack that is evaluated. **No rule chosen.**

---

## 15. Infrastructure, compute and reproducibility

| Item | Value |
|---|---|
| Compute | Kaggle, 2 × Tesla T4 per session (sm_75, no bf16), CPU kernels for exports (no GPU quota); a 4-vCPU container as the CPU reference |
| Inference | llama.cpp `7a4117e` (CUDA build for T4; CPU build for reference), llama-server chat endpoint, `--jinja`, `--reasoning-format auto`, `-ngl 99`, `-c 8192`, `--parallel 1`, no prompt cache |
| Training / Transformers | torch 2.11.0+cu130, transformers 5.23.0, peft 0.21.3 (r2 / r3, E1) / 0.22.0 (pilot), accelerate 1.16.0 |
| GPU time used (approx.) | checks + parity ≈ 0.8-1.0 h; wave A 1.0 h; pilot P0 16 min + P1 training 85 min + P3 evaluation 61 min ≈ 2.7 h; E1 1.72 h + 1.61 h = **3.33 h** (of 3.5 approved) |
| Kaggle-specific fixes | CUDA driver path for CMake; pinned web-UI archive for the llama-server build; read-only inputs (copy binaries, chmod); dropped versioned `.so` symlinks (recreated); auto-extracted dataset archives; old `torchao` 0.10.0 in the image (uninstall before peft) |
| Reproducibility checks | 12 replay tests reproduce every committed result; T4 determinism (two GPUs byte-identical); exact reproductions of historical r2 / r3 and seed-1 pilot numbers in E1; pilot Q4 re-export identical in all 311 tensors (metadata differs only) |

---

## 16. Failures, deviations and corrections (complete list)

1. **Wave A selection rule** produced no qualifier (near-silent baseline); amendment A3 written after results,
   labelled as such.
2. **Qwen3.5-2B**, ranked first before measurement, was the weakest candidate zero-shot (runaway generations).
3. **Wave B** never ran.
4. **E1 export v1** failed building llama-server (missing web-UI archive); fixed by building only `llama-quantize`.
5. **E1 Transformers cells crashed** in the first GPU run (`torchao` 0.10.0 makes peft 0.21.3 refuse LoRA layers);
   the historical kernel had uninstalled it, the E1 kernel had not (a preflight miss). Re-run approved with only that
   setup fix, local + Kaggle CPU preflight first, separate kernel, both GPUs used (pilot open-loop cell ran in
   parallel with the r2 reproduction gate), hard cap 6,100 s. All gates passed.
6. **E1 protocol wording:** `70d244cc` was the `main` hash, not a recorded pin; corrected (no effect on content).
7. **Pilot Q4 re-export** hash differed from seed 1; diagnosed as metadata only (311 / 311 tensors identical).
8. **Interim E1 reading corrected:** an exploratory "closed-loop recipe gap ≈ 0.10" (computed on Q4-C) was wrong;
   the measured recipe gap on Transformers is 0.033 (n.s.) and the difference is stack × adapter interaction.
9. **Phase A sample:** too few model cases existed for two quotas (17 wrong model updates, 6 stored skips); topped up
   with teacher items of the same type (recorded). One blinding leak (model names in packet metadata) found and
   removed before publishing.

---

## 17. Main findings (for the paper)

1. **Capacity does not reduce false memories.** 0.6B → 1.7B (fine-tuned) and 1.7B → 4B (matched pilot) both increased
   true recall and precision but left the absolute number of false memories per 100 sessions flat or higher
   (1.7B r2 141 / 156; 4B pilot 155 vs control 141 closed). Larger models store more, including more noise.
2. **The 4B is the best foundation on quality** (closed F1 0.331 vs 0.164 control; equal-volume precision +0.21;
   skip traps 0 / 100; best updates and retractions), but it fails the false-memory criterion in seed 1.
3. **Inference precision matters as much as training.** Q4_K_M quantisation costs a fine-tuned 1.7B ≈ 0.06 F1 and
   0.06-0.08 recall; it explains ≈ 70-80 % of the gap between two 1.7B fine-tunes. Its damage is adapter-dependent
   and grows in closed loop. Backend choice (Transformers vs llama.cpp at F16) does not matter.
4. **Constrained decoding is a validity tool with a false-memory cost** for models with weak native format: it turns
   would-be invalid outputs into stored operations.
5. **Labels and metrics are a large part of "false memories".** Exploratory audits: ≈ 23-30 % are correct facts
   penalised by naming / granularity conventions, ≈ 18-19 % are true but not worth storing; only ≈ 30-45 % are
   genuine model errors. The two AI teachers disagree on the storage threshold. No label is human-verified.
6. **Confidence thresholds can cut false memories by roughly a quarter to a third for 1-2 points of recall** (4B,
   descriptive), but must be fixed on held-out data, on the evaluated stack, under a rule chosen in advance.
7. **Small benchmarks cannot resolve realistic false-memory differences.** With 24 episodes, the minimum detectable
   difference is ≈ 52 false memories per 100 sessions; a 30-per-100 effect needs ≈ 75-100 independent episodes, more
   once training-seed variance is included.

---

## 18. Limitations and threats to validity

* **One training seed** for every fine-tuned system; seed variance unknown.
* **24 validation episodes**, used repeatedly for development (pilot, diagnosis, E1); intervals wide.
* **Synthetic, AI-generated data and labels**, never human-verified; two teacher conventions; synthetic personas may
  not reflect real user data.
* **Strict matcher** penalises correct paraphrases and naming variants for every model (biases absolute numbers, not
  matched comparisons, to first order).
* Manual audits are **single-annotator, non-blind, AI-performed** (exploratory).
* **Q4 effect measured for 1.7B adapters only**; its effect on 4B / Gemma unknown.
* Zero-shot screen used one prompt and Q4 for all models; vendor-recommended sampling not used.
* Model search relied on vendor cards; wave B never measured.
* **Test split untouched**: no result here is a final, held-out estimate.
* Latency figures on T4 are planning numbers; the CPU reference is the deployment-relevant one.

---

## 19. Open questions and next steps (owner decisions pending)

1. Complete the R4 Phase A human review; analyse with the committed script; then decide on R4 phases B-D.
2. Choose the threshold rule (recall-capped, 85 % retention, or none in E2).
3. Choose E2's primary evaluation precision (F16 or pre-registered Q8_0), with Q4_K_M as the deployment cell.
4. Optional ≈ 1 GPU-hour: Q4 vs F16 for the 4B and Gemma pilot adapters (does quantisation hurt them as much?).
5. Build human-verified calibration and independent evaluation sets; measure seed variance; then pre-register E2
   (three seeds, five original criteria unchanged).
6. Only after E2 passes: freeze one configuration and run it once on the test split before any adoption.

---

## 20. File index (`research/iris/`)

| Topic | Files |
|---|---|
| Model search | `foundation-2026-11/MODEL-SHORTLIST-2026-11.md`, `REPORT.md`, `model_verification.json`, `verify_models.py` |
| Failure analysis | `foundation-2026-11/REPORT.md` §1, `failure_analysis.py` / `.json` |
| Evaluation plan, amendments A1-A4 | `foundation-2026-11/EVAL-PLAN.md`, `run_config.json` |
| Stage 0 | `foundation-2026-11/stage0/CHANGES.md`, `metric_audit.*`, `inspect_labels.json`, `parity.*`, `bench*` |
| Kaggle checks | `foundation-2026-11/stage1-kaggle/KAGGLE-CHECK.md`, `parity_report.json`, `hw-noise-cpu/` |
| Wave A | `foundation-2026-11/WAVE-A-RESULTS.md` / `.json`, `results/foundation-2026-11/<system>/` |
| Pilot | `foundation-2026-11/pilot/PILOT-PROPOSAL.md`, `PILOT-S1-RESULTS.md`, `PILOT-S1-COMPARISON.json`, `compare_pilot.py`, `infra_rules.*`, `configs/`, `example-ids.json`, `results/foundation-2026-11/pilot-s1/` |
| Diagnosis, thresholds | `foundation-2026-11/next-phase/NEXT-PHASE-ASSESSMENT.md`, `control_diagnosis.*`, `threshold_opportunity.*` |
| E1 | `next-phase/E1-PROTOCOL.md`, `E1-DECISION-MEMO.md`, `E1-PREFLIGHT.md`, `E1-RERUN.md`, `E1-RESULTS.md`, `E1-DECOMPOSITION.json`, `E1-EXPLORATORY.json`, `e1/` (runner, gates, analysis), `results/foundation-2026-11/e1/` |
| Power, E2 | `next-phase/calibration_power.*`, `e2_sample_size.*`, `E2-DESIGN-REQUIREMENTS.md` |
| Labels, R4 | `next-phase/R4-DATA-QUALITY-PROPOSAL.md`, `r4-phaseA/` (sampler, packets, key, review page, analysis), `audit-r4/` |
| Thresholds | `next-phase/THRESHOLD-RULES-COMPARISON.md`, `threshold_rules_compare.*` |
| Decisions | `next-phase/E1-DECISION-REPORT.md` (interim), `DECISION-REPORT-2026-11-20.md` (final) |
| Kaggle kernels | `scripts/kaggle/{wave_a*, pilot_*, e1_export, e1_eval, e1_eval_t, e1_preflight_t}` |
| Code | `codeply_iris/` (`infer.py`, `evaluate.py`, `train.py`, `confidence.py`, `contract.py`, `metrics.py`, `store.py`), `tests/test_foundation.py` |

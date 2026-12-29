# ThinkingLabs

## Machines that learn are the whole point.

The deep learning revolution produced extraordinary artifacts — and every one of
them is frozen. Trained once, deployed static, incapable of becoming more than
what it already is. A system that cannot learn from its own experience is not
intelligence; it is a very sophisticated recording.

ThinkingLabs exists to close that gap. We build the machinery of plasticity:
models that write what they learn into their own weights, consolidate it, verify
it, and keep growing — systems whose intelligence is a process, not a snapshot.

---

## Research programs

### Plastic memory

Facts stated in conversation, written directly into weight matrices. No gradients,
no retrieval databases, no context-window tricks — the artifact itself is the
memory. Consolidation, competitive readout, interference-free scaling: the
mechanisms are copied from hippocampal neuroscience and validated behaviorally,
byte by byte.

[visitor-runtime](https://github.com/Thinking-LabsHQ/visitor-runtime) ·
[robotic-memory-tools](https://github.com/Thinking-LabsHQ/robotic-memory-tools) ·
[robotic-continuous](https://github.com/Thinking-LabsHQ/robotic-continuous)

### Training, rebuilt

Gradient descent as practiced is a pile of unexamined defaults. We rebuild it
multiplier by multiplier — optimizer geometry, hyperparameter transfer, data
ordering, activation sparsity — with one rule: nothing counts until it is
measured.

[robotic-training](https://github.com/Thinking-LabsHQ/robotic-training)

### Self-modifying artifacts

A model that learns should carry its learning machinery inside itself. RGF is
a model artifact format — derived from GGUF — where the artifact embeds its own
write machinery as WebAssembly and modifies its own weights through a guarded
host API. One file, portable to any conforming runner.

[rgf-format](https://github.com/Thinking-LabsHQ/rgf-format)

### Self-directed improvement

The inner conductor: orchestration machinery that lets a system evaluate its own
behavior counterfactually, distill its own expertise, and schedule its own
consolidation. The long-term arc is models that steer their own growth.

[robotic-orchestrator](https://github.com/Thinking-LabsHQ/robotic-orchestrator)

---

## Artifacts

**[Robotic-1](https://huggingface.co/ThinkingLabs/robotic-1)** — the first model
that learns without training. A 1.7B-parameter artifact that writes memories into
its own weights and carries them inside the file. The demonstration artifact of
the plastic-memory program; the beginning, not the destination.

## How we work

- **The weights are the memory.** Anything stored outside the artifact is a workaround.
- **Never overwrite.** New knowledge is allocated, never written over what exists.
- **Nothing hand-tuned.** Calibration is measured and converged by machines.
- **Copy the brain at the mechanism level**, not at the metaphor level.
- **Negative results are results.** We publish falsifications alongside breakthroughs.
- **Everything open.** MIT licensed, all of it.

---

*ThinkingLabs — because a model that cannot learn is not yet a mind.*

# ThinkingLabs

**We build models that learn.**

Every neural network you have ever used is frozen. It knows what it was taught at
training time and nothing more — tell it your name and it forgets when the
conversation ends. ThinkingLabs builds the alternative: models whose weights are
plastic, that incorporate what they learn in conversation directly into their own
structure. No finetuning. No RAG. No external memory. The artifact itself learns.

Our first public artifact is [Robotic-1](https://huggingface.co/ThinkingLabs/robotic-1) —
a model that writes memories into its own weights and carries them inside the file.

## The architecture

```mermaid
flowchart TD
    subgraph plasticity[" "]
        VR["visitor-runtime<br/>memory-write shim: facts encoded into dead FFN capacity"]
        MT["robotic-memory-tools<br/>consolidation, calibration, lateral inhibition"]
        RC["robotic-continuous<br/>the perpetual learning loop"]
    end
    subgraph capability[" "]
        RT["robotic-training<br/>gradient training rebuilt, measured multipliers"]
        RO["robotic-orchestrator<br/>the inner conductor: counterfactual evaluation, distillation"]
    end
    VR --> MT --> RC
    RC --> RO
    RO --> RT
```

| Repository | What it is |
|---|---|
| [visitor-runtime](https://github.com/Thinking-LabsHQ/visitor-runtime) | The core: writes conversational facts directly into GGUF weights |
| [robotic-memory-tools](https://github.com/Thinking-LabsHQ/robotic-memory-tools) | Consolidation, write-verify calibration, ensemble merge, lateral inhibition |
| [robotic-continuous](https://github.com/Thinking-LabsHQ/robotic-continuous) | The perpetual learning loop — consolidation in the model lifecycle |
| [robotic-orchestrator](https://github.com/Thinking-LabsHQ/robotic-orchestrator) | The inner conductor — orchestration of self-improvement |
| [robotic-training](https://github.com/Thinking-LabsHQ/robotic-training) | Training rebuilt from scratch, maximum intelligence per FLOP |

## The principles

- **The weights are the memory.** Anything stored outside the artifact is a workaround.
- **Never overwrite.** New knowledge is allocated in measured dead capacity — neurogenesis, not surgery on what exists.
- **Nothing hand-tuned.** Calibration is measured behaviorally and converged by machines.
- **Copy the brain at the mechanism level.** Pattern separation, consolidation, competitive inhibition — not deep-learning folklore.
- **Negative results are results.** The full research log publishes falsifications alongside breakthroughs.

Everything MIT licensed. Everything in the open.

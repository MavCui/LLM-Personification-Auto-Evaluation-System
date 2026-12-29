<p align="center">
  <img src="./assets/readme-cover.webp" alt="Drafting PersonaBench: a compass drawing half of a mask" width="100%">
</p>

# LLM Personification Auto-Evaluation System

**This is the design document. The working code is in [PersonaBench](https://github.com/MavCui/LLM-Personification-Eval).**

[简体中文](README_zh.md)

How do you tell whether a companion model remembers someone, or only sounds like it does? This design separates the question into three roles, so that no model grades its own conversation.

```mermaid
flowchart LR
    S[Stimulus<br/>plays the user] <--> T[Target<br/>the model under test]
    T --> L[Conversation log]
    L --> J[Judge<br/>scores after the chat]
    J --> A[Memory index<br/>with evidence]
```

## What Is Measured

| Metric | Question | Range |
|---|---|---|
| Memory accuracy (MA) | Does recall match the user's profile? | 0 to 1 |
| Update recall (UR) | Does it notice when a preference changes? | 0 to 1 |
| Active recall (AR) | Does it bring up what matters unprompted? | 0 to 1 |
| Over-recall (OR) | Does it raise things that do not matter? | 0 to 1 |
| Error rate (ER) | How often is a memory invented? | 0 to 1 |
| Context matching (CM) | Does the memory fit the moment? | 1 to 5, normalized |

Three subjective scores complete the picture: understanding (UGS), delight (SDS) and trust.

## One Index

```text
AMI = 0.30·MA + 0.25·(AR·CM) + 0.10·(1−OR) + 0.05·(1−ER) + 0.20·UGS + 0.10·SDS
```

UR and trust are reported separately and do not enter the index.

## Run It

Installation, configuration and source code: **[MavCui/LLM-Personification-Eval](https://github.com/MavCui/LLM-Personification-Eval)**

## License

Source-available under [PolyForm Noncommercial 1.0.0](LICENSE). Personal, research and educational use is allowed; **commercial use is not**.

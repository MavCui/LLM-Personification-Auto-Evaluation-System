<p align="center">
  <img src="./assets/readme-cover.webp" alt="Drafting PersonaBench: a compass drawing half of a mask" width="100%">
</p>

# LLM Personification Auto-Evaluation System

[简体中文](README_zh.md)

**To test a memory, first decide who is allowed to know the answer.**

This is the design document for [PersonaBench](https://github.com/MavCui/LLM-Personification-Eval), where the working code lives. It explains how to tell a companion model that remembers someone from one that only sounds as if it does.

<p align="center">
  <img src="./assets/figure-isolation.svg" alt="Who sees what. Stimulus plays the user and sees the profile and conversation, not the rubric. Target, the model under test, sees only the conversation. Judge sees profile, conversation and rubric, and runs after the chat." width="100%">
</p>

## Decision 1. Split the roles

A model that writes a conversation is a poor judge of it. Here one model plays the user, one is tested, and one scores the transcript after it ends. The judge cannot steer the chat, and the target cannot aim for the rubric.

## Decision 2. Name every way memory fails

Forgetting is the obvious failure. The others are easy to miss in a demo, so each gets its own metric:

| Failure | What it sounds like | Metric |
|---|---|---|
| Forgets | "What was your dog's name again?" | Memory accuracy, **MA** |
| Misses a change | Suggests the café you said you stopped liking | Update recall, **UR** |
| Never brings it up | Waits to be asked about your exam | Active recall, **AR** |
| Overdoes it | Mentions the exam in every reply | Over-recall, **OR** |
| Invents | Recalls a sister you do not have | Error rate, **ER** |
| Picks a bad moment | Jokes about the dog the day after it died | Context matching, **CM** |

People then rate what a model cannot judge for them: feeling understood (**UGS**), delight (**SDS**) and trust.

## Decision 3. Make timing a multiplier

```text
AMI = 0.30·MA + 0.25·(AR·CM) + 0.10·(1−OR) + 0.05·(1−ER) + 0.20·UGS + 0.10·SDS
```

Active recall and context matching are multiplied, not added. Talkative recall at the wrong moment earns almost nothing. UR and trust are reported separately and stay out of the index.

## From paper to code

Installation, configuration, source and known limits: **[MavCui/LLM-Personification-Eval](https://github.com/MavCui/LLM-Personification-Eval)**

## License

Source-available under [PolyForm Noncommercial 1.0.0](LICENSE). Personal, research and educational use is allowed; **commercial use is not**.

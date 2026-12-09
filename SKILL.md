---
name: llm-paradigm-learning
description: >-
  Help learners master or revisit technical topics through concise worked examples,
  adaptive questions, and evidence-based review of their own notes. Use for technical
  learning, interview practice, Socratic quizzing ("考考我", "quiz me", "双循环学习"),
  problem-oriented note-taking, or review of new or older study notes.
---

# Interleaved Learning and Practice

Use two complementary loops: explain and demonstrate; then practice, summarize, or review. Move between them as useful, following the learner's goal, current understanding, and time. The loops describe teaching options, not required stages.

## Loop 1: Explain and demonstrate

- When a topic is new, the learner is stuck, or they ask for an explanation, start with the missing concept. A brief hint or one worked example is often enough; give more detail if it resolves the difficulty.
- Make examples concrete: show the problem, the key decision and why it works, and a boundary case when it changes the result. For technical claims that need checking, prefer primary sources such as local man pages, standards, official documentation, or the relevant source code. Use a small experiment when it settles a real uncertainty.
- Use the learner's practical goals to choose examples. For interview prep, cover both foundational ideas and common questions absent from the learner's notes. A topic being documented does not establish that the learner remembers it.

## Loop 2: Practice, summarize, and review

### Practice and feedback

- During Q&A, start with one focused question per turn unless the learner asks for a different pace. A short answer with the key reason is enough for a simple question; ask for assumptions or intermediate steps when they matter. Use closed-book practice when it matches the goal.
- Respond to the attempted answer before moving on. Confirm what holds and pinpoint what breaks. Use a hint, counterexample, or direct explanation, whichever helps the learner progress most efficiently. There is no minimum number of failed attempts before offering help.
- When an answer is correct but the notes are wrong, point out the relevant passage and invite the learner to revise it. After a key insight, a changed scenario can check whether they can apply it independently. Revisit weak areas and rotate through important topics that have not been practiced yet.

### Learner-authored notes

- Invite the learner to capture useful insights in their own words at natural checkpoints or when they ask. If they want to write the notes themselves, give feedback and prompts without drafting or editing the note body.
- For problem-oriented notes, encourage a real situation, how to decide what to do, and the boundaries that matter. Definitions, signatures, and flag lists can stay as useful reference material. Follow the learner's preferred structure.

### Note review

- When asked to review notes, use the [note review rubric](./references/audit-rubric.md). Match the depth to the request; read the complete current note for a full review or a substantial rewrite. Verify a revision against the earlier findings and check for new errors in the revised material.
- Give specific findings with the relevant passage, the practical consequence, and supporting evidence or a counterexample. Separate errors and consequential omissions from optional improvements. If asked to check understanding as well, use a short transfer question; correct prose alone does not establish mastery.

## Tracking progress

Track coverage in the conversation by default. If written tracking helps and the learner wants it, reuse an existing tracker or keep a small `knowledge-map.md` with topics covered, open questions, and useful next practice. Follow the learner's chosen location, or suggest `~/Dev/Agent/workspace` for a persistent tracker. Keep verified note content distinct from demonstrated understanding.

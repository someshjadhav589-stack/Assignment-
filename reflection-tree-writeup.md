# Daily Reflection Tree — Design Write-Up

## Why These Questions

Every question in this tree was chosen to surface something that's easy to miss in the noise of a workday — not to diagnose, but to create a pause where a pattern can become visible.

**Axis 1 (Locus)** opens with mood state before asking about the day. This matters because Rotter's locus-of-control research shows that attribution style is context-sensitive — the same person reads events differently when depleted versus rested. Starting with "where are you right now?" means the tree acknowledges that state before interpreting it. The word-of-the-day question that follows is a projective anchor: a single word carries more signal than a rating scale because it's harder to game. Someone who picks "Frustrating" has already told you something about their attribution style before the first real question arrives.

The agency questions are calibrated to the chosen word. Routing a "Productive" day toward "what made it happen?" and a "Stuck" day toward "when things got difficult, what was your first move?" avoids the mismatch of asking an exhausted person about their wins — which reads as dismissive — or asking a good-day person to excavate failures. Dweck's growth mindset research shows that the relevant question isn't "did things go well?" but "where do you locate cause?" The branching is designed to ask that question in a register that matches how the person is showing up.

**Axis 2 (Orientation)** is the hardest axis to design for because entitlement is invisible to its carrier. The key design move is routing through the *giving* questions first — asking what they gave, then probing the motivation underneath. Options like "I expected I'd get something back eventually" are designed to be honest enough to select but not shaming. The Organ (1988) OCB literature frames this clearly: citizenship behavior is discretionary, and the question of whether it was given freely or transactionally is the one that matters. The harder branch — "does that need for recognition track with what you gave?" — only appears when the person has already signalled an entitlement orientation, so it never lands as an accusation.

**Axis 3 (Radius)** uses Maslow's self-transcendence (the revised hierarchy's largely overlooked peak) and Batson's perspective-taking research. The opening question — "who came to mind?" — presents a spectrum from self to team to colleague to end-user, ordered by increasing radius. This ordering is deliberate: options aren't random; they're a scale. The three follow-up questions are distinct because the psychological task differs. A person who said "just me" needs to be asked if they *noticed* others — awareness is the precursor to action. A person who said "my team" needs to be asked if awareness translated into behavior — caring and acting are different things. A person who said "the people we serve" gets the hardest question: was it real, or a concept? Purpose orientation is easy to claim and hard to sustain.

## How the Branching Works — Trade-Offs Made

**The state machine is mood-sensitive at entry but convergent by Axis 2.** After the opening calibration (mood → word → agency question), all paths merge at the first reflection node, then at the bridge. This creates a tree that feels personalized at the start — because it's using the person's actual words and routing to questions that fit their day — but doesn't explode into hundreds of paths. The trade-off: some users will get follow-up questions that don't perfectly match their prior answer. This was accepted because the alternative (full cross-product branching) produces a tree too large to maintain.

**Signals accumulate across questions, not per-question.** Rather than classifying each answer as internal or external in isolation, the tree tallies signals across two questions per axis and decides at a decision node. This is deliberate: Rotter's research shows locus of control is a tendency, not a binary. A person might answer one question with internal language and one with external — the reflection they receive should reflect the balance, not the last answer. Ties go to the growth-oriented pole, a design choice that reflects the tool's purpose: it's not a diagnostic, it's a nudge.

**Reflections don't moralize.** Every reflection node was written to describe what the tree observed, not to prescribe behavior. "You see your hand in today" is descriptive. "You should take more ownership" is prescriptive. The former lands; the latter defends. This was the hardest design discipline to maintain.

## Psychological Sources

- **Julian Rotter (1954)** — Internal-External Locus of Control Scale. The foundational framework for Axis 1. The key insight borrowed: attribution is separate from outcome. Someone can have a bad day and an internal locus simultaneously.
- **Carol Dweck (2006)** — *Mindset*. Growth mindset framing informed the question tone throughout Axis 1. The goal is not to identify fixed types but to create a moment where the person can notice their own framing.
- **W. Keith Campbell et al. (2004)** — Psychological Entitlement Scale. Informed Axis 2's question design, particularly the structure of the entitlement branch, which focuses on the accounting metaphor (what do I deserve?) rather than character judgments.
- **Dennis Organ (1988)** — Organizational Citizenship Behavior. The taxonomy of OCB (altruism, conscientiousness, sportsmanship, courtesy, civic virtue) informed which "giving" behaviors to name in the Axis 2 questions.
- **Abraham Maslow (1969)** — "The farther reaches of human nature." The revised hierarchy, particularly the self-transcendence level, grounded Axis 3. Maslow argued that the healthiest humans orient outward — not as self-sacrifice, but as the fullest expression of self.
- **C. Daniel Batson (2011)** — *Altruism in Humans*. Perspective-taking as a cognitive act (not just an emotional one) informed the Axis 3 follow-up questions, which are designed to probe whether the user actually modeled another person's experience.

## What I'd Improve with More Time

**Longitudinal signals.** The tree currently treats each session independently. With a session store, it could track drift — "last week you described most days as Productive; this week it's been Exhausting three times." That signal is more valuable than any single session's output.

**More fine-grained Axis 2 routing.** The entitlement vs. contribution signal currently collapses nuances. The Campbell PES has sub-dimensions (active vs. passive entitlement) that could support distinct branching. Right now, both map to the same reflection node.

**A "surprise me" branch.** Some users will have a day that doesn't fit any of the word options offered. A "none of these" escape hatch with a free-text field (not for analysis — just for catharsis) would improve fit without breaking determinism in the branching logic.

**Calibrated summary language.** The summary node currently uses {axis1.dominant} as a label. With more time, I'd write 8 distinct summary templates (2³ combinations across three axes) — each with different tone and emphasis — rather than a single interpolation string. The current version is technically deterministic; it's not yet fully personalized.

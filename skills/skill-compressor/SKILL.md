---
name: skill-compressor
description: Simplify and sharpen an existing skill. Use when a skill feels too long, too procedural, over-specified, hard to trigger, or when the user wants a skill rewritten in a style similar to concise skills like grill-me.
argument-hint: "Skill text or path to simplify"
---

Simplify this skill without weakening its intent.

First identify the one behavior the skill is meant to induce. Preserve that behavior and remove everything that reads like process documentation, policy repetition, or obvious agent behavior.

Prefer a short imperative body over a structured manual. A good skill should feel like a strong behavioral nudge, not a checklist.

Keep only:

- What mode or posture the agent should enter.
- The key action pattern it should follow.
- Any non-obvious constraint that changes behavior.
- The expected ending, if it matters.

Move trigger conditions into the frontmatter `description`, not the body.

When rewriting:

- Collapse repeated instructions into one sentence.
- Replace long sections with one clear paragraph when possible.
- Keep domain-specific rules only if they prevent likely mistakes.
- Avoid generic reminders like “respect the repo” or “verify your work” unless the skill’s purpose changes how verification should happen.
- Preserve critical delegation/context-control guidance if the skill is for long-running work.

Output a complete replacement `SKILL.md`.
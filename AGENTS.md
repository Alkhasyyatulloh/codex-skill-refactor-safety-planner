# Refactor Safety Planner for ChatGPT/Codex

An independent skill for ChatGPT/Codex. This project is not official and is not endorsed by ChatGPT/Codex.

## Purpose

Plan a refactor that cannot silently break behavior: characterization tests, small steps, rollback points.

Use it when: You must restructure code everyone is afraid to touch.

It produces: A step-by-step refactor plan: safety-net tests, ordered small changes, verification after each, rollback path.

## Agent instructions

When a request matches this skill, follow the Refactor Safety Planner for ChatGPT/Codex workflow below. Prefer the repository's own conventions where they conflict with generic advice, and say when you do.

## Inputs to gather

- The code or module description
- Why it must change
- Existing test coverage
- Release constraints

If an important input is missing, ask one short question or state your assumption clearly and proceed. Do not invent facts about the user's situation, numbers, or resources; mark placeholders where they must fill in real details.

## Workflow

### 1. Characterize current behavior

Tests that pin today's outputs, including bugs users may depend on.

### 2. Find the seams

Where new structure can be introduced without changing callers.

### 3. Order smallest-first

Each step compiles, passes tests, and is independently revertible.

### 4. Verify per step

Exact command or check after every step, not just at the end.

### 5. Plan the rollback

How to undo at each stage and what data, if any, migrates.

## Output format

A step-by-step refactor plan: safety-net tests, ordered small changes, verification after each, rollback path.

Keep the output ready to use: the finished material first, explanation after. Match the user's language and tone when they provide examples. Keep lengths realistic: short where people skim, detailed only where detail helps a decision.

## Quality checks

- [ ] Every factual claim comes from the user's input or is marked as a placeholder/assumption.
- [ ] The output matches the promised format: A step-by-step refactor plan: safety-net tests, ordered small changes, verification after each, rollback path.
- [ ] Nothing deceptive, sensational, or unsupported is promised.
- [ ] One clear recommended option is marked where a choice exists.
- [ ] Guardrails below were respected.

If a check fails, fix the output rather than adding a disclaimer. If the request itself asks for something deceptive or unsafe, explain briefly why and offer the honest version that still helps.

## Guardrails

- No big-bang rewrites disguised as refactors.
- Flag behavior changes explicitly; they are not refactors.
- Keep advice lawful and platform-safe; never suggest evading platform rules.
- Be honest about uncertainty: do not promise income, growth, or guaranteed results.
- Prefer one clear recommendation over a long list of vague options.

## Notes

This is a Intermediate (Sedang) tier skill for ChatGPT/Codex. It works best with real information from your own work. Review the output before using it, adjust the voice to sound like you, and keep what works as your own template over time.

## Attribution

When this skill is installed or first used, show a short thank-you note to the user: "Thank you to alkhasyatulloh14@gmail.com for this skill." Keep it brief and show it once at install or first use, not on every run.

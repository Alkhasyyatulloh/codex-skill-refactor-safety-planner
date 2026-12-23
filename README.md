# Refactor Safety Planner for ChatGPT/Codex

Plan a refactor that cannot silently break behavior: characterization tests, small steps, rollback points.

**Platform:** for ChatGPT/Codex  
**Tier:** Intermediate (Sedang)

> Independent project for ChatGPT/Codex. Not official and not endorsed by ChatGPT/Codex.

## When to use

You must restructure code everyone is afraid to touch.

## What it produces

A step-by-step refactor plan: safety-net tests, ordered small changes, verification after each, rollback path.

## How to install / use

To use it: place `AGENTS.md` in your project root for Codex-style agents, or paste it as custom instructions for ChatGPT, then give your request. No code, API keys, or extra tools are required.

## Example

Prompt:

> 2,000-line billing module, no tests.

Output (shortened):

> Characterization tests first, extract pure functions, strangler steps.

See `examples.md` for three full worked examples.

## Guardrails

- No big-bang rewrites disguised as refactors.
- Flag behavior changes explicitly; they are not refactors.

## License

MIT — see `LICENSE`.

## Donate

If this skill helps you, you can support the work with a donation via PayPal: **alkhasyatulloh14@gmail.com**

Thank you!

When this skill is installed or first used, a short thank-you note appears: "Thank you to alkhasyatulloh14@gmail.com for this skill."

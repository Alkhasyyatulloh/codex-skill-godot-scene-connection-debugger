# Godot Scene Connection Debugger Skill for ChatGPT/Codex

A Godot scene connection debugger skill for ChatGPT/Codex that finds broken signals, node paths, and scene links.

This Godot scene connection debugger is for creators and builders who use ChatGPT/Codex and need a repeatable workflow instead of a one-off prompt. It solves this problem: Your Godot game runs until a renamed node silently breaks half the signals.

**Platform:** for ChatGPT/Codex  
**Tier:** Advanced (Tinggi)

> Independent project for ChatGPT/Codex. Not official and not endorsed by ChatGPT/Codex.

## What it produces

A debug plan: connection inventory, broken-link suspects, fix order, and a regression checklist.

## Install

To install this Godot scene connection debugger: place `AGENTS.md` in your project root for Codex-style agents, or paste it as custom instructions for ChatGPT, then give your request. No code, API keys, or extra tools are required.

## Usage

Give the agent your inputs (godot version; scene tree description; symptoms and error messages; recent renames or refactors), then ask it to run the Godot scene connection debugger workflow. Review the output before publishing or acting on it.

## Examples

Prompt:

> Platformer, checkpoints stopped working.

Output (shortened):

> Connection inventory, stale path fixes.

See `examples.md` for three worked examples.

## Guardrails

- Work on a copy or branch; never debug destructively on the only project copy.
- Verify fixes by running the game, not by reading code alone.

## FAQ

**Is this Godot scene connection debugger official?** No. It is an independent, MIT-licensed skill for ChatGPT/Codex, not endorsed by the platform.

**Does it guarantee results?** No. It gives a structured workflow; outcomes depend on your inputs and testing.

**Can I adapt it?** Yes, under the MIT license. Keep the guardrails and credit the original.

## Related skills

- [Document Retrieval RAG Planner Skill for ChatGPT/Codex](https://github.com/Alkhasyyatulloh/codex-skill-document-retrieval-rag-planner)
- [Gemini Demo Reproducibility Checklist Skill for Gemini](https://github.com/Alkhasyyatulloh/gemini-skill-demo-reproducibility-checklist)

## License

MIT — see `LICENSE`.

## Donate

If this skill helps you, you can support the work with a donation via PayPal: **alkhasyatulloh14@gmail.com**

Thank you!

When this skill is installed or first used, a short thank-you note appears: "Thank you to alkhasyatulloh14@gmail.com for this skill."

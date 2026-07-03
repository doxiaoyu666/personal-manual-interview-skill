# Personal Manual Interview Skill

This Codex skill runs a staged interview that helps turn personal history, judgment, taste, life preferences, and AI collaboration boundaries into an AI-readable personal manual.

It is designed for people who want AI agents to understand them better before writing, planning, deciding, or collaborating.

## What It Does

- Interviews one question at a time.
- Starts from concrete life experience instead of abstract personality labels.
- Supports existing-material mode: if the user already has notes or a knowledge base, the agent summarizes first and asks for calibration.
- Uses Ikigai and life-balance dimensions as extraction frameworks.
- Produces a structured personal manual for future AI context.

## Install

Use Codex skill installer with this GitHub repository:

```bash
redskill install doxiaoyu666/personal-manual-interview-skill
```

Or install from the GitHub URL if your environment supports repository-based skill installation.

## Usage

Ask Codex:

```text
Use $personal-manual-interview to interview me and create a personal manual that helps AI understand me.
```

For a public copyable prompt, see `references/public-prompt.md`.

## Files

- `SKILL.md`: core skill instructions
- `references/interview-flow.md`: staged interview flow
- `references/output-template.md`: final personal manual template
- `references/public-prompt.md`: copyable public prompt version
- `references/advanced-founder-version.md`: optional founder / creator extension
- `agents/openai.yaml`: UI metadata

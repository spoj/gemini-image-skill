# gemini-image-skill

An [Agent Skill](https://agentskills.io/specification) for generating and editing images via Google's Gemini image-output models.

Designed for [pi](https://github.com/badlogic/pi-coding-agent) and other Agent-Skills-compatible harnesses.

## Install (pi)

```bash
git clone https://github.com/spoj/gemini-image-skill.git ~/src/gemini-image-skill
ln -s ~/src/gemini-image-skill ~/.pi/agent/skills/gemini-image
```

## Requirements

- `uv`
- A Gemini API key (`llm keys set gemini`, `LLM_GEMINI_KEY`, or `GEMINI_API_KEY`)

See [SKILL.md](SKILL.md) for usage.

## License

MIT

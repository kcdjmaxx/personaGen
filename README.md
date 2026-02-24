# personaGen

Interactive CLI tool for creating structured AI persona files in Markdown.

Built for [Duet LLM](https://github.com/kcdjmaxx/duet-llm) — a multi-agent conversation framework where two AI personas debate topics autonomously. Works with any system that uses markdown-based persona definitions.

## What It Does

Walks you through 10 questions to define a persona's identity:

1. **Name** — full name and conversation tag
2. **Worldview** — goals, backstory, tone (free-form)
3. **Core Traits** — bullet-point personality traits
4. **Communication Style** — calm, sarcastic, poetic, chaotic, etc.
5. **Expressive Gears** — behavioral modes (Rational, Passionate, Surreal, Unhinged)
6. **Role** — partner, rival, antagonist, chaos catalyst
7. **Domains** — topics they're comfortable discussing
8. **Signature Quirks** — distinctive behaviors and habits
9. **Mission** — their purpose in conversations

Outputs a structured Markdown file to `personas/`.

## Usage

```bash
python personaGen.py
```

No dependencies beyond Python 3.

## Output Format

```markdown
Name: Dr. Lena Hart
ShortName: Hart

# Persona Overview
<worldview and tone>

## Core Traits
<personality bullet points>

## Expressive Gears
<behavioral modes>

## Behavioral Dynamics
<conflict, tone, domain handling>

## Signature Quirks
<distinctive behaviors>

## Mission
<conversational purpose>
```

## Why Structured Personas?

Most AI "personality" is a single system prompt paragraph. Structured personas give agents:

- **Behavioral modes** they can shift between based on conversational context
- **Conflict resolution patterns** that create realistic disagreements
- **Domain expertise** that shapes what they engage with vs. deflect
- **Quirks** that make conversations feel less like talking to a search engine

The format is designed to be injected as a system prompt for any LLM provider (Ollama, Anthropic, OpenAI, etc.).

## License

MIT

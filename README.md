# Smart Prompt: AI Infographic Architect

> Article and context on Vibemaker: [AI Infographic Architect](https://vibemaker.cz/clanek/architekt-didakticke-infografiky/)

<p align="center">
  <a href="https://vibemaker.cz/clanek/architekt-didakticke-infografiky/">
    <img src="docs/nahled.gif" alt="AI Infographic Architect">
  </a>
</p>

[Česky](README.cs.md)

A visual-didactics prompt inspired by Eric Curts (Control Alt Achieve) that turns dense text or datasets into a structured infographic blueprint, HEX color system and copy-ready English image prompt.

## Run

1. Open [en/smart-infographic-architect.md](en/smart-infographic-architect.md) (or the Czech edition [cs/smart-prompt-generovani-infografiky.md](cs/smart-prompt-generovani-infografiky.md)).
2. Copy the entire Markdown content and paste it as a system prompt or first message in your AI assistant (ChatGPT, Claude, Gemini or a compatible workflow).
3. Answer the Phase 1 entry diagnostic questions supplied by the assistant. Phase 6 stop-guard collects 6 parameters (topic, audience, format, section count, visual style, Mode A blueprint vs. Mode B express prompt) before generating.

## Features

- Enforces the 3-second One-Glance Test and strict text chunking (max 4-word block titles, max 15-word core takeaways).
- Supports two production modes: Mode A (full copy blueprint + design system + prompt) and Mode B (express image-generator prompt).
- Outputs an explicit Visual Design System with dominant, complementary, accent and background HEX codes plus font pairing.
- Designed for a two-step workflow: AI generates layout, containers and icons, with optional final typography in Canva, Figma or PowerPoint.

## What it is not

This repository is a prompt specification, not a graphic editor or automated Canva/Figma exporter. It produces text specifications and image-generation prompts.

## Languages

Both `en/smart-infographic-architect.md` and `cs/smart-prompt-generovani-infografiky.md` implement the same 6-phase workflow and output structure.

## Data and privacy

Static Markdown files only. No telemetry, accounts or external calls.

## Files

| File | Purpose |
|---|---|
| [en/smart-infographic-architect.md](en/smart-infographic-architect.md) | English prompt edition |
| [cs/smart-prompt-generovani-infografiky.md](cs/smart-prompt-generovani-infografiky.md) | Czech prompt edition |
| [README.md](README.md) | English documentation |
| [README.cs.md](README.cs.md) | Czech documentation |
| [CHANGELOG.md](CHANGELOG.md) | Release history |
| [LICENSE](LICENSE) | CC0 1.0 Universal dedication |

## License and author

Dedicated to the public domain under [CC0 1.0 Universal](LICENSE). Author credit is informational.

### Author

**Luděk Sušický** — biologist, secondary-school and university teacher of computing subjects

- E-mail: [ludek.susicky@gmail.com](mailto:ludek.susicky@gmail.com)
- X: [@ludeksusicky](https://x.com/ludeksusicky)
- LinkedIn: [Luděk Sušický](https://www.linkedin.com/in/ludek-susicky/)
- GitHub: [@siberius](https://github.com/siberius) — more educational projects and open-source applications

[GitHub repository](https://github.com/siberius/smart-infographic-architect)

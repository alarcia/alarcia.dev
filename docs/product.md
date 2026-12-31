# Product

## Purpose

alarcia.dev is a digital calling card that brings a professional profile, selected projects, small experiments, and contact details together in one concise place, so visitors can quickly understand the work and find a way to get in touch. It is not a blog or a portfolio-building product. Interactive details and easter eggs may be added when they complement, rather than distract from, that introduction.

## Visitors

Mainly recruiters, and anyone else looking for a concise introduction to the professional profile, selected work, and contact details.

## Product principles

- Make the profile, substantial projects, and contact details easy to find at a glance.
- On desktop, from 1440×780 up, everything is visible without scrolling. Make room by removing content, not with text under 13px.
- Prefer clear, concrete evidence of work over volume or unsupported claims.
- Give substantial projects more prominence than small experiments and toys.
- Projects are the main attraction: aim to feature five or six, and leave room for more tools and toys than that. One desktop screen holds six featured projects and eight tools or toys.
- When a bigger project arrives, the smallest featured one moves down to Tools & Toys.
- Keep interactions and easter eggs optional; they must not obstruct the core introduction.
- Include content when it helps visitors understand the profile or work.

## Glossary

| Term | Definition | Code name |
|---|---|---|
| Project | A medium-sized or serious piece of work presented as primary portfolio work. | `projects` |
| Tool | A small experiment with practical utility. | `toolsAndToys[].type: "tool"` |
| Toy | A small, playful or trivial experiment, including games. | `toolsAndToys[].type: "toy"` |
| Core stack | The best-mastered technologies, shown first and larger than the rest. | `core` |
| Also used | Other technologies used at work or in side projects. | `alsoUsed` |
| Featured link | A project link shown as a button, such as a live demo. | `links[].featured` |

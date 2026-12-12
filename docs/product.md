# Product

## Purpose

alarcia.dev is a digital calling card that brings a professional profile, selected projects, small experiments, and contact details together in one concise place, so visitors can quickly understand the work and find a way to get in touch. It is not a blog or a portfolio-building product. Interactive details and easter eggs may be added when they complement, rather than distract from, that introduction.

## Visitors

People looking for a concise introduction to the professional profile, selected work, and contact details.

## Product principles

- Make the profile, substantial projects, and contact details easy to find at a glance.
- Prefer clear, concrete evidence of work over volume or unsupported claims.
- Give substantial projects more prominence than small experiments and toys.
- Keep interactions and easter eggs optional; they must not obstruct the core introduction.
- Include content when it helps visitors understand the profile or work.

## Glossary

| Term | Definition | Code name |
|---|---|---|
| Project | A medium-sized or serious piece of work presented as primary portfolio work. | `projects` |
| Tool | A small experiment with practical utility. | `toolsAndToys[].type: "tool"` |
| Toy | A small, playful or trivial experiment, including games. | `toolsAndToys[].type: "toy"` |
| Contribution | A recent item of public GitHub activity. | `RecentContributionsCard` |
| Status | A short update about current focus, optionally with tags. | `status` |

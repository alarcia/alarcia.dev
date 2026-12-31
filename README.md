<div align="center">

  <h1><a href="https://alarcia.dev"><img src="public/logo_round.png" alt="alarcia.dev icon" height="40" valign="middle"> alarcia.dev</a></h1>

  <p>
    <a href="https://astro.build/"><img src="https://img.shields.io/badge/Astro-FF5D01?logo=astro&logoColor=white" alt="Astro" /></a>
    <a href="https://www.typescriptlang.org/"><img src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white" alt="TypeScript" /></a>
    <a href="https://www.docker.com/"><img src="https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white" alt="Docker" /></a>
    <a href="https://fontawesome.com/"><img src="https://img.shields.io/badge/Font%20Awesome-528DD7?logo=fontawesome&logoColor=white" alt="Font Awesome" /></a>
    <a href="https://nginx.org/"><img src="https://img.shields.io/badge/Nginx-009639?logo=nginx&logoColor=white" alt="Nginx" /></a>
    <a href="LICENSE"><img src="https://img.shields.io/github/license/alarcia/alarcia.dev" alt="License" /></a>
  </p>

  <p><strong>A digital calling card featuring selected software projects, small experiments, GitHub activity, and contact details.</strong></p>

  <p>
    <img height="420" alt="Desktop view of alarcia.dev" src="public/screenshot.png" />
  </p>

</div>

## About

Professional profiles, projects, activity, and contact details are often scattered across different services. alarcia.dev brings them together in one responsive page that works as a digital calling card.

The page presents substantial projects separately from small tools, experiments, and toys. It is a personal portfolio, not a blog or a portfolio-building product.

## How it works

- Astro generates a static page from independent Bento cards; the browser does not need a client-rendered application.
- On desktop, from 1440×780 up, the whole page fits on one screen. Smaller windows scroll.
- `site.json`, `projects.json`, and `techstack.json` keep profile, project, and technology content separate from card markup.
- A project link with `"featured": true` is shown as a button. To add a demo, add
  `{ "name": "Live demo", "url": "…", "featured": true }` to the project's `links`.
- The screen has room for six projects and eight tools or toys. To move a project down, move its entry
  from `projects` to `toolsAndToys` and add `"type": "tool"` or `"type": "toy"`.
- GitHub activity combines build-time GraphQL data when an optional token is available with client-side public API updates.
- `public/og-image.png` is the preview shown when the link is shared. It is a static image that
  repeats the header text, so replace it when that text changes.

## Stack

- **Astro** builds static HTML, so the portfolio can be served without an application
  server.
- **TypeScript** types Astro component props and uses Astro's strict TypeScript
  configuration.
- **JSON** keeps portfolio content editable without introducing a content
  database.
- **Font Awesome** supplies icons for contact and external
  links.
- **Docker and Nginx** package and serve the generated static files as a small
  container.

## How it was built

Design, architecture, feature decisions, code review and testing are not delegated.
AI coding agents write most of the implementation, working from those decisions and the
rules in [AGENTS.md](AGENTS.md).

## Planned work

Planned changes are tracked in [docs/backlog.md](docs/backlog.md).

---

<div align="center">
  <p>Built with ❤️ by <a href="https://github.com/alarcia">alarcia</a></p>
</div>

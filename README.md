<div align="center">

# Vango website

**A responsive landing site that introduces Vango and hands visitors over to the web app.**

### [Live website: vango-7a661.web.app](https://vango-7a661.web.app)

**Web**<br/>
React · Vite · CSS design tokens · Firebase Hosting

![React](https://img.shields.io/badge/React-61DAFB?logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?logo=firebase&logoColor=black)

<table>
  <tr>
    <td><img src="assets/screenshots/vango-website-hero.webp" width="640" alt="Hero illustration with a route map and phone mock-up" /></td>
  </tr>
</table>
<sub>A detail of the public home page.</sub>

</div>

---

## Project at a Glance

|  |  |
|---|---|
| **Project** | Marketing site for the Vango app |
| **Pages** | Home, About, Contact, Privacy and Terms |
| **Themes** | Light and dark |
| **Hand-off** | Sign-in, demo and invitation links open the web app under the same domain |


## Key Features

- **Responsive pages.** Layouts for phones and desktops.
- **Motion.** Restrained animation in the hero and sections.
- **Design tokens.** Colours and spacing defined once.
- **App links.** Redirects into the Flutter web app.
- **Self-hosted fonts.** No third-party font requests.

## Engineering Highlights

### A site and an app on one domain
- **Problem:** visitors and invited users arrive at the same address.
- **Approach:** the React site serves the public pages and redirects app links to the Flutter build under `/app/`.
- **Outcome:** old and new links land in the right place.

### Themes from tokens
- **Problem:** hand-picked colours per component make dark mode fragile.
- **Approach:** both themes are defined as CSS tokens.
- **Outcome:** themes stay consistent.

### A light static build
- **Problem:** a landing page should not need a server.
- **Approach:** the site is a static Vite build on Firebase Hosting.
- **Outcome:** simple hosting and fast loads.

More: [docs/ENGINEERING_CHALLENGES.md](docs/ENGINEERING_CHALLENGES.md).

## Architecture

<p align="center">
  <img src="assets/diagrams/system-overview.svg" alt="Vango website system overview diagram" width="900" />
</p>

```mermaid
flowchart LR
    V[Visitor] --> S[React site]
    S --> P[Public pages]
    S -->|sign-in, demo, invite| A[Flutter web app]
```

Details: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Technology Stack

| Layer | Technology |
|---|---|
| Interface | React 18, React Router 6 |
| Build | Vite 5 |
| Styling | Plain CSS with design tokens, Fontsource |
| Hosting | Firebase Hosting |


## Documentation

| Read | For |
|---|---|
| [Technical case study](docs/TECHNICAL_CASE_STUDY.md) | End-to-end write-up |
| [Architecture](docs/ARCHITECTURE.md) | Layers, flows and diagrams |
| [Engineering challenges](docs/ENGINEERING_CHALLENGES.md) | Problem, approach, trade-offs, outcome |
| [Product overview](docs/PRODUCT_OVERVIEW.md) | Features and flows |
| [Privacy and source](docs/PRIVACY_AND_SOURCE.md) | What is and is not published |


## Source Code

This repository is a portfolio showcase of project work. It contains no source code; the project's code is private to its owners. See [RIGHTS.md](RIGHTS.md) for usage terms.

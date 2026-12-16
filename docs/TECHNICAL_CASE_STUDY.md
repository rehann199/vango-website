# Technical Case Study: Vango website

A responsive landing site that introduces Vango and hands visitors over to the web app. It is based on read-only inspection of the project. No source is reproduced; descriptions are deliberately high level.

## 1. Context

The website explains what Vango does and sends people into the app when they are ready.

## 2. Requirements that shaped the design

| Area | Requirement |
|---|---|
| Responsive | Works on small and large screens |
| Themes | Light and dark |
| Simplicity | Static hosting |


## 3. Architecture

The main parts, from the interface down: Pages; Design system; Routing; Hosting. See [ARCHITECTURE.md](ARCHITECTURE.md) for diagrams.

## 4. Key decisions

### A site and an app on one domain

Visitors and invited users arrive at the same address. So the React site serves the public pages and redirects app links to the Flutter build under `/app/`. Routing rules have to stay in step across both builds.

### Themes from tokens

Hand-picked colours per component make dark mode fragile. So both themes are defined as CSS tokens. Components must use tokens rather than raw values.

### A light static build

A landing page should not need a server. So the site is a static Vite build on Firebase Hosting. Anything dynamic belongs in the app.

## 5. Technology

| Layer | Technology |
|---|---|
| Interface | React 18, React Router 6 |
| Build | Vite 5 |
| Styling | Plain CSS with design tokens, Fontsource |
| Hosting | Firebase Hosting |

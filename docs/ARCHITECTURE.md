# Architecture

All diagrams are original and conceptual. They describe responsibilities, not production class or file names.

## 1. Layers

```mermaid
flowchart TD
    L0[Pages]
    L1[Design system]
    L2[Routing]
    L3[Hosting]
    L0 --> L1 --> L2 --> L3
    L3 --> X0[Flutter Web App]
```

## 2. Main flow

```mermaid
flowchart LR
    V[Visitor] --> S[React site]
    S --> P[Public pages]
    S -->|sign-in, demo, invite| A[Flutter web app]
```

## 3. Responsibilities

| Layer | Responsibility |
|---|---|
| Pages | Home, About, Contact, Privacy, Terms |
| Design system | CSS tokens, themes and fonts |
| Routing | React Router and app redirects |
| Hosting | Static files on Firebase Hosting |


## 4. Connected systems

| System | Used for |
|---|---|
| Flutter Web App | Served under /app/ |

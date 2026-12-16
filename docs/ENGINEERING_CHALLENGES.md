# Engineering Challenges

Outcomes describe intended behaviour of the design; no metrics are claimed.

---

## 1. A site and an app on one domain

**Problem**
Visitors and invited users arrive at the same address.

**Engineering approach**
The React site serves the public pages and redirects app links to the Flutter build under `/app/`.

**Trade-offs**
Routing rules have to stay in step across both builds.

**Outcome**
Old and new links land in the right place.

---

## 2. Themes from tokens

**Problem**
Hand-picked colours per component make dark mode fragile.

**Engineering approach**
Both themes are defined as CSS tokens.

**Trade-offs**
Components must use tokens rather than raw values.

**Outcome**
Themes stay consistent.

---

## 3. A light static build

**Problem**
A landing page should not need a server.

**Engineering approach**
The site is a static Vite build on Firebase Hosting.

**Trade-offs**
Anything dynamic belongs in the app.

**Outcome**
Simple hosting and fast loads.

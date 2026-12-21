# Classified Ads — React & TypeScript

A component-based classified-ad frontend that separates listing presentation, ad creation and API requests.

**Scope:** Frontend implementation / learning project.

## Features

- Fetch and display advertisements.
- Create advertisements via a form.
- Separate listing-card and creation-form components.
- Typed API contracts and asynchronous UI updates.

## Tech stack

React, TypeScript, Vite, CSS, Fetch API.

## Repository structure

- `src/App.tsx` — application state and data loading
- `src/AdCard.tsx` — listing display
- `src/AdForm.tsx` — listing creation
- `src/api.ts` — typed HTTP requests

## Getting started

```bash
npm ci
npm run dev
```

Use `npm run build` to produce the production bundle.

The repository contains a client only; it depends on the configured external ads API.

## Project status

This overview describes the repository as it exists in source control. A successful build, deployment and production readiness have not been independently verified.

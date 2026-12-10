# css-styling

A small React login form used to practice different ways of styling React components.

## Why this idea

I wanted to compare React styling approaches side by side on the same small UI — Tailwind utility classes, CSS Modules, and conditional inline/class styling for validation states — instead of committing to one approach without having tried the others.

## How it works

- **Stack**: React, Vite, Tailwind CSS, CSS Modules.
- **`Header`**: styled with Tailwind utility classes, with `Header.module.css` present alongside it as a CSS Modules comparison.
- **`AuthInputs`**: an email/password login form with local state for both fields and a `submitted` flag. On submit, it validates the email (must include `@`) and password (minimum length) and flags invalid fields — `Input` and `Label` apply a conditional class (and, commented out, conditional inline style) to show the invalid state.
- **`Button`** / **`Input`** / **`Label`**: small reusable presentational components.

## Running it

```bash
npm install
npm run dev
```

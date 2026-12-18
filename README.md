# Responsive Website UI — Tailwind CSS

A responsive landing-page UI built with HTML, Tailwind CSS and vanilla JavaScript, recreating a modern SaaS-style marketing page (ToDesktop-style layout).

## Features

- Fixed navbar with desktop menu and a mobile navigation dialog
- Responsive layout that adapts from mobile to large screens
- Scroll-triggered horizontal animations using `IntersectionObserver`
- Font Awesome icons and image assets included in the repo

## Tech stack

- HTML5
- Tailwind CSS (source in `src/input.css`, compiled output in `src/output.css`)
- Vanilla JavaScript (`script.js`)

## Run locally

Open `index.html` in a browser, or serve the folder with any static server:

```bash
npx serve .
```

## Project structure

```text
index.html      Page markup
script.js       Mobile menu + scroll animations
src/input.css   Tailwind source
src/output.css  Compiled Tailwind output
assets/         Images and icons
```

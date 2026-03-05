# TechNova Internal Knowledge Portal

This package contains the full deliverables for **Assignment 1**.

## Folder Structure
```
TechNova-Portal-Deliverables/
├── index.html
├── styles.css
├── README.md
├── images/
│   ├── company-logo.png
│   ├── company-building.jpg
│   ├── member1.jpg
│   ├── member2.jpg
│   ├── member3.jpg
│   └── video-poster.jpg
└── media/
    ├── intro-audio.wav
    └── intro-video.vtt
```

## Summary of Structure
- Semantic layout using `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, and `<footer>`.
- In-page anchor navigation to: **Introduction**, **Resources**, **Team**, **Multimedia**, **Newsletter**.
- Sticky top navigation and smooth scrolling.

## Features & Design Choices
- **CSS only (no inline styles)** with custom properties (variables) for theming.
- **Responsive**: mobile-first with media queries for <600px, 600–1024px, and >1024px.
- **Resources table**: zebra styling, hover emphasis, spacious cells.
- **Team section**: Flexbox card layout using `<figure>`/`<figcaption>`.
- **Multimedia**: HTML5 `<video>` with poster + captions (`.vtt`) and local audio sample.
- **Newsletter form**: HTML5 validation (`email`, `required`), labels, and helper text.

## Accessibility Features
- Proper heading hierarchy and landmark roles.
- **Skip link** for keyboard users.
- Accessible labels and `aria-describedby` for the form.
- Visible focus outlines, sufficient color contrast, meaningful alt text.

## How to Run
Open `index.html` in any modern browser. You may replace the images in `/images` and audio/video assets in `/media` with real company files.

## Responsiveness Testing (optional)
Include screenshots for:
- 375×667 (mobile)
- 768×1024 (tablet)
- 1280×800 (desktop)


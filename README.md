# Frontend Mentor - Product preview card component solution

This is a solution to the [Product preview card component challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/product-preview-card-component-GO7UmttRfa). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [Useful resources](#useful-resources)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)

## Overview

### The challenge

Users should be able to:

- View the optimal layout depending on their device's screen size
- See hover and focus states for interactive elements

### Screenshot

![Solution screenshot](./screenshot.jpg)

### Links

- Solution URL: [GitHub Repository](https://github.com/KongpobT/product-preview-card-component-main)
- Live Site URL: [GitHub Pages](https://kongpobt.github.io/product-preview-card-component-main/)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- Mobile-first workflow (`@media (min-width: 48rem)`)
- Responsive images (`<picture>` and `object-fit: cover`)
- Google Fonts ([Montserrat](https://fonts.google.com/specimen/Montserrat) & [Fraunces](https://fonts.google.com/specimen/Fraunces))

### What I learned

In this project, I focused on building a cleaner, more reliable responsive card layout and strengthening my CSS fundamentals. Key takeaways included:

- Understanding how `box-sizing: border-box` keeps `padding` and `border` inside declared widths, and why CSS resets include `*::before` and `*::after` alongside `*`.
- Using `display: block` on images to remove default inline spacing, and pairing `width: 100%` / `height: 100%` with `object-fit: cover` directly on `<img>` (instead of `<picture>`) so the photo fills its container without distorting.
- Keeping a fixed image height (`21.375rem` / `342px`) on mobile while switching `.card` to a 50/50 Flexbox row on desktop using `flex: 1` and `min-width: 0` on direct children (`.card picture` and `.card .content`).
- Using `overflow: hidden` on `.card` so sharp image corners clip cleanly to the card's `border-radius`.
- Adding accessible button feedback with `:hover`, `:focus-visible`, `cursor: pointer`, and `transition`.

```css
.card {
  width: 100%;
  max-width: 21.875rem;
  border-radius: var(--space-8px);
  overflow: hidden;
  background-color: hsl(0, 0%, 100%);
}

picture img {
  display: block;
  width: 100%;
  height: 100%;
  object-fit: cover;
}

@media (min-width: 48rem) {
  .card {
    display: flex;
    flex-direction: row;
    max-width: 37.5rem;
  }

  .card picture,
  .card .content {
    flex: 1;
    min-width: 0;
  }

  .card picture {
    height: auto;
  }
}
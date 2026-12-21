# Frontend Mentor - Blog preview card solution

This is my solution to the [Blog preview card challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/blog-preview-card-ckPaj01IcS).

The goal of this project was to build a responsive blog preview card as closely as possible to the provided design, including interactive hover and focus states.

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
- [Author](#author)
- [Acknowledgments](#acknowledgments)

## Overview

### The challenge

Users should be able to:

- View the blog preview card on different screen sizes.
- See hover and focus states for interactive elements.
- Navigate to the article link using the keyboard.

### Screenshot

![](./screenshot.png)

### Links

- Solution URL: [Frontend Mentor Solution](https://github.com/rodrigobarr0s/blog-preview-card/)
- Live Site URL: [View Live Site](https://rodrigobarr0s.github.io/blog-preview-card/)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties (variables)
- Flexbox
- CSS transitions
- CSS pseudo-classes (`:hover`, `:focus`)
- CSS relational selector (`:has()`)
- Responsive design
- Local fonts using `@font-face`

### What I learned

During this project, I improved my understanding of semantic HTML, CSS organization, Flexbox, and accessibility.

One of the things I learned was how to use the `:has()` selector to apply styles to a parent element based on the state of its child element.

For example, I used it to increase the card's shadow when the article link receives keyboard focus:

```css
.card:has(.article-link:focus-visible) {
  box-shadow: 16px 16px var(--gray950);
}
```

I also practiced combining hover and focus states to provide visual feedback for different interaction methods:

```css
.card:hover .article-link {
  color: var(--yellow);
}

.article-link:focus-visible {
  color: var(--yellow);
  outline: 2px solid var(--gray500);
  outline-offset: 5px;
}
```

Another important learning experience was using CSS custom properties to organize colors and fonts, making the stylesheet easier to maintain.

One of the challenges I faced was implementing the card's hover and keyboard focus effects while keeping only the article title interactive. I wanted the entire card to respond visually when hovered, but only the title should be clickable. I solved this using the `:hover`, `:focus`, and `:has()` selectors without needing JavaScript.

I also learned how to create responsive layouts using Flexbox and the `min()` function, allowing the card to adapt to different viewport widths without relying on media queries.

### Continued development

In future projects, I want to continue improving my skills in:

- CSS Grid and more advanced Flexbox layouts.
- Responsive design techniques.
- Web accessibility and keyboard navigation.
- CSS selectors and pseudo-classes.
- Writing cleaner and more maintainable CSS.

### Useful resources

- [Frontend Mentor](https://www.frontendmentor.io/) - A great platform for practicing frontend development.
- [MDN - CSS :has()](https://developer.mozilla.org/en-US/docs/Web/CSS/:has) - Helped me understand how to select parent elements based on their children.
- [Google Fonts - Figtree](https://fonts.google.com/specimen/Figtree) - The font used in this project.

## Author

- Frontend Mentor - [@rodrigobarr0s](https://www.frontendmentor.io/profile/rodrigobarr0s)

## Acknowledgments

Thanks to Frontend Mentor for providing this challenge and the opportunity to practice frontend development.

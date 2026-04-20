# Frontend Mentor - Recipe page solution

This is a solution to the [Recipe page challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/recipe-page-KiTsR8QQKm). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
- [Author](#author)

## Overview

### The challenge

The challenge was to build a recipe page that is responsive and meets the design requirements for both mobile and desktop views. Key focus areas included:

- Correct image handling (full-bleed on mobile).
- Semantic structure for accessibility.
- Accurate typography and color schemes.

### Screenshot

![](./assets/images/desktop-preview.png)

### Links

- Solution URL: [GitHub Repository](https://github.com/jabssdev/recipe-page-vanilla)
- Live Site URL: [GitHub Pages](https://jabssdev.github.io/recipe-page-vanilla/)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties (Variables)
- Flexbox & CSS Grid
- Mobile-first workflow
- **REM Scaling**: Using the `62.5%` font-size technique for accurate sizing.

### What I learned

One of the biggest takeaways from this project was the importance of a clean HTML structure to simplify CSS. Instead of applying padding to every element, wrapping the content in a single container allowed for a much more maintainable codebase.

The use of `62.5%` on the `html` element was a game changer for translating design pixel values to REMs easily (1.6rem = 16px):

```css
html {
	font-size: 62.5%; /* 1rem = 10px */
}
```

In terms of **accessibility**, I learned how to use `caption` with a `.sr-only` class to provide context for screen readers in tables without affecting the visual design:

```html
<table class="nutrition-table">
	<caption class="sr-only">
		Nutritional breakdown per serving
	</caption>
	<tbody>
		<!-- rows -->
	</tbody>
</table>
```

## Author

- Frontend Mentor - [@jabssdev](https://www.frontendmentor.io/profile/jabssdev)
- GitHub - [JabssDev](https://github.com/jabssdev)

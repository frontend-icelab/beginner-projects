# Frontend Mentor - Blog preview card solution

This is a solution to the [Blog preview card challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/blog-preview-card-ckPaj01IcS).

## Table of contents

- [Overview](#overview)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)

## Overview

This project is a Blog preview card with a hover state on the heading.

### Screenshot

![Screenshot of the Blog preview card](./assets/images/screenshot.png)

### Links

- Solution URL: [https://github.com/frontend-icelab/beginner-projects/tree/main/Newbie/blog-preview-card-main](https://github.com/frontend-icelab/beginner-projects/tree/main/Newbie/blog-preview-card-main)
- Live Site URL: [https://frontend-icelab.github.io/beginner-projects/Newbie/blog-preview-card-main/](https://frontend-icelab.github.io/beginner-projects/Newbie/blog-preview-card-main/)

## My process

### Built with

- Semantic HTML5 markup
- CSS Box Model
- CSS Flexbox
- Mobile-first approach
- Keyboard and screen reader accessibility (`:focus-visible`, descriptive alt text)

### What I learned

I learned to apply fixed width and height to images, like profile pictures and applying outline
to interactive elements for keyboard accessibility.

Fixed width and height:

```css
.footer-image {
  width: 2rem;
  height: 2rem;
}
```

Outline to the heading:

```css
.header-heading a:focus-visible {
  outline: 2px solid var(--MAIN-BG);
  outline-offset: 4px;
  border-radius: 4px;
}
```

### Continued development

For future development, I would like to learn more about links accessibility and
transition properties.

### AI Collaboration

I used Gemini to verify the code beforehand, also helped me with some structural changes,
like accessibility to links and HTML structuring.

## Author

- Frontend Mentor - [@frontend-icelab](https://www.frontendmentor.io/profile/frontend-icelab)

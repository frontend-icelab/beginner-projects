# Frontend Mentor - Product preview card component solution

This is a solution to the [Product preview card component challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/product-preview-card-component-GO7UmttRfa).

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

This project is a product preview card with its own mobile and desktop layout.

### Screenshot

Mobile layout:

![Screenshot of the mobile layout](./images/screenshot-mobile.png)

Desktop layout:

![Screenshot of the desktop layout](./images/screenshot-desktop.png)


### Links

- Solution URL: [https://github.com/frontend-icelab/beginner-projects/tree/main/Newbie/product-preview-card-component-main](https://github.com/frontend-icelab/beginner-projects/tree/main/Newbie/product-preview-card-component-main)
- Live Site URL: [https://frontend-icelab.github.io/beginner-projects/Newbie/product-preview-card-component-main/](https://frontend-icelab.github.io/beginner-projects/Newbie/product-preview-card-component-main/)

## My process

### Built with

- Semantic HTML5 markup
- CSS Flexbox
- CSS Grid
- Mobile-first approach

### What I learned

I learned to apply responsive grid-template-columns property and dynamic viewport height on body.

Responsive grid-template-columns property:

```css
.article {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    max-width: 45rem;
}
```

Dynamic viewport height on body:

```css
body {
    min-height: 100dvh;
    display: flex;
    justify-content: center;
    align-items: center;
    background-color: hsl(30, 38%, 92%);
    font-family: "Montserrat", sans-serif;
}
```

### Continued development

In the future, I would like to learn more about grid-template-columns properties and ARIA tags like aria-labelledby for a section HTML tag.

### AI Collaboration

Gemini helped me to polish the design for final-minute checks, and fix minor issues in the code such as button resizing.

## Author

- Frontend Mentor - [@frontend-icelab](https://www.frontendmentor.io/profile/frontend-icelab)


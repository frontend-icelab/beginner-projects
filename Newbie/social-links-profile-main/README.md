# Frontend Mentor - Social links profile solution

This is a solution to the [Social links profile challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/social-links-profile-UG32l9m6dQ). 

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

This project is a social links profile with a hover state on each of the links.

### Screenshot

![Screenshot of the social links profile](./assets/images/screenshot.png)

### Links

- Solution URL: [https://github.com/frontend-icelab/beginner-projects/tree/main/Newbie/social-links-profile-main](https://github.com/frontend-icelab/beginner-projects/tree/main/Newbie/social-links-profile-main)
- Live Site URL: [https://frontend-icelab.github.io/beginner-projects/Newbie/social-links-profile-main/](https://frontend-icelab.github.io/beginner-projects/Newbie/social-links-profile-main/)

## My process

### Built with

- Semantic HTML5 markup
- CSS Flexbox
- CSS Box Model
- Links accessibility(`:focus-visible`, outline attribute)

### What I learned

I learned to apply responsive width to my card and aria-labelledby attribute to my section html tag.

Responsive width:

```css
main {
    background-color: hsl(0, 0%, 12%);
    padding: 1.5rem;
    width: min(100% - 3rem, 24rem);
    border-radius: 10px;
}
```

aria-labelledby attribute

```html
<section class="social-links-card" aria-labelledby="profile-name">
      <img class="section-picture" src="assets/images/avatar-jessica.jpeg" alt="" width="176" height="176">
      <h1 id="profile-name" class="section-heading">Jessica Randall</h1>
...
</section>
```

### Continued development

For future projects, I would like to apply more arialabelledby attributes to my section HTML tags and use responsive instead of fixed width for my cards, like min() function.

### AI Collaboration

Gemini assisted in polishing the code, provided links in li tags and pointed out some minor issues, like
ARIA tags accessibility.

## Author

- Frontend Mentor - [@frontend-icelab](https://www.frontendmentor.io/profile/frontend-icelab)


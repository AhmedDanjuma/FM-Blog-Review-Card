# Frontend Mentor - Blog preview card solution

This is a solution to the [Blog preview card challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/blog-preview-card-ckPaj01IcS). Frontend Mentor challenges help you improve your coding skills by building realistic projects. 

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)


## Overview

### The challenge

Users should be able to:

- See hover and focus states for all interactive elements on the page

### Screenshot

![Blog Preview Card Screenshot](./design/Frontend-Mentor-Blog-Preview-Screenshot.png)

### Links

- Solution URL: [https://github.com/AhmedDanjuma/FM-Blog-Review-Card.git]
- Live Site URL: [https://fm-blog-review-card.vercel.app/]

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- CSS Grid
- Mobile-first workflow

### What I learned

- Hover effect
- Box shadow effect
- Transform and Transition CSS properties
- Using <span> in HTML for inline text
- Relative units (rem, em, %)
- clamp() CSS function, for responsive sizing rather than using media queries


```css
.proud-of-this-css {
  font-size: clamp(1.2rem, 4vw, 1.5rem);
}

.container:hover {
    transform: translate(-5px, -5px);
}

.title:hover {
    color: var(--yellow);
    cursor: pointer;
}
```


### AI Collaboration

I used Github Copilot for learning purposes

## Author

- Frontend Mentor - [AhmedDanjuma](https://www.frontendmentor.io/profile/AhmedDanjuma)
- Twitter - [AceBandura](https://x.com/AceBandura)
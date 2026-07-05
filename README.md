# Frontend Mentor - Social links profile solution

This is a solution to the [Social links profile challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/social-links-profile-UG32l9m6dQ). 
## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
- [Author](#author)



## Overview

### The challenge

Users should be able to:

- See hover and focus states for all interactive elements on the page

### Screenshot

![](./assets/images/Screenshot 2026-07-05 134150.png)


### Links

- Solution URL: [https://github.com/benkherouf1maria-cyber/social-links](https://github.com/benkherouf1maria-cyber/social-links)
- Live Site URL: [https://benkherouf1maria-cyber.github.io/Blog-preview-card/](https://benkherouf1maria-cyber.github.io/social-links/)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- CSS Grid



### What I learned

- i learned using css grid instead of flexbox to put elements in the middle 
```css
.social{
    
    display: grid;
    place-content: center; 
    background-color: var(--lightGrey);
    border-radius: 0.4rem;
    color: var(--white);
    font-weight: 600;
    font-size:clamp(0.4rem,2vw,0.7rem);
    width: 100%;
    height: 2rem;
    text-align: center;
    margin:0rem;
   
}

```
- i learned using css custom properties

```css

:root{
    --lightGrey: hsl(0, 0%, 20%);
    --midGrey: hsl(0, 0%, 12%);
    --darkGrey: hsl(0, 0%, 8%);
    --white: hsl(0, 0%, 100%);
    --green: hsl(75, 94%, 57%);
}

```


### Continued development

i wanna write shorter code tbh 


## Author

- Website - [Add your name here](https://www.your-site.com)
- Frontend Mentor - [@yourusername](https://www.frontendmentor.io/profile/yourusername)



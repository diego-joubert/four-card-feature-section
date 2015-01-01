# Frontend Mentor - Four card feature section solution

This is my solution to the [Four card feature section challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/four-card-feature-section-weK1eFYK). \

## Table of contents

- [Overview](#overview)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
- [Author](#author)

## Overview

### Screenshot

![Screenshot of my solution](./screenshot.png)

### Links

- Solution URL: [GitHub Repository](https://github.com/diego-joubert/four-card-feature-section)
- Live Site URL: [GitHub Pages Live URL](https://diego-joubert.github.io/four-card-feature-section)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- CSS Grid
- Mobile-first workflow

### What I learned

While doing this challenge I learned how to use CSS Grid to structure the layout of my solution. I created three columns and used `grid-template-columns` to arrange them. 

`index.html`
```html
<section class="card-container">
    <div class="column left">...</div>
    <div class="column mid">...</div>
    <div class="column right">...</div>
</section>
```

`styles/main.css`
```css
.card_container {
    display: grid;
    grid-template-columns: 1fr 400px 1fr;
}
```

## Author

- GitHub - [diego-joubert](https://github.com/diego-joubert)
- Frontend Mentor - [@diego_joubert](https://www.frontendmentor.io/profile/diego_joubert)

# Frontend Mentor - Grid landing page solution

This is my solution to the [Grid landing page challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/grid-landing-page).

## Overview

### The challenge

Users should be able to:

- View the optimal layout for the page depending on their device's screen size
- See hover and focus states for all interactive elements on the page
- Open and close the navigation menu at any screen size

### Screenshot

![Desktop view of the Grid landing page](./screenshot.jpg)

### Links

- Repository: [github.com/bxsssel/grid-landing-page](https://github.com/bxsssel/grid-landing-page)
- Live site: [bxsssel.github.io/grid-landing-page](https://bxsssel.github.io/grid-landing-page/)

## My process

### Built with

- Semantic HTML5
- CSS custom properties
- Flexbox
- CSS Grid
- Mobile-first workflow
- A little vanilla JavaScript for the menu

### What I learned

- Choosing tags by meaning: `header`, `main`, `nav` and `footer`, links for going somewhere and buttons for doing something.
- Lining up the header with Flexbox.
- Starting with the mobile layout, then using a media query to build the 2x2 grid for desktop:

```css
.stats {
    display: grid;
    grid-template-columns: 1fr 1fr;
}
```

### Continued development

I want to get more comfortable with CSS Grid, positioning and writing JavaScript on my own.

## AI Collaboration

I used Claude as a mentor on this project. I wrote the first HTML structure and the early CSS from hints. For the later layout, the menu, the icons and the final cleanup, Claude wrote code that I added to the project.

## Author

- GitHub: [@bxsssel](https://github.com/bxsssel)

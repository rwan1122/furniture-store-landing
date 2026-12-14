Project Link:
https://rwan1122.github.io/furniture-store-landing/

# Furniture Store Landing Page

A furniture store landing page with a working product search, built with Bootstrap 5 and vanilla JavaScript.

**Live:** https://rwan1122.github.io/furniture-store-landing/

## What is on the page

- Navbar with the brand, a search box, a Login button and a collapsible menu on small screens
- Six-slide carousel at the top
- Products section with six chairs: photo, name and price in EGP
- Footer with links, contact icon and social icons

## The search

- Typing a name and pressing Enter, or clicking the search button, filters the product list and shows the matches in a panel under the search box
- The match is case-insensitive and partial, so "wooden" finds every wooden chair
- An empty search does nothing
- Clicking anywhere outside the search box closes the results panel
- The products are kept in a small array in `js/script.js`, so the page has no back end

## Built with

- HTML5, Bootstrap 5 (CSS and JS bundle) for the grid, navbar and carousel
- Vanilla JavaScript for the search
- A custom `css/style.css` on top of Bootstrap
- Font Awesome for the icons, Google Fonts: Anta and Montserrat

## Run locally

Open `index.html` in a browser, or use the Live Server extension in VS Code.

## What I practiced

- Reading input, filtering an array and building DOM nodes from the result
- Closing a dropdown when the user clicks outside it
- Working inside Bootstrap's components without breaking them

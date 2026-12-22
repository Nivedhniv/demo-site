# Reddit UI Clone

A simple Reddit-style home page built with HTML, CSS and vanilla JavaScript. This is a practice project and is not affiliated with Reddit.

## Features

- Sticky top bar with an "Ask anything" box (visual only)
- Sidebar with Home, Popular, News, Explore and Communities (visual only)
- Scrollable feed with five image posts
- Like / unlike button with a counter
- Light and dark mode, remembered using `localStorage`

## Project Structure

```
.
├── index.html
├── assets/    # icons and logo image
└── images/    # post images
```

## How to Run

The file paths start with `/`, so run a local server from the project folder:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000 in your browser.

## Limitations

- Likes reset when the page is refreshed
- Comment, Repost and Share buttons don't do anything yet
- No backend; posts are hardcoded
- Not yet optimised for mobile screens

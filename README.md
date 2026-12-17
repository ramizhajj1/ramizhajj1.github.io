# Ramiz Hajj · Portfolio

My personal portfolio site: **[ramizhajj1.github.io](https://ramizhajj1.github.io)**

Software and data engineer at Northrop Grumman, M.S. Data Science student at UCLA, B.S. Computer Science from UC San Diego.

## What's on it

- **Experience:** my roles at Northrop Grumman and the Salk Institute
- **Projects:** each one in a small animated "app window"
  - A flight data pipeline you scroll through, from raw binary bytes to a queryable database
  - [FluidTrade](https://github.com/ramizhajj1/FluidTrade), shown as a live market data stream
  - [LeetCoach](https://github.com/ramizhajj1/leetcoach) and more
- **Skills** and **contact** links

## How it's built

One static `index.html` with plain HTML, CSS and JavaScript. No framework, no build step and no dependencies.

- Scroll animations are tied directly to the scroll position
- Project visuals are inline SVG and `<canvas>`
- It works on phones, and respects the "reduce motion" accessibility setting
- Hosted for free on GitHub Pages

## Run it locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deploy

Pushing to `main` publishes the site automatically through GitHub Pages.

# The Big Bang: a story in 3D

An interactive, scroll-driven 3D journey from the Big Bang to the Milky Way and our Solar System.
Plain HTML, CSS and JavaScript with [three.js](https://threejs.org) (r128). No build step.

## Features
- Ten cosmic chapters, then the Milky Way and the Solar System
- Procedurally generated planets, Moon, Sun and galaxies (no image files)
- Drag to rotate, click a planet to fly to it, speed slider for the orbits
- Works on desktop and phones

## Controls
| Action | Result |
| --- | --- |
| Scroll | Move through the chapters |
| Drag | Rotate the scene (on touch, drag sideways) |
| Click a planet, the Sun or its label | Fly to it and open its info card |
| Left / right arrow keys | Switch bodies while focused |
| Esc | Return to the Solar System |
| "You are here" in the galaxy | Zoom to the Solar System |

## Project structure
```
index.html        the whole site (HTML, CSS, JS)
vendor/           three.min.js (r128, MIT licence)
vercel.json       headers and caching for Vercel
```

## Run locally
Open `index.html` in a browser, or serve the folder:
```
npx serve .
```

## Deploy to GitHub and Vercel
1. Create an empty repository on GitHub (no README, no .gitignore).
2. In this folder run:
   ```
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<your-repo>.git
   git push -u origin main
   ```
3. Go to https://vercel.com/new, import the repository, keep the **Other** framework preset,
   leave Build Command and Output Directory empty, and click **Deploy**.

Every later `git push` redeploys automatically. Or deploy straight from the folder with `npx vercel --prod`.

## Credits
three.js is MIT licensed (see the header of `vendor/three.min.js`). The Instrument Serif and Inter Tight fonts load from Google Fonts.
Planet sizes and distances are compressed for visibility, and the facts are rounded.

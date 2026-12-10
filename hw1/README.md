# Parkside

Parkside is a simple, responsive guide to America's national parks. Explore Yellowstone, Yosemite, and Zion, find ideas for enjoying the outdoors, and review a few basics for visiting responsibly.

## Pages

- `index.html` — Home and featured parks
- `parks.html` — Park highlights
- `things-to-do.html` — Hiking, wildlife watching, and scenic viewpoints
- `about.html` — Parkside and responsible park visits

## View the site

Open `index.html` in a browser. The compiled stylesheet is included at `css/main.css`, so you can view the site without installing anything.

The pages use Google Fonts and Unsplash images loaded remotely, so an internet connection is needed for those assets.

## Edit the styles

The Sass source is in `scss/main.scss`. From this folder, install the dependencies and compile the stylesheet:

```sh
npm install
npm run build
```

To recompile automatically while editing:

```sh
npm run watch
```

## Publish

This is a static site. Upload the four HTML pages and the `css` folder to a static web host. Keep `scss` and `package.json` in the project if you want to maintain or rebuild the styles. After publishing, check that the navigation and park links work at the hosted URL.

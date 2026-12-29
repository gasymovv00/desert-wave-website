# Desert Wave website

This is a static website starter for Desert Wave.

## Files
- `index.html` — homepage
- `game.html` — game page placeholder
- `assets/style.css` — design and responsive layout
- `assets/site.js` — small site behavior

## Preview locally
Open `index.html` in a modern browser. An internet connection is needed for the remote desert hero photograph.

## Publish for free with Cloudflare Pages
1. Create a GitHub account and a new repository.
2. Upload the contents of this folder to the repository root.
3. In Cloudflare, open Workers & Pages and create a Pages project connected to that repository.
4. For a plain static site, leave the build command empty and set the output directory to `/` (or `.` if the dashboard requests it).
5. Deploy. Cloudflare will provide a public `*.pages.dev` address.

The `game.html` page is currently a placeholder. The playable game build must be added and tested before the Play page can launch the actual game.

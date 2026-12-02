# Vortex Games

Static HTML/CSS/vanilla JavaScript browser-game portal.

## Files
- `index.html` — app shell
- `style.css` — responsive design
- `script.js` — navigation, search, filters, categories and favourites
- `games/games.js` — original mini-game implementations
- `assets/` — original SVG logo and thumbnails

## Run
Open `index.html` in a modern browser. No build step, backend, Node.js or npm is required.

## Deploy with Cloudflare Pages
1. Upload the contents of this folder to a GitHub repository.
2. In Cloudflare, choose **Workers & Pages → Create → Pages → Connect to Git**.
3. Select the repository, choose **None** as the framework preset, leave the build command blank, and set the build output directory to `/` (or `.` if requested).
4. Deploy.

Favourites are stored in browser localStorage. Fullscreen depends on browser support. Chess/checkers are casual board interaction demos rather than full rule-enforcing engines; Tower Defence is a simplified strategy demo.

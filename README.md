# Michelle Su's Homepage

A 1998-style homepage: HTML tables, `<font>` tags, an image map, flat web-safe GIFs,
and a few lines of CSS1. Best viewed at 800×600.

## Put it on GitHub Pages

1. Create a new public repository on GitHub. Name it `<your-username>.github.io` to get the site at
   `https://<your-username>.github.io`. Any other name works too, and puts the site at
   `https://<your-username>.github.io/<repo-name>/`.
2. Upload everything in this folder to the repository: `index.html`, the `img/` folder and `.nojekyll`.
   Either drag them in with "Add file → Upload files", or use the command line:

   ```
   git init
   git add .
   git commit -m "Welcome to my homepage"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<repo-name>.git
   git push -u origin main
   ```

3. On the repository, go to **Settings → Pages**. Under "Build and deployment", choose
   **Deploy from a branch**, pick `main` and `/ (root)`, and save.
4. Wait a minute or two, then open the URL that Pages shows.

## Editing

- Inside pages live in `index.html` as `<script type="text/html" id="p-...">` blocks.
  Replace the `[TBD]` boxes with your own words.
- Images are in `img/`. Text baked into images (banner, menu, orbs) needs the images redrawn to change.

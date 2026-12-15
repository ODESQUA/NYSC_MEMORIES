# ODESHINA QUADRI NYSC — Cloudflare-ready image dashboard

This package is a static NYSC landing page with an open browser dashboard. It does not include a login, locked screen, private editor, or authenticator setup.

## Fixed in this version

The manually packaged images from the ZIP are now registered in `media-manifest.json`. This is important because Cloudflare Pages serves files but browser JavaScript cannot scan a folder listing automatically. The manifest tells the public page exactly which image files to display.

The current manifest includes the JPG, JPEG, and PNG images in:

- `uploads/kwara-camp/`
- `uploads/ppa/`
- `uploads/local-government-pop/`

## Dashboard features

- Open Dashboard with no authenticator setup.
- Upload multiple **JPG, JPEG, and PNG** images.
- Choose Kwara Camp, PPA, or Local Government & P.O.P.
- Keep uploads in the dashboard or publish them publicly.
- Rename uploaded images, write stories, move uploads between folders, and delete uploads.
- The packaged images appear on the public page after deployment because they are listed in `media-manifest.json`.

## Automatic folder discovery on Cloudflare

You do not need to edit `media-manifest.json` manually when using Cloudflare Pages with GitHub integration. The included `generate-media-manifest.js` script scans the three upload folders during every Cloudflare build and automatically creates the manifest. It detects `.jpg`, `.jpeg`, and `.png` files.

To add a new permanent image, place it in the correct folder in your GitHub repository, commit or save the change, and Cloudflare will rebuild the site. The image will then appear in that folder automatically.

## GitHub Pages setup

1. Extract this ZIP on your computer. Do not upload the ZIP file itself to GitHub.
2. Upload the extracted contents so `index.html` is directly in the repository root, or directly inside the `/docs` folder if you use `/docs` for Pages.
3. Keep `app.js`, `styles.css`, `media-manifest.json`, `assets`, and `uploads` beside `index.html`.
4. In GitHub, open **Settings → Pages**.
5. Select **Deploy from a branch**, choose your branch, select `/ (root)`, and save.
6. Open the GitHub Pages link. The public landing page and Open Dashboard will load.

GitHub Pages does not execute Node.js or a build command. This static ZIP already contains the generated `media-manifest.json`, so the packaged images work without Node.js.

## Cloudflare Pages setup

### Recommended: GitHub-connected deployment

1. Put this package in a GitHub repository.
2. In Cloudflare, open **Workers & Pages → Create application → Pages → Connect to Git**.
3. Select the GitHub repository and production branch.
4. Set the build command to `npm run build`.
5. Set the build output directory to `.`.
6. Deploy the site.

After that, add an image to `uploads/kwara-camp`, `uploads/ppa`, or `uploads/local-government-pop` in GitHub and push/save the change. Cloudflare runs the build script and discovers it automatically.

### Direct ZIP upload limitation

If you use **Drag and drop** in Cloudflare, the build script does not run after you manually add files. For automatic discovery, use the GitHub-connected deployment above. A static website cannot list a Cloudflare Pages folder at runtime.

## Storage limitation

Dashboard uploads made after deployment are saved in the current browser using IndexedDB. They do not create files inside Cloudflare or GitHub and do not automatically sync between your phone, laptop, tablet, or another browser. Images manually placed in the ZIP and listed in `media-manifest.json` are deployed as public static files.

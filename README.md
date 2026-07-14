# Field Journal 🗺️

A travel photography journal — originally built for CSET 3250 (JavaScript), now upgraded with a self-service admin panel for publishing new photos.

**Live site:** `https://<your-username>.github.io/<repo-name>/`

## Features

- Photo gallery with slideshow, thumbnails, keyboard navigation, and fullscreen modal
- Gallery content is data-driven: photos load from `images/gallery.json`
- **Admin panel** (`admin.html`) — sign in with a GitHub token to upload or delete photos directly from the browser. No separate server needed: the GitHub repo *is* the backend. Uploads are committed via the GitHub Contents API and GitHub Pages redeploys automatically.
- Images are auto-resized and compressed in the browser before upload (max 1920px, JPEG)

## Deploying to GitHub Pages

1. Create a new **public** repository on GitHub (e.g. `field-journal`).
2. Push this folder's contents to the `main` branch:
   ```bash
   cd field-journal
   git init
   git add .
   git commit -m "Initial commit: Field Journal travel site"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<repo-name>.git
   git push -u origin main
   ```
3. On GitHub: **Settings → Pages → Source: Deploy from a branch → Branch: `main` / `(root)` → Save**.
4. Wait ~1 minute. Your site is live at `https://<your-username>.github.io/<repo-name>/`.

## Setting up the admin panel

The admin panel authenticates with a **fine-grained GitHub personal access token**. GitHub verifies the token on every request, so only you (the token holder) can upload — there is no password stored in the site's code.

1. Go to **GitHub → Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**.
2. Configure it:
   - **Repository access:** Only select repositories → choose this repo
   - **Permissions:** Contents → **Read and write** (nothing else)
   - **Expiration:** your choice (you can regenerate anytime)
3. Open `https://<your-username>.github.io/<repo-name>/admin.html`.
4. Paste the token, confirm the owner/repo fields (they auto-fill from the URL), and sign in.
5. Upload a photo with a caption and location → it's committed to the repo → the gallery updates after Pages redeploys (~30–60 seconds).

### Security notes

- Never commit the token to the repo or share it.
- "Remember token on this device" stores it in your browser's localStorage — only use that on your personal computer.
- If a token ever leaks, revoke it in GitHub settings; the old token immediately stops working.
- The admin page being publicly visible is fine: without a valid token, GitHub's API rejects every write.

## Project structure

```
├── index.html        # Home + featured destinations
├── gallery.html      # Slideshow gallery (loads images/gallery.json)
├── explore.html      # Interactive explore page
├── charts.html       # Charts page
├── contact.html      # Contact form
├── admin.html        # Photo upload/management panel
├── style.css         # Shared styles
└── images/
    ├── gallery.json  # Photo manifest (src, caption, location)
    └── *.jpg         # Web-optimized photos
```

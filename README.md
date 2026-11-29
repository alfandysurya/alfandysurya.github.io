# Alfandy Surya portfolio: deploy bundle

A plain static site. There's no build step and nothing to install. Upload the files in this folder as they are.

| File | What it is |
|---|---|
| `index.html` | The whole portfolio. Styles, scripts, photo and logos are inside it. |
| `Alfandy-Surya-CV.pdf` | The file the "Download CV" button links to. |
| `favicon.svg`, `favicon-32.png`, `apple-touch-icon.png` | Browser tab and home-screen icons ("AS" in navy). |
| `og-image.png` | Preview image shown when the link is shared on LinkedIn, WhatsApp, Slack and similar apps. |
| `404.html` | Page shown for a wrong address. |
| `robots.txt`, `.nojekyll` | Let search engines index the site. Stop GitHub Pages from processing the files. |

## Option A: GitHub Pages (recommended, free)

1. On GitHub, create a **public** repository named exactly `alfandysurya.github.io`.
2. In that repository, click **Add file → Upload files**. Drag in every file from this folder and click **Commit changes**.
3. Go to **Settings → Pages**. Under **Build and deployment**, pick **Deploy from a branch**, branch `main`, folder `/ (root)`, then **Save**.
4. After a minute or two, the site is live at `https://alfandysurya.github.io`.

## Option B: Netlify Drop (fastest, free)

1. Open https://app.netlify.com/drop and sign in.
2. Drag this whole folder onto the page. You'll get a live link straight away. You can rename it under **Site configuration → Change site name**.

## After it's live

- The share preview already points at https://alfandysurya.github.io. If you move to another address, ask Claude to update it.
- To use your own domain (for example `alfandysurya.com`), add it under GitHub **Settings → Pages → Custom domain**, or under Netlify **Domain management**.

## Good to know

- The page shows your email address publicly, in the intro and in Business inquiries. Your phone number isn't on the page or in the CV.
- To update the site later, change the claude.ai version first. Then ask Claude to rebuild this bundle and upload the new files over the old ones.

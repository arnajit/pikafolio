# Pritika Shalya — portfolio

A one-page singer portfolio with a loading screen, smooth scrolling (Lenis) and scroll animations (GSAP). Plain HTML: no build step needed.

## Files

```
index.html                      the whole site (styles + scripts inside)
images/
  hero-red-spotlight.jpg        big opening photo
  gallery-01-live-crowd.jpg     photo reel, 1st card
  gallery-02-studio-mic.jpg     photo reel, 2nd card
  gallery-03-monsoon-tour.jpg   photo reel, 3rd card
  gallery-04-backstage-mirror.jpg
  gallery-05-unplugged.jpg
  gallery-06-first-single.jpg
  cover-01-midnight-raag.jpg    track covers (shown on the spinning record)
  cover-02-salt-and-rain.jpg
  cover-03-slow-burn.jpg
  cover-04-paper-moon.jpg
```

## Swapping in real photos

Easiest: replace each file in `images/` with your photo, using the **same file name**.

- Hero: portrait works best (about 3:4)
- Gallery: portrait, 4:5 (e.g. 1200 × 1500)
- Covers: square (e.g. 800 × 800)
- Keep names lowercase with hyphens, no spaces. GitHub and Cloudflare are case-sensitive, so `Photo.JPG` ≠ `photo.jpg`.

To use different names, edit the `photos` and `tracks` lists near the bottom of `index.html` (the `img:` values), plus the `src` of the hero image.

## Put it on GitHub

1. Create a new repository on GitHub (e.g. `pritika-portfolio`).
2. Click **Add file → Upload files**, drag in `index.html`, `README.md` and the whole `images` folder, then **Commit changes**.

## Host it on Cloudflare Pages

1. Cloudflare dashboard → **Workers & Pages** → **Create** → **Pages** → **Connect to Git**.
2. Pick the repository.
3. Build settings: Framework preset **None**, Build command **(leave empty)**, Build output directory **`/`**.
4. **Save and Deploy**. You get a `*.pages.dev` link; add your own domain under **Custom domains**.

Every new commit to GitHub redeploys the site automatically.

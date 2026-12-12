# Pritika Shalya — portfolio

A one-page singer portfolio with a loading screen, smooth scrolling (Lenis) and scroll animations (GSAP). Plain HTML: no build step needed.

## Files

```
index.html                      the whole site (styles + scripts inside)
images/
  hero-pink-spotlight.jpg       big opening photo (also in the loader and the phone)
  gallery-01-live-crowd.jpg     photo reel, 1st card
  gallery-02-studio-mic.jpg     photo reel, 2nd card
  gallery-03-monsoon-tour.jpg   photo reel, 3rd card
  gallery-04-backstage-mirror.jpg
  gallery-05-unplugged.jpg
  gallery-06-first-single.jpg
  cover-01-midnight-raag.jpg    square posts in the Instagram section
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

## Instagram section

The phone, floating cards and notifications use the photos in `images/` as sample posts.
- Your handle: search `index.html` for `pritikashalya` and replace every match.
- Captions: edit the `posts` list near the bottom of `index.html`.
- Grid / highlights / floating cards: edit the `grid`, `highlights` and `floats` lists right below it.

To show the real feed later, use an embed service such as Behold, LightWidget or SnapWidget (they give you a snippet), or Instagram's own post embed code. Paste it in place of the phone (the `<div class="phone">…</div>` block).

## Booking form

The "Book me" form works without any setup: when someone submits it, their email app opens with all the details filled in, addressed to `hello@pritikashalya.com`. Change that address in `index.html` (search `BOOK_EMAIL`, and the email in the contact section).

To receive requests straight into your inbox without the visitor's email app:
1. Make a free form at formspree.io (or web3forms.com) and copy its endpoint URL.
2. In `index.html`, set `const FORM_ENDPOINT='https://formspree.io/f/yourcode';`
3. Commit. Cloudflare redeploys and the form now sends directly.

## "Right now" section

The player is a visual preview (no audio). The next-single countdown date is set in `index.html` (search `const drop=new Date(2027,1,14` — months count from 0, so 1 = February). Notifications, the sound rings and captions are sample text you can edit in place.

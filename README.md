# Pritika Shalya — portfolio

A one-page singer portfolio with a loading screen, smooth scrolling (Lenis) and scroll animations (GSAP). Plain HTML, no build step: open `index.html` in a browser and it runs.

---

## Replacing photos: the quick version

1. **Copy your photo into the `images/` folder.**
2. **Open `index.html` and search for `PHOTOS — EDIT EVERYTHING HERE`** (Ctrl + F / Cmd + F).
3. **Change the file name** next to the spot you want to update, then save.
4. Refresh the browser.

Every photo on the site is set in that one block, so you never have to dig through the rest of the code.

> **Even quicker:** drop your photo into `images/` using the **same name** as the file it replaces (e.g. save it as `gallery-01-live-crowd.jpg`). You don't need to touch the code.

---

## The settings, one by one

All of these are at the top of the last `<script>` in `index.html`.

| Setting | What it changes | Best shape / size |
|---|---|---|
| `IMAGE_FOLDER` | Folder the photos live in. Leave as `'images/'`. | — |
| `HERO_PHOTO` | Big round photo behind the name at the top (now `ifb-hero.jpg`) | **Square**, 1800 × 1800, face in the upper third so the name doesn't cover it |
| `HERO_PHOTO_ALT` | Short description of the hero photo (for screen readers and Google) | Text |
| `PROFILE_PHOTO` | Small round profile picture in the Instagram phone | Square, 400 × 400 |
| `ALBUMS` | The "Selected moments" album cards | Portrait 4:5, 1200 × 1500 |
| `INSTA_POSTS` | Posts (photo + caption) in the phone's scrolling feed | Portrait 4:5, 1080 × 1350 |
| `INSTA_GRID` | 3-column photo grid under the phone's profile | Portrait 3:4 or square |
| `INSTA_HIGHLIGHTS` | Round story highlights in the phone | Square |
| `FLOATING_CARDS` | Small cards floating around the phone | Square, 600 × 600 |
| `NOTIFICATION_PHOTO_LIVE` / `_REEL` | Tiny round icons in the two pop-up notifications | Square |

---

## Albums ("Selected moments")

Each album card looks like this in the settings:

```js
{ title: 'Live at Blue Frog', year: '2026', photos: [
    'gallery-01-live-crowd.jpg',     // ← first photo = the cover
    'hero-pink-spotlight.jpg',
    'cover-01-midnight-raag.jpg',
    'gallery-06-first-single.jpg',
]},
```

- **The first photo is the cover.** All the photos slide by inside the card, and clicking the card opens them full screen.
- **Add more photos:** add another line inside `photos: [ ... ]`, like `'my-new-photo.jpg',`. Any number works; the dots on the card update by themselves.
- **Add another album:** copy a whole `{ title: … ]},` block and paste it below the last one.
- **Remove an album:** delete its whole block.
- **Rename one:** change `title` and `year`.
- **Every photo fills the tall (portrait) card.** A wide (landscape) photo gets trimmed at the sides, so tell the card which part to keep with `focus`:

  ```js
  { file: 'ifb-05-with-the-gang.jpg', focus: '12% 50%' },
  ```

  The first number moves the crop left ↔ right (`0%` keeps the left side, `50%` the middle, `100%` the right side). The second moves it top ↕ bottom. A plain `'my-photo.jpg'` keeps the middle.
- **Clicking a card always shows the full, uncropped photos.**
- Optional: `fit: 'whole'` shows a single photo uncropped inside the card, on a soft blurred fill.

On a laptop the row always shows 3 albums plus half of the 4th, so keep **at least 5 albums** for the sideways scroll to feel right.

---

## Rules that prevent most mistakes

- **Keep the quotes and the comma:** `'my-photo.jpg',`
- **Match the name exactly.** Websites care about capitals: `Photo.JPG` and `photo.jpg` are different files.
- **No spaces in file names.** Use hyphens: `live-at-blue-frog.jpg`, not `live at blue frog.jpg`.
- **Use `.jpg` or `.webp`** for photos, and keep each file under about 500 KB so the site loads fast. [squoosh.app](https://squoosh.app) shrinks photos for free.
- **A full web link works too:** `'https://example.com/photo.jpg'`
- **Photo not showing?** You'll see a dark coloured box where it should be. Check the spelling of the file name and that the file is really in `images/`.

---

## Files

```
index.html     the whole site (styles + scripts inside)
README.md      this guide
images/        all photos
  hero-pink-spotlight.jpg          top-of-page photo and phone profile picture
  gallery-01 … gallery-06-*.jpg    sample album photos
  cover-01 … cover-04-*.jpg        sample photos used in albums and the Instagram section
```

These are placeholder photos. You can delete any you're no longer using once nothing in the settings points to them.

---

## Other text you might want to change

- **Instagram handle:** search `index.html` for `pritikashalya` and replace every match.
- **Email:** search for `hello@pritikashalya.com`.
- **Bio and numbers:** search for `id="bio"` and `data-n=`.
- **Big name at the top:** search for `const NAME='SOMI'`.

---

## Put it on GitHub

1. Create a new repository on GitHub (e.g. `pritika-portfolio`).
2. Click **Add file → Upload files**, drag in `index.html`, `README.md` and the whole `images` folder, then **Commit changes**.

To change a photo later: upload the new file into `images/` on GitHub, edit `index.html` there (pencil icon) to point to it, and commit.

## Host it on Cloudflare Pages

1. Cloudflare dashboard → **Workers & Pages** → **Create** → **Pages** → **Connect to Git**.
2. Pick the repository.
3. Build settings: Framework preset **None**, Build command **(leave empty)**, Build output directory **`/`**.
4. **Save and Deploy**. You get a `*.pages.dev` link; add your own domain under **Custom domains**.

Every new commit to GitHub redeploys the site automatically.

# Raneem Zaitoun — Personal Website

Single-page personal site. Plain HTML/CSS/JS, no build step.

## Structure

- `index.html` — page markup
- `css/style.css` — styles (forest green theme: `#2D6A4F` primary, `#1B4332` dark, `#95D5B2` light accent, on black)
- `js/script.js` — mobile nav toggle
- `assets/` — images

## Adding your photo

The hero section expects a photo at `assets/raneem-photo.jpg`. Until that file
exists, the oval frame shows an "RZ" placeholder. To use your real photo:

1. Add your image file to `assets/raneem-photo.jpg` (jpg, png, or webp — just
   update the `src` in `index.html` if the extension differs).
2. Commit and push.

## Running locally

```
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

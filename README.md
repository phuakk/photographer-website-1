# Mara Lindqvist Photography

A one-page static portfolio site for a freelance wedding and portrait photographer. Plain HTML and CSS, no build step.

## Structure

- `index.html` is the whole site.
- `images/` holds the photographs.
- `vercel.json` sets security headers and image caching.

## Deploy on Vercel

1. Import this repository at https://vercel.com/new.
2. Leave the framework preset as **Other**, and leave the build command and output directory empty.
3. Click **Deploy**. Every push to `main` redeploys automatically.

Or from the command line: `npx vercel --prod`.

## Add your own photos

Drop image files into `images/`. In `index.html`, replace a placeholder block such as

```html
<div class="ph" style="background:..."></div>
```

with

```html
<div class="ph"><img src="images/your-photo.jpg" alt="Describe the photo" width="1200" height="1500"></div>
```

Frames are 4:5. Images are cropped to fit, so portrait-oriented photos work best. Use JPEG or WebP around 1600 px on the long edge.

## Edit the text

The name, bio and email address (`hello@maralindqvist.example`) are sample content. Search `index.html` for them and replace.

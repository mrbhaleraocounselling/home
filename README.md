# MR BHALERAO's Medical Counselling Center: Website

Static website (HTML, CSS, JavaScript). No build step needed.

## Structure
```
index.html        page content
css/style.css     all styles
js/main.js        content data, menu, slider, form validation
assets/           logo-mark.png, counsellor.jpg
```

## Publish on GitHub Pages
1. Create a new repository on GitHub (for example `mb-counselling`).
2. Upload all files and folders from this directory to the repository root (`index.html` must be at the top level).
3. Go to **Settings > Pages**, set **Source** to *Deploy from a branch*, choose branch `main` and folder `/ (root)`, then **Save**.
4. After a minute the site is live at `https://<your-username>.github.io/<repo-name>/`.

## Easy edits
- **Phone / WhatsApp number:** top of `js/main.js` (`CFG`).
- **Email, address, map:** `index.html`, in the `#contact` section and the footer.
- **Services, steps, FAQ, courses:** arrays in `js/main.js`.
- **Testimonials:** placeholders in `js/main.js`. Replace with real, approved stories.
- **Request form:** currently validates only. Connect it to Formspree, Google Forms or your own backend to receive submissions.

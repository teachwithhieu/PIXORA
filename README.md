# Star Prize Arcade

A classroom scam-awareness simulation for students (English UI).
Play a catch game, reach 300 points, spin a rigged "lucky wheel", fill in a fake claim form,
then see a debrief with red flags and teacher notes.

**Built-in tricks (for the lesson):** random 3-5 s fake "processing" screens between pages; the claim form rejects the first 2-3 submissions with made-up errors.

**Privacy:** the page is a single static `index.html`. It makes no network requests (apart from
Google Fonts), has no backend, and uses no cookies or browser storage. Form values are never
read, stored or sent; the form is cleared on submit.

## Deploy on GitHub Pages
1. Create a new repository and upload `index.html`, `.nojekyll` and this README to the root.
2. Settings > Pages > Source: "Deploy from a branch" > `main` / `(root)` > Save.
3. After about a minute the game is live at `https://<username>.github.io/<repo>/`.

Intended for educational use only. Do not repurpose the form to collect real personal data.

# Claude certification mock exams

Unofficial, timed practice exams for:

- **CCDV-P** – Claude Certified Developer – Professional (70 questions, 120 min, English)
- **CCAR-F** – Claude Certified Architect – Foundations (60 questions, 120 min, French interface)

Each exam has a timer, question navigation and flags, optional proctoring (full screen, tab-switch detection), a score by domain, and a full review with explanations. Answers are saved only in the browser's local storage.

## Run it

It's a static site with no build step and no dependencies.

- **Locally:** open `index.html` in a browser.
- **GitHub Pages:** in the repository, go to **Settings → Pages**, set **Source** to *Deploy from a branch*, choose `main` and `/ (root)`, then save. After a minute the site is at `https://<your-username>.github.io/<repo-name>/`.

## Structure

```
index.html        launcher page
ccdvp/index.html  CCDV-P mock exam
ccarf/index.html  CCAR-F mock exam
```

The "Generate new questions" buttons only work inside claude.ai and are hidden in this standalone version.

## Disclaimer

Unofficial practice material written from public prep courses and documentation. Not affiliated with or endorsed by Anthropic. Exam details (question counts, weights, passing score) may change; check the official certification pages.

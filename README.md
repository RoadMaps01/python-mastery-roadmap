# Python — Mastery in the Modern AI Era

An interactive, single-page, day-by-day roadmap: **238 days / 34 weeks**, Prerequisites → Beginner → Intermediate → Advanced → Mastery. Built-in progress tracking, a clickable trail map, curated resources per phase, portfolio projects, and checkpoints. No build step, no dependencies — it's one static `index.html` file.

## 🚀 Deploy to GitHub Pages (2 minutes)

**Option A — using the GitHub website (no git required):**

1. Go to [github.com/new](https://github.com/new) and create a new repository (e.g. `python-roadmap`). Public repos get free Pages hosting.
2. Click **Add file → Upload files**, drag in everything from this folder (`index.html`, `.nojekyll`, `LICENSE`, `.gitignore`), and commit.
3. Go to **Settings → Pages**.
4. Under **Build and deployment → Source**, choose **Deploy from a branch**.
5. Under **Branch**, choose `main` and folder `/ (root)`, then **Save**.
6. Wait ~1 minute, then refresh — GitHub shows your live URL at the top of that page:
   `https://<your-username>.github.io/<repo-name>/`

**Option B — using git from your terminal:**

```bash
cd python-mastery-roadmap
git init
git add .
git commit -m "Add interactive Python mastery roadmap"
git branch -M main
git remote add origin https://github.com/<your-username>/<repo-name>.git
git push -u origin main
```

Then follow steps 3–6 above in the repo's **Settings → Pages**.

Once it's live, bookmark it — that's the whole point.

## 🖥️ Preview locally first (optional)

Just open `index.html` directly in a browser, or serve it:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## 📌 How progress tracking works

Checking off a day saves instantly to your browser's `localStorage` — no backend, no account, no server. That means:

- Progress is **per browser, per device**. Checking things off on your laptop won't show up on your phone unless you visit the same URL there and re-check them (or you export/import manually — see below).
- Clearing your browser's site data for this URL will reset progress.
- Nothing is ever sent anywhere. It's 100% client-side.

If you'd rather have progress sync across devices, the easiest path is to keep using it from the same browser profile, or ask an AI coding assistant (Claude Code, etc.) to wire the existing `storageGet`/`storageSet` functions in `index.html` up to a small backend (Supabase, Firebase, or a simple API) — the storage layer is already isolated into two functions specifically so that's a small change.

## ✏️ Customizing the curriculum

All content — phases, weeks, days, resources, projects, checkpoints — lives in one JSON blob near the bottom of `index.html`, inside:

```html
<script id="roadmap-data" type="application/json"> ... </script>
```

Edit that JSON directly (any text editor works), keep `day` numbers sequential, and reload. No build step needed.

## License

MIT — do whatever you'd like with it.

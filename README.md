# Balai Skills Task Dashboard

Task board, calendar and virtual office for the Balai Skills team (Gabby, Daina, Hannah, Laiden, Lucell, Odette).

Everything is in one file, `index.html`. No build step is needed.

## Put it online with GitHub Pages

1. Create a new repository on GitHub (for example `balai-skills-task-dashboard`).
2. Upload `index.html`, `.nojekyll` and this `README.md` (Add file → Upload files → Commit).
3. Go to **Settings → Pages**. Under "Build and deployment" choose **Deploy from a branch**, branch **main**, folder **/ (root)**, then **Save**.
4. After a minute the site is live at `https://<your-username>.github.io/balai-skills-task-dashboard/`.

## Important: where the data is saved

Inside Claude, the dashboard saves tasks, comments, attachments, avatars, offices, clock-ins and live presence to Claude's shared storage, so the whole team sees the same board.

On GitHub Pages that storage doesn't exist. The page still works, but it switches to **this-browser-only** mode:

- Each person's tasks, avatars and clock-ins are saved only in their own browser.
- Teammates won't see each other's changes or who's online.
- File attachments and "Design it" (Claude-powered office decorating) aren't available; decorating falls back to reading colour and decor words from the description.

To make the GitHub version shared like the Claude one, it needs a small online database (for example Firebase or Supabase) connected in place of Claude's storage.

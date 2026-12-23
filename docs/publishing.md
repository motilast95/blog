# Publishing changes

Publishing means **committing** your edits to the local git repository and **pushing** them to GitHub (`origin/main`). GitHub Pages then rebuilds the live site automatically (usually 30–60 seconds). You can check progress in the repo's **Actions** tab on GitHub.

There are several ways to do this — pick whichever feels comfortable.

## Option A: GitHub Desktop (GUI, recommended)

GitHub Desktop is a free GitHub app for Windows with buttons for everything.

1. Open **GitHub Desktop** and sign in with your GitHub account (`motilast95`).
2. **File → Add Local Repository…** and choose `C:\Users\micha\Documents\blog`.
3. Edit or add files in your editor (e.g. Notepad, VS Code, or ask OpenCode).
4. In GitHub Desktop, the **Changes** tab lists modified files and shows the diff.
5. Type a short **Summary** (e.g. "Add post about Kelly criterion"), then click **Commit to main**.
6. Click **Push origin** at the top.
7. Wait ~30–60 s; the site updates at https://motilast95.github.io/blog/.

Other useful buttons: **History** shows past commits; right-click a commit → **Revert changes in commit** undoes a mistake; **Fetch origin** / **Pull origin** brings changes made elsewhere (e.g. on GitHub.com) down to your computer.

## Option B: Browser on GitHub.com (no install)

- Quick edit: open https://github.com/motilast95/blog, click a file, click the pencil icon, make the change, then **Commit changes** (commit directly to `main`).
- New post: **Add file → Create new file**, type `_posts/YYYY-MM-DD-title.md`, paste the template, **Commit changes**.
- Full editor in the browser: on the repo page press `.` (period) to open **github.dev** — a VS Code editor in the browser with a Source Control panel for committing.
- Whole-repo upload alternative: **Add file → Upload files** (fine for images).

## Option C: Ask OpenCode

In an OpenCode session in the `blog` folder, just say what you want, e.g.:

- "Write a post about X and publish it"
- "Fix the typo in the intro post and push"
- "Show me what changed in the last commit"

Because `edit` and `shell` are allowed in your OpenCode config, the agent can create files, commit, and push directly.

## Option D: Command line

```powershell
cd C:\Users\micha\Documents\blog
git status            # see what changed
git add -A            # stage everything
git commit -m "Add post about X"
git push
```

## What happens after pushing

1. GitHub Pages receives the new commit on `main`.
2. Jekyll builds the site (config from `_config.yml`, posts from `_posts/`, templates in `_layouts/` and `_includes/`).
3. On success, the new version is live at https://motilast95.github.io/blog/.
4. On failure, the previous version stays live; open the **Actions** tab → latest "pages build and deployment" run to read the error (usually a typo in front matter or a Liquid tag).

## Good habits

- Commit small and often, with a short summary of what changed.
- Before pushing, glance at the diff in GitHub Desktop to make sure only what you intended is included.
- Never commit secrets or API keys — the repo is public.
- If something breaks after a push, revert or fix it and push again; Pages will rebuild.

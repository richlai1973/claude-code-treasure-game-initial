Deploy this project to GitHub Pages and return the live URL. Use the `gh` CLI throughout — no manual browser steps required.

Follow these steps exactly:

## Step 1 — Check GitHub CLI login

```bash
gh auth status 2>&1
```

If the output says "not logged in" or "authentication required", tell the user:
> Please run `! gh auth login` in the prompt, follow the interactive prompts to authenticate with GitHub, then run this command again.

Stop here until they confirm they are logged in.

## Step 2 — Ensure git repository exists

Check if this directory is already a git repo:
```bash
git rev-parse --is-inside-work-tree 2>&1
```

If it is NOT a git repo, initialize one:
```bash
git init
git add -A
git commit -m "Initial commit"
```

If it IS already a git repo, check for uncommitted changes:
```bash
git status --short
```
If there are uncommitted changes, stage and commit them:
```bash
git add -A
git commit -m "Pre-deploy snapshot"
```

## Step 3 — Get or create the GitHub remote repo

Check if a remote named `origin` already exists:
```bash
git remote get-url origin 2>&1
```

If there is NO remote, derive a repo name from the project directory name (lowercase, spaces replaced with hyphens). Then create a new public GitHub repo and link it:
```bash
gh repo create <repo-name> --public --source=. --remote=origin --push
```

If a remote already exists, get the repo name for later:
```bash
gh repo view --json nameWithOwner -q .nameWithOwner 2>&1
```

## Step 4 — Install gh-pages package if missing

Check if `gh-pages` is in devDependencies:
```bash
node -e "const p=require('./package.json'); process.exit(p.devDependencies?.['gh-pages'] ? 0 : 1)" 2>&1
```

If not installed:
```bash
npm install --save-dev gh-pages
```

## Step 5 — Set Vite base path for GitHub Pages

GitHub Pages serves your site at `https://<username>.github.io/<repo-name>/`, so Vite must know the base path. Read `vite.config.ts` to check if `base` is already set.

If `base` is NOT set, add it. First get the repo name:
```bash
gh repo view --json name -q .name 2>&1
```

Then edit `vite.config.ts` to add `base: '/<repo-name>/'` inside `defineConfig({ ... })`. Place it at the top level alongside `plugins`, `resolve`, `build`, etc. Example:
```ts
export default defineConfig({
  base: '/my-repo-name/',
  plugins: [...],
  ...
})
```

## Step 6 — Build the project

```bash
npm run build 2>&1
```

If the build fails, show the full error and stop. Do not continue.

## Step 7 — Add deploy script to package.json

Check if `"deploy"` script already exists in `package.json`. If not, add it:

Edit `package.json` `scripts` section to include:
```json
"deploy": "gh-pages -d build"
```

(The build output dir for this project is `build/`, not `dist/`.)

## Step 8 — Deploy to GitHub Pages

```bash
npm run deploy 2>&1
```

This pushes the `build/` folder to the `gh-pages` branch on the remote repo.

If it fails with a permissions error, tell the user:
> Please run `! gh auth refresh -s workflow` to grant the required permissions, then run this command again.

## Step 9 — Enable GitHub Pages in repo settings (if needed)

Check if Pages is already enabled:
```bash
gh api repos/{owner}/{repo}/pages 2>&1
```

If it returns a 404, enable Pages from the `gh-pages` branch:
```bash
gh api repos/{owner}/{repo}/pages \
  --method POST \
  -f source[branch]=gh-pages \
  -f source[path]=/ 2>&1
```

Replace `{owner}` and `{repo}` with the actual values from Step 3.

## Step 10 — Report the live URL

The GitHub Pages URL follows this pattern:
```
https://<github-username>.github.io/<repo-name>/
```

Get the username:
```bash
gh api user -q .login 2>&1
```

Construct and display the URL clearly:
> Your project is live at: **https://<username>.github.io/<repo-name>/**
>
> Note: GitHub Pages can take 1–3 minutes to become active on first deploy. If the URL shows a 404, wait a moment and refresh.

If any step fails, show the exact error message and suggest a fix before stopping.

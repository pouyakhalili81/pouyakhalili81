# Setup — Pouya's Cyberpunk GitHub Profile

## 1. Create the profile repository

1. Open https://github.com/new.
2. Create a **public** repository named exactly `pouyakhalili81`.
3. The repository name must match the GitHub username `pouyakhalili81`.
4. Add the files from this package to the repository root (keep the `.github` and `assets` folders).

GitHub displays the README from the public repository whose name matches the account username.

## 2. Required structure

```text
pouyakhalili81/
├── README.md
├── SETUP.md
├── assets/
│   └── neon-hero.svg
└── .github/
    └── workflows/
        └── snake.yml
```

The `output` branch is created automatically by the workflow after its first successful run. Do not create it manually.

## 3. Enable Actions write permissions

In the profile repository:

1. Open **Settings → Actions → General**.
2. Under **Workflow permissions**, select **Read and write permissions**.
3. Save the setting.
4. Confirm Actions are enabled for the repository (Settings → Actions → General → Actions permissions).

The workflow also declares `permissions: contents: write`; the repository-level setting must allow the token to write contents.

## 4. Run the snake workflow

1. Open the repository's **Actions** tab.
2. Select **Generate contribution snake**.
3. Click **Run workflow** → **Run workflow**.
4. Wait for the job to complete successfully.
5. Open the branch selector and confirm that an `output` branch exists and contains:
   - `github-snake.svg`
   - `github-snake-dark.svg`

The README loads the dark snake from:

`https://raw.githubusercontent.com/pouyakhalili81/pouyakhalili81/output/github-snake-dark.svg`

The scheduled workflow refreshes it daily. It also runs after changes to `README.md` or the snake workflow on `main`.

## 5. Replace contact placeholders

Edit `README.md` and replace:
- `TODO_LINKEDIN_URL` with your real LinkedIn profile URL, or remove the LinkedIn badge.
- `TODO_EMAIL` with an email address you want to publish, or remove the Email badge.

Do not publish a private email address unless you intend it to be public.

## 6. Optional: choose a different default branch

The workflow is configured for `main`. If your profile repository uses another default branch, update the `push.branches` value in `.github/workflows/snake.yml` accordingly.

## 7. Verification checklist

- [ ] Repository is public and named exactly `pouyakhalili81`.
- [ ] `README.md` is at the repository root.
- [ ] `assets/neon-hero.svg` exists at the exact path used in README.
- [ ] `.github/workflows/snake.yml` exists on the default branch.
- [ ] Actions are enabled.
- [ ] Workflow permissions are set to **Read and write permissions**.
- [ ] First manual workflow run succeeds.
- [ ] `output` branch exists and contains both SVG files.
- [ ] Snake image loads in the rendered README.
- [ ] GitHub stats, top-languages, streak, and typing images load.
- [ ] LinkedIn/email TODO placeholders have been replaced or removed.

## Compatibility notes

- GitHub README does not execute arbitrary JavaScript or custom page CSS. This package uses Markdown, HTML elements supported by GitHub's README renderer, SVG images, and external image endpoints.
- The hero is an SVG image with SVG animation elements. GitHub's image proxy/sanitization or a client may render SVG animation differently; the static composition remains the fallback.
- Typing, statistics, and streak images are served by external services. Their availability and rate limits are outside this repository's control.
- GitHub statistics and contribution streaks reflect public/account-accessible data from their respective services and may be delayed or unavailable temporarily.
- GitHub's native contribution graph remains the authoritative source for activity; the snake is a generated visual.

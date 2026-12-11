# sidestreams

Source for the **sidestreams** blog — tips and stories about the
[tidywater](https://github.com/BrownandCaldwell-Public/tidywater) R package.

Live site: <https://libbymckenna.github.io/sidestreams/>

It's a [Quarto](https://quarto.org) website. You write posts as `.qmd` files on `main`,
and a GitHub Action turns them into the website.

---

## The two branches (read this first)

| Branch | What's on it | Do you edit it? |
|---|---|---|
| `main` | The source: `.qmd` posts, images, `_quarto.yml`, `renv.lock` | **Yes.** All your work goes here (through a branch + pull request). |
| `gh-pages` | The built HTML website that GitHub Pages serves | **Never.** It's overwritten by the GitHub Action on every publish. |

**The flow:**

```
your-post-branch ──(pull request)──▶ main ──(GitHub Action, automatic)──▶ gh-pages ──▶ live site
```

- **Pull from:** `main`
- **Branch off:** `main`
- **Merge into:** `main` (never `gh-pages`)
- **Publishing:** happens on its own a few minutes after something lands on `main`.

---

## Adding a new post

### 1. Get up to date and make a branch

In RStudio's Terminal tab (or any terminal) in the project folder:

```bash
git checkout main
git pull
git checkout -b post/my-new-post
```

(Or in RStudio: Git pane ▸ **Pull**, then the purple **New Branch** button.)

### 2. Make a folder for the post

Each post gets its **own folder** inside `posts/`. Use lowercase words with dashes:

```
posts/
├── _metadata.yml            <- settings shared by every post (don't need to touch)
├── intro-vignette/
│   ├── intro_post.qmd
│   └── intro_pic.png
└── my-new-post/             <- new folder
    ├── my_new_post.qmd      <- the post
    └── thumbnail.png        <- optional image(s) used in the post
```

The folder name becomes part of the URL
(`.../sidestreams/posts/my-new-post/my_new_post.html`), so pick something short.

### 3. Start the `.qmd` with this header

```yaml
---
title: "Your catchy title"
subtitle: "One line on what the reader will learn"
author: "Your Name"
date: "2026-12-11"
categories: [helper functions, chemdose_ph]
image: "thumbnail.png"   # optional - shown next to the post on the home page
---
```

- **`date`** controls the order on the home page (newest first). Use `YYYY-MM-DD`.
- **`categories`** show up as tags. Reuse existing ones where you can
  (current ones: `intro`, `helper functions`, `blend_waters`, `toc`, `treatment`,
  `acid base equilibrium`, `chemdose_ph`, `solvedose_ph`, `quiz`).
- To keep a post off the site while you work on it, add `draft: true`.

Then write the post: normal markdown plus R code chunks. Load packages in a hidden
first chunk, like the existing posts do:

````markdown
```{r}
#| include: false
library(tidywater)
library(dplyr)
```
````

You **don't** need to add the post to any list: the home page (`index.qmd`) finds
everything in `posts/` automatically.

### 4. Preview it on your computer

Open the `.qmd` in RStudio and click **Render**, or run this in the Terminal to preview
the whole site with live reload:

```bash
quarto preview
```

This writes to `_site/` (and `_freeze/`). Both are git-ignored, so don't worry about them;
don't commit them.

### 5. Commit, push, and open a pull request

```bash
git add posts/my-new-post
git commit -m "Add my new post"
git push -u origin post/my-new-post
```

Then on GitHub, open a **pull request into `main`**. Make sure the base branch says
`main`, **not** `gh-pages`.

The pull request automatically runs a **render check** (the "Quarto Publish" check).
It builds the whole site to make sure your post doesn't break anything, but it
**doesn't** publish.

- ✅ Green check: safe to merge.
- ❌ Red X: click **Details** to see the error (usually a missing package or a code error).

### 6. Merge

Merge the pull request into `main`. The Action runs again, this time publishing to
`gh-pages`. About 5 minutes later the post is live. Watch progress in the repo's
**Actions** tab.

---

## If your post needs a new R package

The build server installs **exactly** the packages listed in `renv.lock`, and nothing
else. If your post uses a package that isn't in there yet:

```r
install.packages("newpackage")   # or renv::install("newpackage")
renv::snapshot()                 # adds it to renv.lock
```

Commit the updated `renv.lock` along with your post. If you skip this, the PR check
fails with `there is no package called 'newpackage'`.

> **About the tidywater version:** `renv.lock` pins tidywater **0.6.2**. The older posts
> use function names from that version (for example `_chain` / `_once` helpers). If you
> update tidywater in `renv.lock`, render the **whole** site locally first (`quarto render`)
> to check that the older posts still work. Function names have changed in later releases.

---

## Editing an existing post or page

Same flow: branch off `main` ▸ edit ▸ PR into `main` ▸ merge.

- Home page post list: `index.qmd`
- About tab: `about.qmd`
- Sources tab: `sources.qmd`
- Navbar, theme, site title: `_quarto.yml`
- Custom CSS: `styles.css`

---

## How publishing works (for when something breaks)

- `.github/workflows/publish.yml` runs on every push to `main`, on every pull request,
  and when you click **Run workflow** in the Actions tab.
- It installs R and the packages from `renv.lock` (cached, so later runs are quicker),
  then runs `quarto publish gh-pages`, which renders the site and force-updates the
  `gh-pages` branch.
- GitHub Pages is set to serve the **`gh-pages` branch, `/` (root)**
  (Settings ▸ Pages). Leave it that way.
- If the site looks stale after a merge, check the **Actions** tab. A failed run means
  nothing was published. Fix the error on a branch and merge again, or click
  **Run workflow** on `main` to retry.

### Things *not* to do

- Don't commit to, merge into, or edit `gh-pages` by hand.
- Don't run `quarto publish` from your laptop as well. It works, but then two things
  are writing to `gh-pages`. Let the Action do it.
- Don't commit `_site/`, `docs/`, `_freeze/`, or `.DS_Store` files.

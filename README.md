# jameskoole.ca

The standalone Hugo source for James Koole’s personal site. Builds use Hugo 0.172.4 and the America/Toronto timezone. The production base URL is `https://jameskoole.ca/`.

## Project structure

| Path | Contents |
| --- | --- |
| `hugo.json` | Site URL, timezone, permalinks, pagination, taxonomies and feeds |
| `content/2024/` through `content/2026/` | Imported posts, with their exact public URLs in front matter |
| `content/posts/` | Location for new posts |
| `content/*.md` | About, Running Gear, Projects, project subpages and RunnerCast redirect |
| `static/uploads/` | Original uploaded media and the existing size variants |
| `static/custom.css` | Custom site styles |
| `static/img/avatar.jpg` | Original header avatar, also used as the local favicon |
| `themes/mnml/` | Vendored mnml 2.8.17 theme, adapted for standalone Hugo |
| `layouts/404.html` | Custom GitHub Pages error page |
| `archetypes/posts.md` | Front matter for new posts |
| `.github/workflows/hugo.yml` | Hugo build, Pages artifact and gated deployment |

## Preview and publish

Run these commands from the repository root.

```sh
hugo server
```

Open http://localhost:1313/. Run `hugo server -D` to include drafts in a local preview. Keep private writing outside the repository, since Git history can expose a draft even when Hugo excludes it from a build.

Create a new post with a stable filename.

```sh
hugo new content posts/my-new-post.md
```

Set the title and date. Keep the generated slug after publishing so the URL stays stable. Hugo builds the URL as `/YYYY/MM/DD/my-new-post.html`, using the post’s date. Set `draft: false` when the post is ready. Add `categories` or `tags` arrays if needed. Put the opening paragraphs before the `<!--more-->` marker to control the homepage excerpt.

Copy images into `static/uploads/YYYY/`. Link to them from Markdown with descriptive alt text, for example `![Sunrise over Lake Ontario](/uploads/2026/sunrise.jpg)`. Use an HTML `img` element if you need explicit width and height, or a `figure` with a `figcaption` for a caption. To include images in the existing JPEG photo gallery, add their URLs to a `photos` array in the post’s front matter.

Build and check a production copy with:

```sh
hugo --gc --panicOnWarning --printPathWarnings
```

The output is in `public/`, which Git ignores. For a local test of the temporary project URL and its path prefix, run:

```sh
hugo server --baseURL http://localhost/jameskoole.ca/
```

After the migration is approved, commit source changes and push to `main` using your normal Git workflow. For example, if you work directly on `main`:

```sh
git switch main
git pull --ff-only
git add content static
git commit -m "Publish a new post"
git push origin main
```

GitHub Actions installs the pinned Hugo version and uploads `public/` as a Pages artifact. It deploys only from `main` and only when the repository Actions variable `PAGES_DEPLOY_ENABLED` is `true`. **Run workflow** builds a temporary-URL artifact by default. Uncheck the preview option to build for the production domain, subject to the same deployment gate. A preview artifact can be inspected without updating a live site. The workflow follows the [Hugo GitHub Pages guide](https://gohugo.io/host-and-deploy/deploy-to-github-pages/).

## Maintenance and rollback

Change site-wide custom CSS in `static/custom.css`. Change the vendored theme’s templates, styles and scripts under `themes/mnml/`, or use the project’s `layouts/` directory for site-specific templates. Keep the theme license with the vendored files.

To update Hugo, install the candidate version locally, build with warnings treated as errors, and preview the important pages and both feeds. Update `HUGO_VERSION` in the workflow once the site checks out. Review build differences on a branch.

To undo a published content change, use `git revert <commit>` and push the resulting commit to `main`. The workflow rebuilds that revision. To inspect an older version locally without altering the current checkout, use `git worktree add --detach ../jameskoole-rollback <commit>`. If the entire hosting migration needs rolling back, use the DNS records saved before cutover to restore traffic to the active Micro.blog site.

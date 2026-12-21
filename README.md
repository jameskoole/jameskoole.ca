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

## Go-live checklist

- [ ] Approve the local migration and review the latest GitHub `main` for Micro.blog archive commits made since the local clone was last synced. Reconcile any newer published changes before cutover.
- [ ] Push the migration branch, review its diff, and merge into `main` after approval.
- [ ] In **Settings → Pages**, choose **GitHub Actions** as the source. Verify domain ownership through GitHub’s account-level Pages settings.
- [ ] Keep a copy of the current DNS records. Confirm the intended apex records against GitHub’s [custom domain instructions](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site). Preserve records used by mail or unrelated services.
- [ ] Add `jameskoole.ca` in **Settings → Pages → Custom domain**. Set `PAGES_DEPLOY_ENABLED` to `true` in **Settings → Secrets and variables → Actions → Variables** when ready. Run the workflow on `main` with the preview option unchecked and confirm deployment succeeds.
- [ ] Apply the approved DNS changes for the apex and preserve the intended `www` behavior. Once GitHub finishes provisioning the certificate, enable **Enforce HTTPS**.
- [ ] Verify the homepage, a dated post, archive, page 2, images, RSS, JSON Feed, redirects, sitemap and the 404 response on the custom domain. Keep Micro.blog available until the new site and HTTPS are stable.

## Migration notes

The Hugo source export supplied 28 posts and seven pages. The rendered export confirmed 35 matching public routes. The 62 uploaded assets in the rendered export, Blog Archive Format and local GitHub clone matched. The seven pages include three project subpages and the RunnerCast redirect. The source contained no draft files or category/tag assignments.

The site continues to provide `/feed.xml`, `/feed.json`, `/archive/index.json`, `/photos/index.json`, the category feeds and the existing empty podcast feeds. Existing post IDs in RSS and JSON Feed are retained, including Micro.blog URLs used as opaque identifiers. The archive feed now advertises its own URL. Photo feeds use the original local image instead of advertising a Micro.blog thumbnail endpoint. The sitemap includes public pages, including project subpages.

The static site replaces Micro.blog hosting, image delivery and theme asset loading. Micro.blog’s publishing APIs and discovery file (`/rsd.xml`), IndieAuth, Micropub, Microsub, hosted Webmentions, conversation and narration scripts, and hosted social functionality require separate services. The export had conversation display disabled and no podcast or newsletter content. Micro.blog’s generated social cards are replaced by the first local post image where available. The existing header avatar serves as the favicon. The original exports and source clone still hold their original files.

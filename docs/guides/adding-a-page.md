---
title: Adding a new page
parent: Guides
nav_order: 3
---

# Adding a new page

This page walks through the docs workflow, and it was itself added by following these steps.

{: .note }
Changes to `docs/` published to the `main` branch rebuild the site automatically. Allow a minute or two for the build.

## The flow

1. Create a Markdown file in the right folder under `docs/`.
2. Add front matter so the page appears in the sidebar.
3. Link it from related pages.
4. Preview it locally or in the IDE.
5. Commit and push to `main`.
6. GitHub builds the site and publishes it.

## Step 1: create the file

Put the file where it belongs in the structure:

```text
docs/
  setup/        environment setup pages
  guides/       workflow and tooling guides
  troubleshooting.md
```

Use lowercase names with hyphens, for example `docs/guides/adding-a-page.md`.

## Step 2: add front matter

Every page needs a block at the very top. Without it the page is not rendered by the site.

```yaml
---
title: Adding a new page
parent: Guides
nav_order: 3
---
```

| Field | Meaning |
|---|---|
| `title` | The label in the sidebar |
| `parent` | The section the page belongs to. Must match the parent page's `title` exactly. |
| `nav_order` | Position among its siblings. Lower numbers come first. |
| `grand_parent` | Needed for a third level, naming the top-level section |
| `nav_exclude: true` | Hides the page from the sidebar |

A section page, like [Setup](../setup/index.md), uses `has_children: true` instead of `parent`.

## Step 3: link to other pages

Use relative links to `.md` files. They work on GitHub, in IntelliJ and on the published site:

```markdown
See [Docker](../setup/docker.md) and [Troubleshooting](../troubleshooting.md).
```

## Step 4: preview

- **IntelliJ:** open the file and use the Markdown preview toggle at the top right. The Structure tool window (Cmd+7) shows the headings.
- **GitHub:** open the file on the branch. Rendered Markdown is shown by default.

The outline on the right of this page is built from the `##` and `###` headings, so use them to structure longer pages.

## Step 5: commit and push

```bash
git add docs
git commit -m "Add page: adding a new page"
git push
```

## Step 6: check the build

Open the **Actions** tab and look at **pages build and deployment**. A green tick means the site is updated. A red cross means the log names the problem.

### Common problems

- **The page is missing from the sidebar:** check the front matter, and check that `parent` matches the parent's `title`.
- **A link goes to a 404:** check the relative path and the file name.
- **The change is not visible:** wait for the build, then hard-refresh with Cmd+Shift+R.

## Related pages

- [Prerequisites](../setup/prerequisites.md)
- [Full environment setup guide](full-setup-guide.md)
- [IntelliJ](ide/intellij.md)

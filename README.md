# blog

Personal blog built with [Hugo](https://gohugo.io) and the [Congo](https://github.com/jpanther/congo)
theme (Tailwind CSS). Hosted on Render, uptime monitored by updown.io.

## Setup (once)

```bash
brew install hugo
git clone --recurse-submodules https://github.com/paulsullivanjr/blog.git
```

## Write a post

```bash
hugo new content posts/my-post-title.md   # creates a draft
hugo server -D                            # preview at http://localhost:1313 (includes drafts)
```

For a post with images, make it a folder (a page bundle) and put the images next to it:

```bash
hugo new content posts/my-post-title/index.md   # then copy images into posts/my-post-title/
```

Reference them by file name in the post: `![Alt text](my-image.png)`. Use kebab-case for folders and images.

Set `draft: false` in the post's front matter when it's ready, then commit and push.
Render rebuilds and deploys automatically on every push to `main`.

## Configuration

All settings live in `config/_default/`:

- `languages.en.toml` – site title, author name, bio, social links
- `params.toml` – theme options (appearance, search, homepage layout)
- `menus.en.toml` – header menu
- `hugo.toml` – baseURL and core Hugo settings

Docs: https://jpanther.github.io/congo/docs/

## Update the theme

```bash
git submodule update --remote themes/congo
hugo server   # check nothing broke, then commit
```

## Deploy

`render.yaml` defines a Render static site. It downloads the Hugo version pinned in
`HUGO_VERSION`; keep it in line with your local `hugo version`.

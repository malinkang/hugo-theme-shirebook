# Shirebook

Shirebook is a Hugo theme for a stationery-style personal blog. It combines paper textures, postmarks, solar-term cards, archives, topic timelines, taxonomy panels, pagination, and responsive reading pages.

## Install

Add the theme as a Git submodule in an existing Hugo site.

```sh
git submodule add https://github.com/malinkang/hugo-theme-shirebook.git themes/shirebook
```

Set the active theme in `hugo.toml` or `config.yml`.

```toml
theme = "shirebook"
```

The theme is tested with Hugo 0.173.0 and newer. It uses the modern `[pagination]` configuration and falls back to `post` or `posts` when `params.mainSections` is not set.

## Comments

Configure Giscus under `params.comments.giscus`.

```toml
[params.comments]
enabled = true
provider = "giscus"

[params.comments.giscus]
repo = "owner/repository"
repoID = "..."
category = "General"
categoryID = "..."
mapping = "pathname"
reactionsEnabled = 1
emitMetadata = 0
inputPosition = "top"
lightTheme = "noborder_light"
lang = "zh-CN"
```

Set `comments: false` or `comment: false` in a page front matter to hide comments for that page.

## Content conventions

- Posts live in `content/post` or `content/posts`.
- Monthly recaps can set `isRecap`, `recapYear`, `recapMonth`, `solarTerm`, and `season`.
- Use `topics` in front matter or `data/topics.yaml` to populate the topic timeline.
- `params.categoryMeta` controls category labels, colors, and descriptions.

## License

MIT

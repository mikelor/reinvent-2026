# re:Invent 2026 field report

Source for the site at <https://mikelor.github.io/reinvent-2026/>. GitHub Pages builds it with Jekyll from this `docs/` folder on every push to `main`. There is nothing to install.

## Publish a daily recap

1. Add a file to `_recaps/` named like `2026-12-01-ceo.md`. Copy the front matter from `_recaps/2026-11-30-developer.md` and change the values.
2. In `_data/keynotes.yml`, add `recap: /recaps/2026-12-01-ceo/` to that keynote. This marks it as published on the home page.
3. Commit and push. The site updates in about a minute.

The newest recap (by `date`) appears on the home page automatically, along with its `summary` and `headlines`.

## Other pages

| Page | File |
| --- | --- |
| Stack comparison and change log | `stack.md` |
| Product dossiers | `dossiers.md` |
| Session recaps | `sessions.md` |
| Look and layout | `assets/css/site.css`, `_layouts/` |

Photos and graphics go in `assets/img/`. Reference them with `{{ '/assets/img/name.jpg' | relative_url }}`.

# CIM Website

Source of [cim.hkubs.hku.hk](https://cim.hkubs.hku.hk/), the website of the
Center for Investment Management (CIM) at HKU Business School. CIM is a
student-run investment programme; its members publish weekly market news and
longer Investment Insights here.

The site is static. It is generated from Markdown files with
[Cryogen](https://cryogenweb.org/), a static site generator written in
Clojure.

## Quick start

### Prerequisites

- Java 11 or newer
- [Leiningen](https://leiningen.org/) (to build the site)
- [Clojure CLI](https://clojure.org/guides/install_clojure) (to run the
  preview server)
- Python 3 (the preview server calls it on startup)

### Preview locally

```
clojure -X:serve
```

Open `http://localhost:3000/`. The server watches `content/` and `themes/`
and rebuilds the site when a file changes; reload the browser to see the
result.

### Build

```
rm -rf public/ && lein clean && lein run
```

The finished site is written to `public/`. This folder is not tracked by git.

## Repository layout

| Path | Contents |
|------|----------|
| `content/config.edn` | Site configuration (title, URL, theme) |
| `content/md/pages/` | One Markdown file per page |
| `content/img/` | Images, including member photos |
| `themes/nucleus_customized/` | The theme: HTML templates, CSS, JavaScript |
| `src/cryogen/` | Build entry point (`core.clj`) and preview server (`server.clj`) |
| `preprocessing-scripts/` | Optional Python helpers, see [Preprocessing scripts](#preprocessing-scripts) |
| `public/` | Build output (generated, not tracked) |

## Editing content

### Workflow

1. `git pull`
2. Edit the page in `content/md/pages/`
3. Preview with `clojure -X:serve` and check the page in the browser
4. Commit with a short, descriptive message and push to `main`

Pushing does not publish anything. The site goes live only after it has been
built and uploaded, see [Deploying](#deploying).

### Pages

| File | Page |
|------|------|
| `welcome.md` | Home |
| `news.md` | Market News |
| `insights.md` | Investments Insights |
| `strategy.md` | Strategy |
| `team.md` | Our Team |
| `past-members.md` | Past Members |
| `contact.md` | Contact Us |
| `settings.md` | Settings (theme selection) |
| `disclaimer.md` | Disclaimer (linked from the footer of every page) |

### Market News and Investments Insights

Each issue is one collapsible block. Add the newest issue at the top of the
page, directly below the `## Headlines` heading:

```html
<x-accordion summary="Week of 20/11/2026">

_Published by First LAST_

### United States

_Written by First LAST_

Text in normal Markdown.

</x-accordion>
```

Keep an empty line after the opening tag and before the closing tag, so that
the Markdown in between is rendered. Use the latest existing issue as the
template for headings, bylines and source lists.

### Team and past members

Each member is one HTML block inside a `<div class="our-team">` group:

```html
<div class="team-member">
    <img class="team-member-pfp" src="../../img/team-members-pic/First-Last.jpg"/>
    <h3 class="team-member-name">First LAST</h3>
    <h2 class="team-member-position">Junior Portfolio Manager</h2>
    <h4 class="team-member-group">Industry Group: Technology</h4>
    <h4 class="team-member-joined">Joined Academic Year 2026-27</h4>
    <p class="team-member-description">Short biography.</p>
    <div class="team-member-pad"></div>
</div>
```

- Photos of current members go in `content/img/team-members-pic/`, named
  `First-Last.jpg`.
- On `team.md`, members are grouped by functional team (section headings).
- When a member leaves, the block is either moved to `past-members.md` or
  deleted from the site. The programme director tells you which of the two
  applies and, for a move, the position line to use.
- To move a member to `past-members.md`:
  1. Cut the block from `team.md` and paste it under the heading of the
     academic year in which the member joined
     (`## Joined Academic Year 2025-26`).
  2. Delete the block's "Joined" line; the heading replaces it.
  3. Replace the position line with the one you were given, for example
     `Junior Portfolio Manager, Research Team Member` or
     `Senior Portfolio Manager, Head of Research 2025-26`.
  4. Move the photo to `content/img/past-members-pic/` and update the `src`
     path.
- To delete a member from the site, remove the block from `team.md` and the
  photo from `content/img/team-members-pic/`.

### Page metadata

Every page starts with a metadata map:

```clojure
{:title "Our Team"
 :layout :page
 :page-index 1
 :navbar? true
 :to-root "../.."}
```

| Key | Meaning |
|-----|---------|
| `:title` | Page title, shown at the top of the page |
| `:layout` | Always `:page` |
| `:to-root` | Relative path to the site root: `"../.."` for all pages, `"."` for the home page |
| `:home?` | `true` on the home page only |
| `:notitle` | `true` hides the title |
| `:date` | Optional creation date (`YYYY-MM-DD`), shown below the title |
| `:last-edited-by` | Optional name, shown below the title |

### Adding a page

1. Create `content/md/pages/<name>.md` with the metadata map above.
2. Add a menu entry in `themes/nucleus_customized/html/base.html`. The menu
   is written out twice there, once for the home page and once for all other
   pages; add the entry to both lists.

### Beyond Markdown

Raw HTML can be used anywhere in a Markdown file, for example to embed a
video:

```html
<iframe width="640" height="400" src="https://www.youtube.com/embed/VIDEO_ID"></iframe>
```

### Formulas

Formulas are rendered with [KaTeX](https://katex.org/). Wrap the paragraphs
that contain formulas in `<katex-container>`:

```html
<katex-container>

The present value is $PV = \frac{C}{(1+r)\^t}$.

</katex-container>
```

Write every `^` inside a formula as `\^`. Otherwise the Markdown compiler
turns it into a `<sup>` tag and the formula breaks. The `latex` preprocessing
script can do this escaping automatically.

## Deploying

The maintainer builds the site and uploads the contents of `public/` to the
root of the web server. Changes pushed to `main` appear on the live site
after the next upload.

## Theme

The theme in `themes/nucleus_customized/` is based on Cryogen's `nucleus`
theme, with the following additions.

### Colours and theme selection

All colours are CSS variables defined in `css/light-theme.css` and
`css/dark-theme.css`:

| Variable | Used for |
|----------|----------|
| `--background` | Page background |
| `--main-color` | Primary colour |
| `--text-color` | Normal text |
| `--hover-color` | Text under the mouse pointer |
| `--menu-background` | Menu background |
| `--footer-text-color` | Footer text |
| `--header-color` | Headings |
| `--blockquote-color` | Text in block quotes |
| `--blockquote-background` | Background of block quotes |
| `--secondary`, `--secondary-hover` | Secondary colour and its hover state (tables, team pages) |
| `--strat-bg` | Accent colour, for example the photo frames on the team pages |

The Settings page lets visitors choose the light theme, the dark theme, or
the system setting. To add another theme:

1. Add `css/<name>-theme.css` with the same variables.
2. Add a button to `settings.md`:
   `<a class="button" data-type="theme-button" data-theme="<name>">Name</a>`
3. Regenerate `js/theme-selector.js` with the `theme_selector` preprocessing
   script.

### Other additions

- `<x-accordion>`: collapsible block, defined in `js/accordion.js` and styled
  in `css/accordion.css`
- `css/table.css`: table styling
- `css/team.css`: layout of the team and past-members pages
- KaTeX support, see [Formulas](#formulas)

## Preprocessing scripts

`preprocessing-scripts/` holds two optional Python helpers. The preview
server runs every script listed under `:preprocessing-py-scripts` in
`content/config.edn` when it starts. The list is empty by default, so
nothing runs.

| Script | What it does |
|--------|--------------|
| `latex` | Escapes `^` inside `<katex-container>` blocks. It rewrites the Markdown files in place. |
| `theme_selector` | Regenerates `js/theme-selector.js` from the `*-theme.css` files |

To use one, install the dependency with `pip install edn_format` and add the
script name to the list, for example
`:preprocessing-py-scripts ["theme_selector"]`. The scripts run only with
`clojure -X:serve`, not with `lein run`.

## Useful links

- [Cryogen documentation](https://cryogenweb.org/docs/home.html)
- [Selmer](https://github.com/yogthos/Selmer), the template language used in
  the theme
- [Clojure cheatsheet](https://clojure.org/api/cheatsheet)

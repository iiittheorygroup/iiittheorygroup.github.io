IIIT Theory Group Website
=========================
This repository contains the source code to our website. If you want to contribute, feel free to make a PR or open an issue.

How the site is built
---------------------
The site has two parts:

- **The main site**: the Markdown pages in this repository, built with [Jekyll](https://jekyllrb.com/) and the [just-the-docs](https://just-the-docs.com/) theme.
- **The forest** (`forest/`): our mathematical notes, built with [Forester](https://www.forester-notes.org/) and published at `/forest/`.

On every push to `master`, the workflow in `.github/workflows/pages.yml` builds both parts, merges them and publishes the result. Pull requests are built too, so you can see if something breaks before merging.

Editing pages
-------------
Most changes are just editing or adding `.md` files. You do not need to install anything; open a PR and CI will check that it builds.

To preview locally you need Ruby 3.3 (see `.ruby-version`) and Bundler:

```sh
bundle install              # once, installs Jekyll and the theme
bundle exec jekyll serve    # preview at http://localhost:4000
```

Adding to the forest
--------------------
Each note is a `.tree` file in `forest/trees/`. `forest/trees/iiit-0001.tree` is a commented example to copy, and the [Forester markup overview](https://www.forester-notes.org/007N/) explains the syntax.

To build the forest locally, install Forester 6.0 with [opam](https://opam.ocaml.org/doc/Install.html) (it needs OCaml 5.4 or newer):

```sh
opam install forester.6.0
cd forest
forester new --prefix=iiit --dest=trees   # creates the next free tree, e.g. trees/iiit-0002.tree
forester build                            # writes the site to forest/output/
```

Then open `forest/output/forest/index.html`, or for working links serve the folder with `python3 -m http.server -d output` and visit http://localhost:8000/forest/.

Tree addresses must be unique and should not be renamed once published, since other trees and external pages link to them. Use the `iiit` prefix for general notes.

To get something like a live preview:
```sh
cd forest
watchexec -w trees -e tree -- opam exec --switch=forester -- forester build
```

Then use the above steps to open the page which should update whenever changes are made. Refreshes are needed to view the changes.

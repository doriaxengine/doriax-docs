# Doriax Engine Documentation

Official documentation for the [Doriax game engine](https://github.com/doriaxengine/doriax),
built with [MkDocs](https://www.mkdocs.org/).

Documentation content lives in [`docs/`](docs/). The site is organized into:

- `getting-started/` — orientation, installation, and first project pages
- `tutorials/` — step-by-step workflows
- `editor/` — editor panels, project workflow, resources, animation, code, and export
- `manual/` — engine concepts and subsystem guides
- `reference/` — API reference, enumerations, and build options
- `contributing/` — documentation and screenshot contribution notes

## Local development

Install the dependencies (MkDocs + PyMdown Extensions):

```bash
pip install -r requirements.txt
```

Serve the site locally with live reload:

```bash
mkdocs serve
```

Then open <http://127.0.0.1:8000>.

## Building

Produce a static site in the `site/` directory:

```bash
mkdocs build --strict
```

To build a printable PDF of a release, see the
[documentation guide](docs/contributing/documentation-guide.md#printable-pdf):

```bash
pip install -r requirements-pdf.txt
scripts/build-pdf.py --ref v0.8.4
```

## License

Documentation content is licensed under
[CC&nbsp;BY&nbsp;4.0](https://creativecommons.org/licenses/by/4.0/).

## Publishing a version

A push of `main` or of a `v*` tag builds the unstable manual and the latest tag of each series.
GitHub Pages publishes each commit once, so push the tag of a new version together with `main`:

```bash
git push origin main v0.9
```

A tag added later to a commit that is already published only shows up with the next commit.

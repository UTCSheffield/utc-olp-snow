# UTC OLP Snow

A template for creating an animated snowflake website for UTC Sheffield students.
It uses plain HTML, CSS, JavaScript, and SVG, so a project made from this template
does not need a build step.

## Create a new project

1. On GitHub, select **Use this template**.
2. Choose **Create a new repository**.
3. Enter a repository name and choose **Public** or **Private**.
4. Select **Create repository**.

Do not use **Fork** when creating a workshop project; a template repository gives
you a fresh project with a clean Git history.

## Customize the site

The page is defined by [index.html](index.html). The useful starting points are:

- Change the heading text in [index.html](index.html).
- Add styles from [style.css](style.css) with a `<link>` element in `index.html`.
- Add browser-side behaviour from [script.js](script.js) with a `<script>` element
  in `index.html`.
- Design or preview individual snowflakes in [flake.svg](flake.svg).
- Change the falling background in [flakes.svg](flakes.svg).

The repository also contains [snow.svg](snow.svg), which is an experimental
single-snowflake example.

### Edit a snowflake

[flake.svg](flake.svg) contains eight snowflake edge definitions, named `edge1`
through `edge8`. Each definition is a `<polyline>` with a `points` attribute.
Changing the coordinate pairs changes the shape.

To preview a design:

1. Open [flake.svg](flake.svg).
2. Find the `edge1` to `edge8` group you want to view.
3. Change the `<use>` element in the `scaled` group to use that edge definition.
4. Open [flake.svg](flake.svg) in a browser or SVG preview.

To use an edited design on the page:

1. Copy the complete `<polyline>` from [flake.svg](flake.svg), including its
   `<animate>` elements.
2. In [flakes.svg](flakes.svg), find the matching `<!-- EDGE# -->` comment.
3. Replace the existing `edge#` polyline while keeping its `id` unchanged.
4. Preview [index.html](index.html) again.

For example, editing `edge3` in [flake.svg](flake.svg) means replacing the
`edge3` definition in [flakes.svg](flakes.svg).

## Preview locally

No installation or build is required. Open [index.html](index.html) directly in
a browser, or start a local HTTP server:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Deploy with GitHub Pages

After pushing the project to GitHub:

1. Open the repository's **Settings**.
2. Select **Pages** under **Code and automation**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
4. Select the `main` branch and `/ (root)`, then save.

GitHub Pages may take a few minutes to publish the site. The repository URL will
normally be:

```text
https://<your-github-username>.github.io/<repository-name>/
```

## Project files

- [index.html](index.html) - page structure and heading
- [style.css](style.css) - starter styles
- [script.js](script.js) - starter JavaScript
- [flake.svg](flake.svg) - editable snowflake designs
- [flakes.svg](flakes.svg) - animated falling-snow background
- [snow.svg](snow.svg) - experimental snowflake example

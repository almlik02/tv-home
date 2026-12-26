# TV Home

A dark home screen for a TV web browser, made to be used with a remote control.

- Arrow keys move between tiles, OK opens one, Back returns.
- One self-contained page: no build step, no tracking, no external scripts.

## Change the tiles

Each tile is one line in `index.html`:

```html
<a class="tile" style="--c:#4c8dff" href="https://www.google.com/"><i></i><b>Google</b><span>Search the web</span></a>
```

Change `href` (address), the text in `<b>` (name) and `<span>` (description), or `--c` (accent color).

## Publish

In the repository, open **Settings > Pages**, choose **Deploy from a branch**, then `main` and `/ (root)`.

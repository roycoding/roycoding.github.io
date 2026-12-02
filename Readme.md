This is the source for my github site [roycoding.github.io](http://roycoding.github.io).

To preview locally, open `index.html` directly in your browser. Local navigation and assets use relative paths; no HTTP server is needed.

The homepage's social preview uses `data/images/social-card.png`. Its editable source is `data/images/social-card.svg`, which includes the computer artwork from `data/images/pixel-desk.svg`. After editing the source, regenerate the PNG with Inkscape:

```sh
inkscape data/images/social-card.svg --export-type=png --export-filename=data/images/social-card.png
```

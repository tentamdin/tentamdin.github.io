# tentamdin.github.io

My portfolio, live at <https://tentamdin.github.io>.

It is plain HTML and CSS with no build step. GitHub Pages serves the root of `main`, so merging to `main` publishes the site.

- `index.html`: all the content
- `styles.css`: all the styling
- `assets/img`: app icons and screenshots
- `assets/fonts`: Hanken Grotesk and Jomolhari, both under the SIL Open Font License

To preview it locally:

```sh
python3 -m http.server 8000
```

`jomolhari-subset.woff2` only contains the letters used in the two large Tibetan words. If you change those words, download a new subset from Google Fonts.

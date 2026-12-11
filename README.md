# nenkan.github.io

The organization's GitHub Pages site. Package documentation is published from each package's own repository:

- [@nenkan/css](https://nenkan.github.io/css/): source in [nenkan/css](https://github.com/nenkan/css) (`docs/site/`)
- [@nenkan/ui](https://nenkan.github.io/ui/): Storybook of the React components, source in [nenkan/ui](https://github.com/nenkan/ui) (`storybook/`)

## Home page

`index.html` is https://nenkan.github.io/. It has no build step: open the file in a browser to preview it. Its components come from a pinned version of `@nenkan/css` on jsDelivr; when changing the version, update the `integrity` value too.

GitHub Pages publishes the `gh-pages` branch. After committing to `main`, publish with:

```sh
git push origin main:gh-pages
```

# bLogModX

Hugo Clarity blog at [blog.pranav.dev](https://blog.pranav.dev/).

## Local development

Install [Hugo Extended 0.125.4](https://github.com/gohugoio/hugo/releases/tag/v0.125.4) and [Dart Sass 1.72.0](https://github.com/sass/dart-sass/releases/tag/1.72.0). Put the executables on `PATH`.

```sh
git submodule update --init --recursive
hugo server
```

Open `http://localhost:1313/`. Edit articles in `content/post/` and site styles in `assets/sass/`. Article images in `static/images/articles/` ship with the site.

## Production build

```sh
hugo --gc --minify --baseURL https://blog.pranav.dev/
```

Netlify installs the pinned Dart Sass release, builds with Hugo, and publishes `public/`. Production and the `master` branch build use the site's configured public URL. Deploy Previews and other branch builds use their Netlify URLs. Styles and scripts use same-origin paths. Keep `public/` and `resources/_gen/` out of Git.


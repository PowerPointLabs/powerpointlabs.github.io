# PowerPointLabs website

This repository preserves the website and user guide for PowerPointLabs, a discontinued PowerPoint add-in.

## Run locally

Install Ruby and Bundler, then run:

```sh
bundle install
bundle exec jekyll serve
```

Open <http://localhost:4000/>. Jekyll rebuilds the site when source files change. To build without starting a server, run `bundle exec jekyll build`.

## GitHub Pages

This repository is named `powerpointlabs.github.io`, so the intended address is <https://powerpointlabs.github.io/>. After changes are committed and pushed, enable GitHub Pages in the repository settings, select **Deploy from a branch**, and choose the branch and `/ (root)` folder containing the site. GitHub will build the site using its supported Jekyll dependencies.

The stylesheet is `css/main.scss`; Jekyll compiles it to `css/main.css`. The documentation is in `_docs`. If the site is hosted under a project subpath instead, set `baseurl` in `_config.yml` to that path.

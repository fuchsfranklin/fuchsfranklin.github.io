# fuchsfranklin.github.io

Source for my website at [fuchsfranklin.github.io](https://fuchsfranklin.github.io): CV, project write-ups and the occasional long post.

It's a Jekyll site built on the [Academic Pages](https://github.com/academicpages/academicpages.github.io) template, which is a fork of Michael Rose's [Minimal Mistakes](https://mademistakes.com/work/minimal-mistakes-jekyll-theme/) theme (MIT license, see `LICENSE`). A GitHub Actions workflow builds and deploys it on every push to `master`.

## Where things are

```
_pages/       About, CV, archive pages
_portfolio/   one file per project
_posts/       blog posts
files/blog/   code that goes with the posts
images/       figures and the profile photo
```

## Running it locally

```
bundle install
bundle exec jekyll serve
```

Then open http://localhost:4000.

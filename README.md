# sovagos.github.io

Personal website of Sándor Sóvágó, built with [Jekyll](https://jekyllrb.com/) and hosted on GitHub Pages: https://sovagos.github.io

## Where to edit what

| To change... | Edit |
|---|---|
| Home page text and photo | `index.md` |
| Papers, abstracts, co-authors, media links | `_data/research.yml` (the Research page is generated from it) |
| CV | `cv.md` |
| Teaching | `teaching.md` |
| Policy work | `policy.md` |
| Contact and profile links | `contact.md` (and the footer in `_includes/footer.html`) |
| Order or names of the top menu links | `_data/navigation.yml` |
| Colours, fonts, layout | `css/main.scss` |
| Site description, link-preview image | `_config.yml` |

### Adding a paper

Add an entry to `_data/research.yml` under `publications`, `working_papers` or `book_chapters`. Only `title` is required; `url`, `status`, `venue`, `year`, `authors`, `abstract` and `media` are optional. The comments at the top of that file describe each field.

## Local preview

Option A, with Docker (nothing to install besides Docker Desktop):

```
docker run --rm -v "$PWD":/srv/jekyll -v jekyll-gems:/usr/local/bundle -w /srv/jekyll -p 4000:4000 ruby:3.3 \
  bash -c "bundle install && bundle exec jekyll serve --host 0.0.0.0"
```

Option B, with a local Ruby 3.x: `bundle install && bundle exec jekyll serve`.

Then open http://localhost:4000.

## Credits

Originally based on the [workshop-template](https://github.com/evanwill/workshop-template) by [Evan Will](https://github.com/evanwill), licensed [cc-by-sa](https://creativecommons.org/licenses/by-sa/4.0/).

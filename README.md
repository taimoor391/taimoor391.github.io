# taimoormalik.github.io

Personal blog, built with Jekyll and hosted on GitHub Pages.

## Writing a new post

1. Add a file to `_posts/` named `YYYY-MM-DD-some-title.md`.
2. Give it front matter and your text:

   ```markdown
   ---
   title: "Your Title"
   ---
   Your thought here.
   ```

3. Commit and push to `main`. GitHub Pages rebuilds the site automatically within a minute or two.

## Local preview (optional)

Requires Ruby + Bundler.

```bash
bundle init
bundle add jekyll
bundle exec jekyll serve
```

Then open http://localhost:4000.

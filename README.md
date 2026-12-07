# Ferran Vidal-Codina

My portfolio is at [ferranvidal.github.io](https://ferranvidal.github.io). It runs on Jekyll with the [al-folio](https://github.com/alshedivat/al-folio) theme.

## Local preview

Use Ruby 3.3 with Bundler and Node.js 20. Run these commands from the repository root. If this checkout has a `.ruby-env` directory, run `export PATH="$PWD/.ruby-env/bin:$PATH"` first.

```bash
bundle install
npm ci
bundle exec jekyll serve --host 127.0.0.1 --port 4001 --livereload
```

Open [http://127.0.0.1:4001/](http://127.0.0.1:4001/). Keep the terminal running. Jekyll rebuilds the site and refreshes your browser as you save changes.

## Deployment

Commit your changes on `main`, then push. GitHub Actions builds the site and publishes it from `gh-pages`.

```bash
git push origin main
```

To deploy the current `main` again, run the workflow manually with the GitHub CLI.

```bash
gh workflow run deploy.yml --ref main
```

Check the result in [GitHub Actions](https://github.com/ferranvidal/ferranvidal.github.io/actions/workflows/deploy.yml).

# evo-dev-solutions.github.io

The public website of Evo Dev Solutions: the studio site at <https://evo-dev-solutions.github.io/> and every live product under its own path, for example <https://evo-dev-solutions.github.io/algoverse/>.

This repository holds no site code. Its workflow (`.github/workflows/deploy.yml`) checks out [evo-dev-solutions/evo-dev-solutions](https://github.com/evo-dev-solutions/evo-dev-solutions) on `main`, builds the studio site and each live product from its own `main` branch (`npm run build`), checks the pages, and publishes the result to GitHub Pages.

Deploy again at any time:

```bash
gh workflow run deploy.yml -R evo-dev-solutions/evo-dev-solutions.github.io
```

It also runs on every push here and every two hours.

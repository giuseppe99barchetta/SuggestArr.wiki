# Contributing

The full guide is [CONTRIBUTING.md](https://github.com/giuseppe99barchetta/SuggestArr/blob/main/CONTRIBUTING.md). Please also follow the [Code of Conduct](https://github.com/giuseppe99barchetta/SuggestArr/blob/main/CODE_OF_CONDUCT.md).

1. Report bugs or propose features in a [GitHub issue](https://github.com/giuseppe99barchetta/SuggestArr/issues).
2. Fork the repository and create your branch from **`nightly`**.
3. Add tests for new code (backend: `cd api_service && python -m pytest`).
4. Update the docs when behavior or setup changes.
5. Open a pull request with a clear description. CI runs on PRs to `nightly` and `main`.

Frontend (Vue + Tailwind): use the theme colors and shared `.ui-*` classes, and run `cd client && npm run lint:styles`. Dev image: `docker build . -f ./docker/Dockerfile --target dev --tag suggestarr:nightly`.

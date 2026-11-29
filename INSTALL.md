# Install

1. Extract this ZIP.
2. Replace the `README.md` in your `Sufi065/Sufi065` repository with this one.
3. Copy `.github/workflows/snake.yml` into the same path in your repository.
4. Commit and push both files.
5. Open the repository's **Actions** tab and run **Generate contribution snake** once.
6. After it succeeds, the snake image will appear. The workflow also runs daily.

Run these commands from your existing profile repository folder after copying the files:

```bash
git add README.md .github/workflows/snake.yml
git commit -m "Refresh anime-inspired GitHub profile"
git push origin main
```

If a rebase is still in progress, finish or abort it before committing. Do not force-push.

GitHub README files cannot execute custom JavaScript or CSS. This design uses animated SVG services and a GitHub Actions-generated contribution animation. External image/stat services may occasionally be unavailable.

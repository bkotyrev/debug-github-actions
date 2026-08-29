# Отчет об отладке CI/CD для GitHub Actions

## Локальные проверки

```shell
node --version

# v26.7.0

npm ci && npm run verify

# ✔ orderedPair sorts two numbers ascending (1.9261ms)
# ✔ sum adds two numbers (1.1326ms)
# ✔ sum handles negative values (0.2403ms)
# ℹ tests 3
# ℹ suites 0
# ℹ pass 3
# ℹ fail 0
# ℹ cancelled 0
# ℹ skipped 0
# ℹ todo 0
# ℹ duration_ms 211.8452

git init -b main
git status
git add .
git commit -m "chore: initialize CI/CD lab"

git remote add origin git@github.com:bkotyrev/debug-github-actions.git
git branch -M main
git push -u origin main

git switch -c fix/ci-pipeline
```
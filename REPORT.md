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

## Что изменено

### Ошибка 1 — кэш npm

- Лог: `Some specified paths were not resolved, unable to cache dependencies.`
- Гипотеза: в `cache-dependency-path` указан несуществующий `package-locks.json`.
- Правка: исправлен путь на `package-lock.json` в шаге `Setup Node.js`.
- Перезапуск: кэш настроился, pipeline перешёл к проверке lint.

### Ошибка 2 — команда линтера

- Лог: `npm error Missing script: "lint:ci"`.
- Гипотеза: в `package.json` есть `lint`, но нет `lint:ci`.
- Правка: заменен `npm run lint:ci` на `npm run lint` в шаге `Run lint`.
- Перезапуск: lint, тесты и build прошли; ошибка возникла на smoke-проверке.

### Ошибка 3 — smoke-проверка

- Лог: `Cannot find module .../dist/main.js`.
- Гипотеза: сборка создаёт `dist/index.js`, а не `dist/main.js`.
- Правка: заменил `node dist/main.js` на `node dist/index.js`.
- Перезапуск: job `CI` завершился успешно, артефакт `web-dist` загружен.

## Как проверено

Локальный Node.js `v26.7.0` и npm `11.19.0`. Команда `npm ci && npm run verify` прошла без ошибок: lint, 3 теста и build успешны.

После каждой правки сделан commit и push в ветку ci-pipeline c PR, затем проверка статусов выполнения GitHub Actions.

## Какие ограничения остались

- `CD (staging)` не запускается в PR, поскольку по условию разрешается только при `push` в `main`.
- GitHub Actions показывает предупреждение о Node.js 20; оно не влияет на успешный результат CI.

## Самопроверка

- Первопричины определены именно по логам, а не по `exit code`.
- Исправлены путь к lock-файлу, имя npm-скрипта и путь к entry point сборки.
- После каждой правки workflow перезапускался в PR.
- Порядок CI воспроизводим: checkout → Node/cache → install → lint → tests → build → smoke check → artifact.
- Локальная и CI-проверка согласованы; бизнес-логика `src/` и `test/` не изменялась.
# panel-actions

Общий GitHub Actions workflow выпуска версии продукта для панели https://projects.alspio.com.
Правила для самого продукта: https://projects.alspio.com/docs.md

## Подключение

`.github/workflows/release.yml` в репозитории продукта:

```yaml
name: release
on:
  push:
    tags: ["v*"]
  pull_request:
jobs:
  release:
    uses: danbeldev/panel-actions/.github/workflows/release.yml@v1
    with:
      images: |
        [{"name": "sync-web", "context": "./web"},
         {"name": "sync-api", "context": "./api"}]
    secrets:
      REGISTRY_PASSWORD: ${{ secrets.REGISTRY_PASSWORD }}
      PANEL_PUBLISH_KEY: ${{ secrets.PANEL_PUBLISH_KEY }}
```

| Поле образа | Значение |
|---|---|
| `name` | имя в реестре: `<код продукта>-<часть>` |
| `context` | папка сборки |
| `dockerfile` | необязательно, по умолчанию `<context>/Dockerfile` |
| `build-args` | необязательно; `VERSION` передаётся всегда |

Другие входы: `compose` (по умолчанию `deploy/compose.yml`), `fields`, `registry`.

Переменные продукта описываются в `deploy/fields.json` и заводятся в панели при выпуске версии;
формат — в [инструкции](https://projects.alspio.com/docs.md). Без этого файла шаг пропускается.

## Выпуск

```sh
git tag -a v1.4.0 -m "Что изменилось"
git push origin v1.4.0
```

Описание тега попадает в «Что нового». Версия появится на странице продукта и никуда не
разворачивается сама. Без тега (например, в pull request) только проверка и сборка.

## Изменение workflow

Проекты ссылаются на тег `v1`. После правки дождитесь успешного `selftest` и передвиньте тег:

```sh
git tag -f v1 && git push -f origin v1
```

Несовместимые изменения выпускайте тегом `v2`.

## Тесты одновременно со сборкой (`v1.1`)

По умолчанию (`mode: all`) всё идёт подряд. Чтобы не ждать тесты перед сборкой образов, вызовите workflow
дважды: `mode: build` рядом со своим заданием тестов и `mode: publish` с `needs: [test, build]`. Тогда версия
появится в панели, только если прошли и тесты, и сборка. Пример — `release.yml` в `asurso-sync`.
Тег `v1.1` добавлен отдельно; `v1` остаётся прежним.

# Documentation CI/CD Pipeline

Цей документ описує автоматизований процес (pipeline) збірки та публікації документації.

## 1. Артефакти
* **Сайт документації:** генерація через MkDocs (інструкції, архітектура).
* **API документація:** генерація статичного Swagger UI на основі `openapi.yaml`.
* **UI документація:** генерація статичної збірки Storybook.

## 2. Тригери
* **Push у гілку `feature/*`**: Виконується лише валідація Markdown (Lint) та перевірка OpenAPI схеми. Публікація не відбувається.
* **Merge у гілку `main`**: Повний цикл — валідація, збірка всіх артефактів та публікація на хостинг.

## 3. Послідовність кроків (GitHub Actions)
1. `Validation:` Запуск `spectral lint docs/api/openapi.yaml` та `markdownlint docs/`.
2. `Build System Docs:` Виконання `mkdocs build`.
3. `Build API Docs:` Генерація HTML зі Swagger CLI.
4. `Build UI Docs:` Виконання `npm run build-storybook`.
5. `Publish:` Розгортання згенерованих файлів на GitHub Pages.

## 4. Версіонування
* Версія документації жорстко прив'язана до версії API (Semantic Versioning).
* Зміни, що порушують зворотну сумісність (Breaking Changes), вимагають створення нової мажорної гілки документації (напр., `/v2/`).
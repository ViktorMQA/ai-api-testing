# API regression: Swagger Petstore

Колекція перевіряє публічний [Swagger Petstore](https://petstore3.swagger.io/): створення пета, читання, оновлення, повторне читання, видалення і перевірку, що запис зник.

Базовий URL задано змінною колекції `baseUrl`: `https://petstore3.swagger.io/api/v3`. Перед першим запитом кожного запуску скрипт створює новий `petId`. Фіксованих ідентифікаторів у колекції немає. Останні два запити видаляють створеного пета і перевіряють, що його більше немає.

## Запуск

Потрібен Node.js 20.

```bash
npx --yes newman@6 run collections/petstore-collection.json
```

Папки `results/` і `reports/` залишені для локальних звітів. У git вони порожні.

## Звіт на GitHub Pages

Workflow `API regression (Newman)` на гілці `main` будує HTML-звіт через `newman-reporter-htmlextra` і публікує його на GitHub Pages, навіть якщо частина assertions падає:

https://viktormqa.github.io/ai-api-testing/

JSON- і HTML-звіти також зберігаються як артефакти запуску.

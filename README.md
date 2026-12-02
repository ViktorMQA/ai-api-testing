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

## Щотижневий запуск

Щопонеділка о 07:00 UTC workflow перевіряє Jira на `https://viktormuzikatester.atlassian.net`. Newman запускається лише тоді, коли в проєкті `SCRUM` є тікети з лейблом `api-testing` у статусі `Ready for QA`.

Push у `main` і звичайний ручний запуск виконують регресію без перевірки Jira. Ручний запуск із прапорцем `jira_gate` перевіряє Jira так само, як розклад.

Для розкладу потрібні секрети `JIRA_EMAIL` і `JIRA_API_TOKEN`. У `JIRA_EMAIL` має бути адреса входу в Atlassian: `viktor.muzika.tester@gmail.com`. Без цих секретів запланований запуск завершується помилкою, а не пропускається. HTML-звіт публікується лише якщо Newman справді виконувався.

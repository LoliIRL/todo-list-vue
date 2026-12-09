# To-Do List на Vue 3 (Pinia и Router)

**Автор:** Киселев Максим
**Группа:** ФИТ-241
**GitHub:** [@LoliIRL](https://github.com/LoliIRL)

**Node.js:** v24.21.0

## Запуск
```bash
npm ci
npm run dev
```

## Сборка

```bash
npm run build
npm run preview
```

## Деплой (GitHub Pages)

**Ссылка на приложение:** https://loliirl.github.io/todo-list-vue/

1. **Settings → Pages → Build and deployment → Source** — выбрать **GitHub Actions**
   (режим «Deploy from a branch» для Vite-проекта не подходит: он отдаёт исходники, а не собранный `dist`).
2. Сделать push в ветку `lab-7` либо запустить workflow «Build and publish To-Do» вручную
   на вкладке **Actions** (`workflow_dispatch`).
3. Workflow `.github/workflows/ci.yaml` выполнит `npm ci && npm run build` и опубликует папку `dist`.

В `vite.config.js` задан `base: '/todo-list-vue/'`, а роутер использует hash-историю (`#/login`),
поэтому приложение корректно работает в подпапке GitHub Pages.

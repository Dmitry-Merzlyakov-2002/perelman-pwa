# Живая математика — PWA-галерея

Статическое веб-приложение без Service Worker (без офлайн-режима) + `manifest.webmanifest` для иконки на «Домой».

## Структура
```
perelman_pwa/
├─ .github/workflows/pages.yml      # публикация public/ на GitHub Pages
├─ README.md
└─ public/                          # корень сайта
   ├─ index.html
   ├─ manifest.webmanifest
   ├─ .nojekyll
   ├─ css/app.css
   ├─ js/app.js
   ├─ icons/ (icon-192, icon-512, icon-maskable-512, apple-touch-icon, favicon-32)
   └─ data/perelman/               # ← сюда кладёте результат build_perelman_app_data.py
      ├─ app_data.json
      ├─ audit_tasks.json          # приложению не нужен, можно не публиковать
      └─ images/
```

## Запуск локально (Windows)
cmd:
    cd /d C:\path\to\perelman_pwa\public
    py -3 -m http.server 8080

PowerShell:
    Set-Location C:\path\to\perelman_pwa\public
    py -3 -m http.server 8080

Откройте http://localhost:8080 . Для проверки с телефона в той же Wi-Fi сети:
    ipconfig
    py -3 -m http.server 8080 --bind 0.0.0.0
и откройте http://<IPv4-адрес-ПК>:8080 (при запросе разрешите Python доступ в брандмауэре).

## Публикация на GitHub Pages
    git init
    git add .
    git commit -m "Живая математика PWA"
    git branch -M main
    git remote add origin https://github.com/<user>/<repo>.git
    git push -u origin main
В репозитории: Settings → Pages → Source: **GitHub Actions**. Адрес: https://<user>.github.io/<repo>/
Все пути относительные, маршрутизация по `#`, поэтому подпапка репозитория не мешает.

## Добавление на экран «Домой»
- iPhone (Safari): «Поделиться» → «На экран Домой».
- Samsung (Chrome / Samsung Internet): меню ⋮ → «Добавить на главный экран / Установить».

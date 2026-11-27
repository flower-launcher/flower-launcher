# Сайт Flower Launcher (Firebase Hosting)

## Выложить сайт бесплатно на серверах Google
1. Зайдите на https://console.firebase.google.com под Google-аккаунтом, нажмите «Создать проект» (название любое, Google Analytics можно выключить). Банковская карта не нужна.
2. Установите инструменты (нужен Node.js): `npm install -g firebase-tools`
3. В папке с этим сайтом выполните: `firebase login`
4. Затем `firebase init hosting`. Ответы: выберите «Use an existing project» и свой проект; public directory: `public`; single-page app: `No`; автосборки GitHub: `No`; перезаписывать `public/index.html`: `No`.
5. `firebase deploy` — сайт появится на адресе вида `https://название-проекта.web.app`.

Обновить сайт после правок: снова `firebase deploy`.

## Ссылка на скачивание
В конце `public/index.html` найдите `var DOWNLOAD_URL = ""` и вставьте ссылку на установщик. Файл установщика (~80 МБ) лучше выложить на GitHub Releases или Google Диск: на бесплатном Firebase лимит 360 МБ трафика в день.

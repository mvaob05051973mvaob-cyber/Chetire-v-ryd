# Четыре в ряд — Android-приложение

Игра против компьютера (3 уровня сложности, салют и звук при победе).
Код игры — один файл `www/index.html`. APK собирается автоматически на GitHub.

## Как получить APK

1. Создайте на github.com новый репозиторий (например, `connect-four`).
2. Загрузите в него все файлы из этого архива (включая папку `.github`).
   Проще всего: **Add file → Upload files**, перетащить содержимое папки.
3. Откройте вкладку **Actions** → запустится сборка **Build APK**
   (или нажмите **Run workflow** вручную). Сборка идёт 3–5 минут.
4. Когда сборка станет зелёной, откройте её и внизу в разделе **Artifacts**
   скачайте `connect-four-apk` — внутри файл `app-debug.apk`.
5. Перенесите APK на телефон и установите
   (может понадобиться разрешить установку из неизвестных источников).

## Сборка на своём компьютере

```bash
npm install
npx cap add android
npx cap sync android
cd android && ./gradlew assembleDebug
```

APK: `android/app/build/outputs/apk/debug/app-debug.apk`

Нужны Node.js 20+ и JDK 21.

## Для Google Play

Debug-APK подходит для установки на свои устройства. Для публикации в Google Play
нужна подписанная release-сборка (AAB): сменить `appId` в `capacitor.config.json`
на свой, создать ключ подписи и собрать `./gradlew bundleRelease`.

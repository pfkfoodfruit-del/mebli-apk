# Конструктор меблів: збірка APK

## Спосіб 1. Без Android Studio (через GitHub, безкоштовно)
1. Створіть обліковий запис на github.com і новий репозиторій (кнопка New).
2. Завантажте в нього весь вміст цієї папки (Add file → Upload files). Папка .github має потрапити в репозиторій.
3. Відкрийте вкладку Actions → Build APK → Run workflow.
4. Через 5–10 хвилин відкрийте завершений запуск і внизу, в Artifacts, завантажте mebli-apk. Усередині буде app-debug.apk.
5. Перекиньте файл на телефон, відкрийте його й дозвольте встановлення з невідомих джерел.

## Спосіб 2. На комп'ютері
Потрібні Node.js 20 і Android Studio (з JDK 17).
npm install
npx cap add android
Додайте в android/app/src/main/AndroidManifest.xml перед <application рядок:
<uses-permission android:name="android.permission.CAMERA" />
npx cap sync android
npx cap open android
В Android Studio: Build → Build APK(s).

## Примітки
Це debug-збірка для особистого користування. Для Google Play потрібен підписаний release-збірка.
Щоб змінити застосунок, редагуйте www/index.html і збирайте знову.

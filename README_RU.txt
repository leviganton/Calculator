КАЛЬКУЛЯТОР ДЛЯ ANDROID — СБОРКА APK В ОБЛАКЕ

В проект добавлен GitHub Actions workflow: .github/workflows/android-apk.yml.
Он автоматически соберёт APK в облаке GitHub и сохранит его как артефакт.

КАК ПОЛУЧИТЬ APK БЕЗ СВОЕГО КОМПЬЮТЕРА

1. Войдите или зарегистрируйтесь на https://github.com
2. Создайте новый репозиторий (например, calculator-android).
   Для простоты можно сделать его Public.
3. Нажмите Add file -> Upload files.
4. Распакуйте этот ZIP и загрузите ВСЁ содержимое папки проекта,
   включая скрытую папку .github и файл workflow внутри неё.
   Важно: на GitHub в корне репозитория должны быть settings.gradle,
   build.gradle, папка app и папка .github.
5. Нажмите Commit changes.
6. Откройте вкладку Actions в репозитории.
7. Выберите задачу "Build Android APK" и откройте последний запуск.
8. Когда статус станет зелёным (Success), прокрутите вниз до Artifacts.
9. Скачайте Calculator-APK.zip и распакуйте его.
10. Внутри будет app-debug.apk. Перенесите файл на Android и откройте его.
    Если Android спросит, разрешите установку приложений из этого источника.

ПОВТОРНАЯ СБОРКА
Вкладка Actions -> Build Android APK -> Run workflow.

ПОДПИСЬ
Этот workflow создаёт debug APK, подписанный debug-ключом автоматически.
Для личной установки и тестирования этого достаточно. Для публикации
в Google Play понадобится отдельная release-сборка с собственным keystore.

Требования проекта: Android 6.0+ (minSdk 23), Java 17, Gradle 8.9,
Android Gradle Plugin 8.7.3.

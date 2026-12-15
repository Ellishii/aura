AURA: Android-проект (Capacitor) с версией приложения v3.

СПОСОБ 1. БЕЗ УСТАНОВКИ ПРОГРАММ (GitHub, бесплатно):
1. Зарегистрируйся на github.com, нажми New repository, назови aura, создай (Public или Private).
2. Нажми "uploading an existing file" и перетащи ВСЁ содержимое этой папки (папки android, www, .github и файлы). Если .github не перетащилась (скрытая папка), создай файл вручную: Add file > Create new file, имя .github/workflows/apk.yml, вставь содержимое из этого архива. Нажми Commit.
3. Открой вкладку Actions. Сборка запустится сама (5-10 минут). Когда появится зелёная галочка, открой запуск и внизу в разделе Artifacts скачай aura-apk.
4. Внутри zip лежит app-debug.apk. Отправь его на Android-телефон и установи (разреши установку из неизвестных источников).

СПОСОБ 2. ANDROID STUDIO (Windows):
1. Установи свежий Android Studio.
2. File > Open, выбери папку "android" из этого архива. Дождись Gradle Sync (первый раз 5-15 минут, нужен интернет).
3. Эмулятор: Tools > Device Manager > Create Device (Pixel 7) > Run.
4. APK: Build > Build Bundle(s) / APK(s) > Build APK(s). Файл: android/app/build/outputs/apk/debug/app-debug.apk.

КАК ОБНОВИТЬ ПРИЛОЖЕНИЕ ПОСЛЕ ПРАВОК:
Замени www/index.html и android/app/src/main/assets/public/index.html новой версией веб-файла и собери заново.

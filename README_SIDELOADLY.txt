===================================================================
  SysAdminPrep iOS — Сборка IPA на GitHub Actions + Sideloadly
===================================================================

ИНСТРУКЦИЯ ПО СБОРКЕ И УСТАНОВКЕ НА IPHONE:

1. Создайте новый репозиторий на GitHub (можно приватный).
2. Распакуйте этот архив и загрузите ВСЕ файлы в корень репозитория
   (включая скрытую папку .github/workflows/build-ipa.yml).
   Удобнее всего через Git:
     git init
     git add .
     git commit -m "Initial commit"
     git branch -M main
     git remote add origin https://github.com/<ВАШ_НИК>/<РЕПО>.git
     git push -u origin main
3. Перейдите на GitHub во вкладку «Actions» -> выберите «Build iOS IPA».
   Сборка запустится автоматически (или нажмите «Run workflow»).
4. Через 2–3 минуты откройте завершённую сборку и внизу в разделе
   «Artifacts» скачайте файл «SysAdminPrep-IPA» (внутри будет SysAdminPrep.ipa).
5. Подключите iPhone к ПК по кабелю, откройте Sideloadly:
   - Перетащите SysAdminPrep.ipa в окно Sideloadly.
   - Введите ваш Apple ID и нажмите «Start».
6. На iPhone откройте: Настройки -> Основные -> VPN и управление устройством
   -> выберите свой Apple ID -> «Доверять».

Готово! Приложение работает полностью офлайн, прогресс сохраняется
внутри iPhone, копирование команд работает нативно через буфер iOS.

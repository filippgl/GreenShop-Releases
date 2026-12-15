## Одно прохождение на Switch и ПК

GreenAgent 1.2.2 умеет переносить прогресс между Nintendo Switch с UltraNX и Steam на Windows через ваш Google Диск. GreenAgent NX 0.2.7 — первая публичная тестовая сборка для Switch. На Steam Deck игры Steam по-прежнему используют Steam Cloud.

**[Скачать GreenShop Setup 2.0.0 для Windows](https://github.com/filippgl/GreenShop-Releases/releases/download/greenagent-stable/GreenShop-Setup.exe)** · [Только GreenAgent 1.2.2](https://github.com/filippgl/GreenShop-Releases/releases/download/greenagent-stable/GreenAgent-1.2.2.exe) · [Файлы для SD-карты](https://github.com/filippgl/GreenShop-Releases/releases/download/greenagent-stable/GreenAgentNX-0.2.7.zip)

### Что нового

- Выберите в мастере ПК, Nintendo Switch, Steam Deck или любое сочетание устройств. В комплекте версия GreenShop 0.10.2 для Deck.
- GreenAgent находит игры Steam и показывает подключения в разделе «Устройства». На Switch доступны история копий, восстановление с SD-карты и оверлей Ultrahand.
- Для Vampire Crawlers и Slay the Spire реализовано преобразование форматов. В Steam проверены загрузка деревни и история двух забегов. В обратном направлении проверено совпадение файлов на консоли. Загрузку этих версий в самих играх на Switch ещё предстоит подтвердить.
- В каталоге 70 сопоставлений. Для остальных игр совместимость зависит от формата, версии и DLC. Незавершённые забеги Slay the Spire пока не переносятся.

### Первый запуск

1. Сделайте независимую копию прогресса. Если GreenAgent уже работает, дождитесь окончания сверки и выберите «Выход» в трее. Для обновления только агента можно воспользоваться «Настройки» → «Проверить обновления».
2. Подключите ПК и Switch к одной домашней сети. На консоли откройте FTP-сервер DBI в режиме «Просмотр SD карты». В установщике выберите ПК, Switch и «Один вход в Google Диск». Подтвердите доступ в браузере.
3. Закройте DBI, запустите GreenAgent NX и нажмите X. Введите код сопряжения из мастера. Автозагрузка фоновой службы по умолчанию отключена. Первую сверку запустите в приложении.
4. На ПК откройте карточку игры и проверьте перенос в обе стороны. Закрывайте игру и дожидайтесь окончания сверки, прежде чем продолжать на другом устройстве. После проверки загрузки в обеих играх можно включить автоперенос.

**Важно.** Автоматическое резервирование на Switch и перенос между платформами включаются отдельно. Steam может принять локальный сейв без окна выбора. При конфликте проверьте обе версии перед заменой. При ручной установке ZIP для привязки Google Диска используйте мастер на ПК.

![Выбор устройств в мастере](https://raw.githubusercontent.com/filippgl/GreenShop-Releases/main/docs/agent-1.2.2/Setup.png)

![Карточка сохранений GreenAgent NX](https://raw.githubusercontent.com/filippgl/GreenShop-Releases/main/docs/agent-1.2.2/NX.png)

![Устройства в GreenAgent](https://raw.githubusercontent.com/filippgl/GreenShop-Releases/main/docs/agent-1.2.2/Devices.png)

На скриншотах показаны демонстрационные профили. Файл GreenAgent-update.json используется встроенным обновлением. Контрольные суммы находятся в SHA256SUMS.txt.

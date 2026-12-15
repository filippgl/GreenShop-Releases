# GreenShop для Steam Deck

Официальный канал подписанных обновлений GreenShop.

## GreenAgent для ПК и Nintendo Switch

[GreenAgent 1.2.2, GreenAgent NX 0.2.7 и GreenShop Setup 2.0.0](https://github.com/filippgl/GreenShop-Releases/releases/tag/greenagent-stable) позволяют подключить ПК, Steam Deck и Switch к одному Google Диску. Для Nintendo Switch нужна UltraNX. Перед включением переноса между платформами проверьте свои сохранения в обеих играх.

[Установка, совместимость и скриншоты](docs/agent-1.2.2/README.md)

## Обновление магазина на Steam Deck

В [последнем выпуске](https://github.com/filippgl/GreenShop-Releases/releases/latest) доступен пакет `GreenShop-update.gsp`. GreenShop 0.7.0 и новее проверяет этот канал раз в сутки. Для ручной проверки откройте «Меню» → «Обновление GreenShop».

Если магазин уже установлен, пакет можно сохранить в `~/Downloads/GreenShop-update.gsp` и нажать «Проверить обновления». Перед установкой приложение проверяет подпись Ed25519 и номер версии. Обновление дожидается завершения активных задач.

В пакет входят приложение, справочные данные каталогов и дополнительный плагин Decky. Игры, сохранения и настройки пользователей не публикуются. Используйте только файлы, на которые у вас есть права. Подпись пакета GreenShop не подтверждает безопасность файлов из внешних каталогов.

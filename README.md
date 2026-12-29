# GlassRust для LG webOS

Тестовое нативное приложение для ARM. Работает отдельно от системного Home. Сборка 0.2.0 прошла проверку упаковки и отрисовки на Linux. Проверка на физическом телевизоре ещё не проводилась.

## Установка через Glasshouse

1. В [Glasshouse](https://github.com/rorygallagher2024/glasshouse/blob/main/docs/dashboard/apps.md) откройте **Apps → Catalog → Other app catalogs**.
2. Вставьте адрес ниже и нажмите **Add catalog**.
3. Найдите **GlassRust**, выберите **Install** и затем **Launch** в разделе **Installed**.

```text
https://github.com/Chame1eon90/GlassRust-Releases
```

[Прямой адрес каталога](https://raw.githubusercontent.com/Chame1eon90/GlassRust-Releases/main/repo.json) · [Скачать IPK вручную](https://github.com/Chame1eon90/GlassRust-Releases/releases/latest)

Оставьте каталог подключённым, чтобы Glasshouse проверял новые версии. Установку обновлений подтверждайте в Glasshouse. Для каталога не нужен токен GitHub.

Влево и вправо выбирают плитку, вверх и вниз перемещают фокус между рядами. OK открывает плитку, Назад закрывает папку или GlassRust. Оформление задаётся в Glasshouse Home.

Версия 0.2.0 использует локальный сервер установленного Glasshouse для каталога и значков. При недоступном API остаётся список приложений webOS и резервные логотипы. Для IPTV нужен установленный проигрыватель Glasshouse. Перенос на Rust продолжается.

В основе проекта — [Luma](https://github.com/ecklf/lg-luma) и [Glasshouse](https://github.com/rorygallagher2024/glasshouse). Лицензии и атрибуции включены в IPK.

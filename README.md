# GlassRust для LG webOS

Тестовое нативное приложение для ARM. Работает отдельно от системного Home. Сборка 0.2.1 прошла проверку упаковки и отрисовки на Linux. Видимость значка на физическом телевизоре ещё предстоит проверить.

## Установка через Glasshouse

1. В [Glasshouse](https://github.com/rorygallagher2024/glasshouse/blob/main/docs/dashboard/apps.md) откройте **Apps → Catalog → Other app catalogs**.
2. Вставьте адрес ниже и нажмите **Add catalog**.
3. Найдите **GlassRust**, выберите **Install** и затем **Launch** в разделе **Installed**.

```text
https://github.com/Chame1eon90/GlassRust-Releases
```

[Прямой адрес каталога](https://raw.githubusercontent.com/Chame1eon90/GlassRust-Releases/main/repo.json) · [Скачать IPK вручную](https://github.com/Chame1eon90/GlassRust-Releases/releases/latest)

Если каталог уже подключён, откройте **Apps → Catalog → GlassRust** и подтвердите обновление до 0.2.1. Удалять предыдущую версию не нужно.

## Где найти настройки

![Значок GlassRust](https://github.com/Chame1eon90/GlassRust-Releases/releases/download/v0.2.1/app-icon-large.png)

Ищите белый дом с бирюзовой крышей. Если плитка отсутствует, откройте в Glasshouse **Apps → Installed → GlassRust → Launch**. В первом ряду GlassRust нажмите **↑** и **OK** или выберите кнопку **Настройки** указателем. В разделе «Плитка GlassRust» отдельно показаны сведения от webOS и Glasshouse. «Нет данных» означает, что приложение не получило ответ для проверки.

Если плитка скрыта в Glasshouse, проверьте в **Home → Apps** группы **Hidden** и **More apps**. Для возврата плитки в ряд выберите **Shown**. Для каталога не нужен токен GitHub.

Влево и вправо выбирают плитку, вверх и вниз перемещают фокус между рядами. OK открывает плитку, Назад закрывает папку или GlassRust. Оформление задаётся в Glasshouse Home.

Версия 0.2.1 использует локальный сервер установленного Glasshouse для каталога и значков. При недоступном API остаётся список приложений webOS и резервные логотипы. Для IPTV нужен установленный проигрыватель Glasshouse. Перенос на Rust продолжается.

В основе проекта — [Luma](https://github.com/ecklf/lg-luma) и [Glasshouse](https://github.com/rorygallagher2024/glasshouse). Лицензии и атрибуции включены в IPK.

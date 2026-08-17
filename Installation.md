# Installation

## Требования

- Ядро: **Paper**, Spigot или Purpur
- Minecraft: **1.16.5 – 26.2** (один и тот же jar)
- Java: та, которой запущен сервер
- Folia: **не поддерживается** в 1.0

## Шаги

1. Скачай `LagWarden-Lite-….jar` со страницы Releases.
2. Положи файл в папку `plugins` сервера.
3. Перезапусти сервер (не `/reload`).
4. В консоли должно быть: LagWarden enabled.
5. Зайди в игру с OP и напиши `/lag`.

Появятся файлы: `plugins/LagWarden/config.yml`, `messages_ru.yml`, `messages_en.yml`.

Язык: в `config.yml` поставь `language: ru` или `language: en`, затем `/lag reload`.

## Права

По умолчанию команды только у операторов.

LuckPerms: `lp user Ник permission set lagwarden.admin true`

## Обновление

Замени jar, перезапусти сервер. Старый `config.yml` не затирается. `/lag reload` снимает все троттлинги.
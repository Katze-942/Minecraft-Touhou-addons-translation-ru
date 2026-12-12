# Touhou RU

Русский ресурспак для нашей сборки Minecraft Java 1.21.1 на NeoForge. Можно использовать и с частью модов из списка.

| Мод | Версия | Что переведено |
| --- | --- | --- |
| [Maid Restaurant](https://modrinth.com/mod/maid-restaurant/version/bCA36d5q) | 0.5.5 | 113 строк и 15 статей книги «Кушать подано!» для Patchouli |
| [Maid Sophisticated Compat](https://modrinth.com/mod/maid-sophisticated-compat/version/887PO7Me) | 0.2.0-alpha | 12 строк об обмене опытом |
| [Maid Useful Task](https://modrinth.com/mod/maid-useful-task/version/Dzmtc4cF) | 1.4.2 | 17 строк о задачах и управлении транспортом |
| [Spice of Life: Maid](https://modrinth.com/mod/spice-of-life-maid/version/5ckZXh72) | 1.1.1 | 19 строк о питании и бонусах |
| [Touhou Little Maid](https://modrinth.com/mod/touhou-little-maid/version/OWz8ZVwo) | 1.5.4 | 4 недостающие строки настроек ИИ. Остальной перевод берётся из мода |

## Установка

1. Положите `Touhou-RU-1.21.1.zip` в папку `resourcepacks` своей сборки. Распаковывать архив не нужно.
2. В настройках Minecraft выберите русский язык и включите пак в разделе «Наборы ресурсов». Переместите его выше других паков с переводами этих модов.

## Обновление перевода

Строки интерфейса лежат в `assets/<мод>/lang/ru_ru.json`, книга — в `assets/maid_restaurant/patchouli_books/your_maid_serves/ru_ru/`. При правке сохраняйте подстановки `%s`, `%d`, коды цвета и ссылки Patchouli.

Чтобы пересобрать ZIP, выполните в корне проекта

```sh
zip -X -FS -r Touhou-RU-1.21.1.zip pack.mcmeta assets
```

## Сервер

- [ ] Подключить ZIP как серверный ресурспак на Roman и проверить загрузку у обоих игроков.

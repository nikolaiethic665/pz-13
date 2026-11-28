# ПЗ 13. Подключение локальных шрифтов через @font-face

[Демонстрация](https://nikolaiethic665.github.io/pz-13/) · [Исходный код](https://github.com/nikolaiethic665/pz-13/tree/kolodei) · [Отчёт PDF](https://nikolaiethic665.github.io/pz-13/materials/report.pdf) · [Pull Request](https://github.com/nikolaiethic665/pz-13/pull/1)

## Цель

Подключать локальные шрифты в CSS.

## Задание

Добавить собственные шрифты через @font-face и использовать их на странице.

## Реализация

Два файла Roboto помещены в fonts. В fonts.css каждому файлу соответствует свой font-weight. font-display: swap разрешает сразу показать резервный шрифт. Страница применяет семейство через body. Если основной шрифт недоступен, браузер пробует Arial, Helvetica Neue и sans-serif.

## Результат

Проверено в Chromium. Результат можно открыть по ссылке на демонстрацию.

![Результат практической работы №13 в браузере](https://nikolaiethic665.github.io/pz-13/materials/screenshot.png)

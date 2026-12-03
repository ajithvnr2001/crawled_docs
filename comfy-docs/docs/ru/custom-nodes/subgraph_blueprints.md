---
url: https://docs.comfy.org/ru/custom-nodes/subgraph_blueprints/
title: \u0427\u0435\u0440\u0442\u0435\u0436\u0438 \u043f\u043e\u0434\u0433\u0440\u0430\u0444\u043e\u0432 - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:27.409360+00:00
---

# Чертежи подграфов - ComfyUI

> Source: https://docs.comfy.org/ru/custom-nodes/subgraph_blueprints/

## На этой странице

Наверх

  * Пример
  * Создание JSON-файла подграфа
  * См. также



Упаковка и публикация

# Чертежи подграфов

Копировать страницуКопировать страницу

Упаковывайте переиспользуемые группы узлов в чертежи подграфов для своих пользовательских узлов ComfyUI, чтобы добавлять их из меню подграфов.

Копировать страницуКопировать страницу

Если у вас есть переиспользуемые компоненты подграфов, связанные с вашими пользовательскими узлами, ComfyUI может сделать их доступными для пользователей как глобальные чертежи подграфов. Чертежи подграфов позволяют пользователям быстро добавлять готовые группы узлов из меню подграфов. Как разработчику узлов, вам достаточно создать папку `subgraphs` в каталоге вашего пользовательского узла и поместить туда файлы `.json`. Внутри ComfyUI сканирует все каталоги пользовательских узлов на наличие файлов подграфов и отдаёт их через эндпоинт API `/global_subgraphs`.

## Пример

В каталоге `ComfyUI-MyCustomNodeModule/subgraphs/`:

  * `My_upscale_subgraph.json`
  * `My_effects_subgraph.json`

В этом примере браузер подграфов ComfyUI показывает чертежи из `ComfyUI-MyCustomNodeModule`, которые пользователи могут добавить в свои рабочие процессы.

## Создание JSON-файла подграфа

JSON-файлы подграфов используют тот же формат, что и JSON-файлы рабочих процессов. Самый простой способ создать такой файл:

  1. Соберите подграф в ComfyUI
  2. Выберите узлы, которые нужно включить
  3. Преобразуйте их в подграф
  4. Экспортируйте подграф в формате JSON
  5. Поместите JSON-файл в папку `subgraphs/`



## См. также

  * [Подграфы (руководство пользователя)](https://docs.comfy.org/ru/interface/features/subgraph) \- как пользователи работают с подграфами
  * [Руководство по разработке подграфов](https://docs.comfy.org/ru/custom-nodes/js/subgraphs) \- разработка расширений фронтенда для подграфов
  * [Шаблоны рабочих процессов](https://docs.comfy.org/ru/custom-nodes/workflow_templates) \- добавление примеров рабочих процессов в ваши пользовательские узлы



Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/custom-nodes/subgraph_blueprints.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/custom-nodes/subgraph_blueprints)

[Шаблоны рабочих процессов](https://docs.comfy.org/ru/custom-nodes/workflow_templates)[Обзор реестра](https://docs.comfy.org/ru/registry/overview)

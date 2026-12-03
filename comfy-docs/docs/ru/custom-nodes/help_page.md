---
url: https://docs.comfy.org/ru/custom-nodes/help_page/
title: \u0421\u043f\u0440\u0430\u0432\u043a\u0430 \u043f\u043e \u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u0435\u043b\u044c\u0441\u043a\u0438\u043c \u0443\u0437\u043b\u0430\u043c ComfyUI \u0432 Markdown - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:24.831290+00:00
---

# Справка по пользовательским узлам ComfyUI в Markdown - ComfyUI

> Source: https://docs.comfy.org/ru/custom-nodes/help_page/

## На этой странице

Наверх

  * Документация узла в Markdown
  * Настройка
  * Поддерживаемые возможности Markdown
  * Пример структуры
  * Пример файла Markdown



Упаковка и публикация

# Справка по пользовательским узлам ComfyUI в Markdown

Копировать страницуКопировать страницу

Как добавить справочные страницы Markdown в папку WEB_DIRECTORY/docs пользовательского узла: файлы для языков, изображения, видео и HTML-медиа.

Копировать страницуКопировать страницу

## Документация узла в Markdown

Пользовательские узлы могут содержать подробную документацию в Markdown, которая отображается в интерфейсе вместо общего описания узла. Это даёт пользователям сведения о возможностях узла, его параметрах и примерах использования. Если вы уже добавили подсказки для каждого параметра в описании узла, эту базовую информацию можно посмотреть прямо на панели документации узла. Дополнительную документацию добавлять не нужно; пример реализации смотрите в [ContextWindowsManualNode](https://github.com/Comfy-Org/ComfyUI/blob/master/comfy_extras/nodes_context_windows.py#L7).

## Настройка

Чтобы добавить документацию для пользовательских узлов или документацию с поддержкой нескольких языков:

  1. Создайте папку `docs` внутри каталога `WEB_DIRECTORY`.
  2. Добавьте файлы Markdown с именами ваших узлов (имена узлов — это ключи словаря в `NODE_CLASS_MAPPINGS`, который используется для регистрации узлов): 
     * `WEB_DIRECTORY/docs/NodeName.md` — документация по умолчанию
     * `WEB_DIRECTORY/docs/NodeName/en.md` — документация на английском
     * `WEB_DIRECTORY/docs/NodeName/zh.md` — документация на китайском
     * При необходимости добавьте другие языки (например, `fr.md`, `de.md` и т. д.)

Система сама загрузит подходящую документацию с учётом языка пользователя, а если локализованной версии нет, вернётся к `NodeName.md`.

## Поддерживаемые возможности Markdown

  * Стандартный синтаксис Markdown (заголовки, списки, блоки кода и т. д.)
  * Изображения в синтаксисе Markdown: `![alt text](image.png)`
  * HTML-медиаэлементы с определёнными атрибутами: 
    * теги `<video>` и `<source>`
    * допустимые атрибуты: `controls`, `autoplay`, `loop`, `muted`, `preload`, `poster`



## Пример структуры
    
    
    my-custom-node/
    ├── __init__.py
    ├── web/              # WEB_DIRECTORY
    │   ├── js/
    │   │   └── my-node.js
    │   └── docs/
    │       ├── MyNode.md           # документация по умолчанию
    │       └── MyNode/
    │           ├── en.md           # английская версия
    │           └── zh.md           # китайская версия
    

## Пример файла Markdown
    
    
    # My Custom Node
    
    This node processes images using advanced algorithms.
    
    ## Parameters
    
    - **image**: Input image to process
    - **strength**: Processing strength (0.0 - 1.0)
    
    ## Usage
    
    ![example usage](https://docs.comfy.org/ru/custom-nodes/help_page/example.png)
    
    <video controls loop muted>
      <source src="demo.mp4" type="video/mp4">
    </video>
    

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/custom-nodes/help_page.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/custom-nodes/help_page)

[Замена узлов](https://docs.comfy.org/ru/custom-nodes/backend/node-replacement)[Шаблоны рабочих процессов](https://docs.comfy.org/ru/custom-nodes/workflow_templates)

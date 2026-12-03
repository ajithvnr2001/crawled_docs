---
url: https://docs.comfy.org/ru/custom-nodes/backend/lifecycle/
title: \u0416\u0438\u0437\u043d\u0435\u043d\u043d\u044b\u0439 \u0446\u0438\u043a\u043b \u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u0442\u0435\u043b\u044c\u0441\u043a\u0438\u0445 \u0443\u0437\u043b\u043e\u0432 ComfyUI - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:24.168636+00:00
---

# Жизненный цикл пользовательских узлов ComfyUI - ComfyUI

> Source: https://docs.comfy.org/ru/custom-nodes/backend/lifecycle/

## На этой странице

Наверх

  * Как Comfy загружает пользовательские узлы
    * init.py
    * NODE_CLASS_MAPPINGS
    * NODE_DISPLAY_NAME_MAPPINGS
    * WEB_DIRECTORY



Python (бэкенд)

# Жизненный цикл пользовательских узлов ComfyUI

Копировать страницуКопировать страницу

ComfyUI загружает пользовательские узлы при запуске и читает NODE_CLASS_MAPPINGS, NODE_DISPLAY_NAME_MAPPINGS и WEB_DIRECTORY для регистрации узлов и JavaScript.

Копировать страницуКопировать страницу

## Как Comfy загружает пользовательские узлы

При запуске Comfy сканирует каталог `custom_nodes` в поисках модулей Python и пытается их загрузить. Если модуль экспортирует `NODE_CLASS_MAPPINGS`, он будет рассматриваться как пользовательский узел. 

Модуль Python представляет собой каталог, содержащий файл `__init__.py`. Модуль экспортирует всё, что перечислено в атрибуте `__all__`, определённом в `__init__.py`.

### **init**.py

`__init__.py` выполняется, когда Comfy пытается импортировать модуль. Чтобы модуль был распознан как содержащий определения пользовательских узлов, он должен экспортировать `NODE_CLASS_MAPPINGS`. Если это так (и если при импорте ничего не пошло не так), узлы, определённые в модуле, будут доступны в Comfy. Если в вашем коде есть ошибка, Comfy продолжит работу, но сообщит, что модуль не удалось загрузить. Так что проверяйте консоль Python! Очень простой файл `__init__.py` может выглядеть так:
    
    
    from .python_file import MyCustomNode
    NODE_CLASS_MAPPINGS = { "My Custom Node" : MyCustomNode }
    __all__ = ["NODE_CLASS_MAPPINGS"]
    

#### NODE_CLASS_MAPPINGS

`NODE_CLASS_MAPPINGS` должен быть `dict`, сопоставляющим имена пользовательских узлов (уникальные в пределах установки Comfy) соответствующим классам узлов.

#### NODE_DISPLAY_NAME_MAPPINGS

`__init__.py` также может экспортировать `NODE_DISPLAY_NAME_MAPPINGS`, который сопоставляет то же уникальное имя отображаемому имени узла. Если `NODE_DISPLAY_NAME_MAPPINGS` не указан, Comfy использует уникальное имя как отображаемое имя.

#### WEB_DIRECTORY

Если вы развёртываете клиентский код, вам также потребуется экспортировать путь относительно модуля, в котором находятся файлы JavaScript. Принято размещать их в подкаталоге пользовательского узла с именем `js`. 

Будут обслуживаться _только_ файлы `.js`; развернуть `.css` или другие типы таким способом нельзя

В предыдущих версиях Comfy требовалось, чтобы `__init__.py` копировал файлы JavaScript в основной веб-подкаталог Comfy. Вы всё ещё встретите код, который это делает. Не делайте так.

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/custom-nodes/backend/lifecycle.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/custom-nodes/backend/lifecycle)

[Свойства узла](https://docs.comfy.org/ru/custom-nodes/backend/server_overview)[Типы данных](https://docs.comfy.org/ru/custom-nodes/backend/datatypes)

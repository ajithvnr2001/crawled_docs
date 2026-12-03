---
url: https://docs.comfy.org/ru/custom-nodes/workflow_templates/
title: \u0428\u0430\u0431\u043b\u043e\u043d\u044b \u0440\u0430\u0431\u043e\u0447\u0438\u0445 \u043f\u0440\u043e\u0446\u0435\u0441\u0441\u043e\u0432 - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:27.361665+00:00
---

# Шаблоны рабочих процессов - ComfyUI

> Source: https://docs.comfy.org/ru/custom-nodes/workflow_templates/

## На этой странице

Наверх

  * Пример



Упаковка и публикация

# Шаблоны рабочих процессов

Копировать страницуКопировать страницу

Узнайте, как добавить примеры рабочих процессов JSON и миниатюры в пользовательские узлы ComfyUI через папку example_workflows для браузера шаблонов.

Копировать страницуКопировать страницу

Если у ваших пользовательских узлов есть примеры файлов рабочих процессов, ComfyUI может показать их пользователю в браузере шаблонов (меню `Workflow`/`Browse Templates`). Шаблоны рабочих процессов: отличный способ помочь пользователям освоиться с вашими узлами. Как разработчику узла, вам достаточно создать папку `example_workflows` и поместить в неё файлы `json`. При желании можно положить файлы `jpg` с тем же именем, которые будут отображаться как миниатюра шаблона. Внутри ComfyUI статически отдаёт эти файлы вместе с эндпоинтом (`/api/workflow_templates`), который возвращает коллекцию шаблонов рабочих процессов.

Следующие имена папок также принимаются, но мы по-прежнему рекомендуем использовать `example_workflows`:

  * `workflows`
  * `workflow`
  * `example`
  * `examples`



## Пример

В папке `ComfyUI-MyCustomNodeModule/example_workflows/`:

  * `My_example_workflow_1.json`
  * `My_example_workflow_1.jpg`
  * `My_example_workflow_2.json`

В этом примере браузер шаблонов ComfyUI показывает категорию `ComfyUI-MyCustomNodeModule` с двумя элементами, у одного из которых есть миниатюра. Реальный пример см. в [папке example_workflows проекта ComfyUI-Impact-Pack](https://github.com/ltdrdata/ComfyUI-Impact-Pack/tree/Main/example_workflows).

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/custom-nodes/workflow_templates.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/custom-nodes/workflow_templates)

[Документация узла](https://docs.comfy.org/ru/custom-nodes/help_page)[Чертежи подграфов](https://docs.comfy.org/ru/custom-nodes/subgraph_blueprints)

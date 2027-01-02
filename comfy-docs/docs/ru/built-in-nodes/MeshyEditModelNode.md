---
url: https://docs.comfy.org/ru/built-in-nodes/MeshyEditModelNode/
title: Meshy: \u0420\u0435\u0434\u0430\u043a\u0442\u0438\u0440\u043e\u0432\u0430\u043d\u0438\u0435 \u043c\u043e\u0434\u0435\u043b\u0438 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2027-01-02T14:19:21.353699+00:00
---

# Meshy: Редактирование модели - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/MeshyEditModelNode/

Meshy

# Meshy: Редактирование модели - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел Meshy: Edit Model изменяет форму модели Meshy без текстуры по промпту из одного предложения, используя API Meshy.

Копировать страницуКопировать страницу

Узел Meshy: Edit Model изменяет форму модели Meshy без текстуры по промпту из одного предложения, используя API Meshy. Результат — новый высокополигональный GLB без текстуры, который узел Texture Model может текстурировать как есть.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`meshy_task_id`| ID задачи модели Meshy без текстуры: Text to Model, Image или Multi-Image to Model с отключённой текстурой, либо более раннего редактирования. Модели с текстурой, Smart Topology и низкополигональные модели отклоняются. Подключите либо этот параметр, либо `model_3d`.| MESHY_TASK_ID, STRING| Нет| Н/Д  
`model_3d`| Замкнутый (watertight) GLB-файл без текстуры для редактирования вместо ID задачи; Meshy отклоняет файлы с текстурами и файлы с отверстиями. Подключите либо этот параметр, либо `meshy_task_id`.| FILE3DGLB, FILE3DFBX, FILE3DOBJ, FILE3DSTL, FILE3DUSDZ, FILE3DANY| Нет| Н/Д  
`reference_images`| До 5 изображений, показывающих, как должно выглядеть изменение. Расширяемый слот: подключите изображения к `image_1`–`image_5`.| AUTOGROW| Нет| до 5 изображений  
`промпт`| Одно предложение, описывающее изменение формы: добавить, удалить, увеличить или изменить форму части. Вся модель может измениться. Для цвета или материала используйте Texture Model.| STRING| Да| от 1 до 600 символов  
`seed`| Не отправляется в Meshy. Измените его, чтобы повторно запустить редактирование с теми же входными данными (по умолчанию: 42).| INT| Да| от 0 до 2147483647  
  
**Примечание:** Подключите ровно один из параметров `meshy_task_id` и `model_3d`. `model_3d` принимает только файлы GLB. Референсные изображения могут быть объединены в пакет; общее количество кадров учитывается в лимите 5.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`meshy_task_id`| ID задачи отредактированной модели для последующих узлов Meshy.| MESHY_TASK_ID, STRING  
`GLB`| Высокополигональный GLB без текстуры. Texture Model принимает его как есть; он превышает лимит для риггинга, поэтому Rig Model отклоняет его.| FILE3DGLB  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/MeshyEditModelNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `abcdf95c0dfbfed13bad5b789db900b01efe46cbc0118b25ce3e09179f3c8abf`

Последнее изменение 1 января 2027 г.

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/MeshyEditModelNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/MeshyEditModelNode)

[Meshy: Анимировать модель](https://docs.comfy.org/ru/built-in-nodes/MeshyAnimateModelNode)[Meshy: Изображение в модель](https://docs.comfy.org/ru/built-in-nodes/MeshyImageToModelNode)

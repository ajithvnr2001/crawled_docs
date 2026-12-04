---
url: https://docs.comfy.org/ru/built-in-nodes/MeshyAnimateModelNode/
title: Meshy: \u0410\u043d\u0438\u043c\u0438\u0440\u043e\u0432\u0430\u0442\u044c \u043c\u043e\u0434\u0435\u043b\u044c - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:40.983432+00:00
---

# Meshy: Анимировать модель - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/MeshyAnimateModelNode/

Meshy

# Meshy: Анимировать модель - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел применяет определённое анимационное действие к ранее подготовленному с помощью риггинга 3D-персонажу через сервис Meshy.

Копировать страницуКопировать страницу

Этот узел применяет определённое анимационное действие к ранее подготовленному с помощью риггинга 3D-персонажу через сервис Meshy. Он принимает ID задачи из предыдущей операции риггинга и ID действия для выбора нужной анимации из библиотеки, после чего возвращает анимированную модель в форматах GLB и FBX.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`rig_task_id`| Уникальный ID задачи из ранее завершённой операции риггинга персонажа Meshy.| MESHY_RIGGED_TASK_ID, STRING| Да| N/A  
`action_id`| ID номер анимационного действия для применения. Список доступных значений см. на <https://docs.meshy.ai/en/api/animation-library>. (по умолчанию: 0)| INT| Да| 0–696  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`model_file`| Строковый идентификатор анимированной модели. Этот выход предусмотрен только для обратной совместимости.| STRING  
`GLB`| Файл анимированной 3D-модели в формате GLB.| FILE3DGLB  
`FBX`| Файл анимированной 3D-модели в формате FBX.| FILE3DFBX  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/MeshyAnimateModelNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `d2fe5e62d8261880fe55cf305bc8bac4cb85367914d9ddfe2308ad1b43c85a16`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/MeshyAnimateModelNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/MeshyAnimateModelNode)

[Обучить LoRA](https://docs.comfy.org/ru/built-in-nodes/TrainLoraNode)[Meshy: Изображение в модель](https://docs.comfy.org/ru/built-in-nodes/MeshyImageToModelNode)

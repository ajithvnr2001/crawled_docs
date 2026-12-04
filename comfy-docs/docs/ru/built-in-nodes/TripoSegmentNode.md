---
url: https://docs.comfy.org/ru/built-in-nodes/TripoSegmentNode/
title: Tripo: \u0421\u0435\u0433\u043c\u0435\u043d\u0442\u0438\u0440\u043e\u0432\u0430\u0442\u044c \u043c\u043e\u0434\u0435\u043b\u044c - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:15.577963+00:00
---

# Tripo: Сегментировать модель - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/TripoSegmentNode/

Tripo

# Tripo: Сегментировать модель - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел разделяет 3D-модель на отдельные части.

Копировать страницуКопировать страницу

Этот узел разделяет 3D-модель на отдельные части. Он отправляет модель в сервис сегментации Tripo, ожидает завершения задачи и возвращает сегментированную модель в формате GLB вместе со списком названий частей через запятую. Эти названия частей используются на последующих шагах, таких как Tripo: Complete Mesh Parts, Tripo: Retopology и Tripo: Convert model.

> **Примечание:** Tripo хранит записи о задачах на своих серверах 7 дней (с 1 декабря 2026 г.). ID задачи, созданный раньше этого срока, больше не разрешается, поэтому повторный запуск сохранённого рабочего процесса после этого срока завершается ошибкой на этом узле. Чтобы продолжить, запустите предыдущий узел Tripo ещё раз, чтобы создать новый ID задачи, или повторно импортируйте уже загруженную модель с помощью **Tripo: Импорт модели**.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`model_task_id`| ID задачи 3D-модели, которую нужно сегментировать на части.| MODEL_TASK_ID| Да| N/A  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`model_file`| Имя выходного файла сегментированной GLB-модели в формате `<task_id>.glb`. Оставлено только для обратной совместимости.| STRING  
`segment task_id`| ID задачи сегментации, создавшей результат.| SEGMENT_TASK_ID  
`GLB`| Сегментированная 3D-модель в виде GLB-файла.| GLB  
`part_names`| Названия частей, разделённые запятыми.| STRING  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/TripoSegmentNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `3218f87bfdc347d58b639cbe57b01cf7625c95c753bf381e35b4a28376eeb0e8`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/TripoSegmentNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/TripoSegmentNode)

[Tripo: Риггинг модели](https://docs.comfy.org/ru/built-in-nodes/TripoRigNode)[Tripo: Умная сегментация](https://docs.comfy.org/ru/built-in-nodes/TripoSmartSegmentNode)

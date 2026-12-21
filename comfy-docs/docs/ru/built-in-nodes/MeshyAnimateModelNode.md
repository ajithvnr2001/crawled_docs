---
url: https://docs.comfy.org/ru/built-in-nodes/MeshyAnimateModelNode/
title: Meshy: \u0410\u043d\u0438\u043c\u0438\u0440\u043e\u0432\u0430\u0442\u044c \u043c\u043e\u0434\u0435\u043b\u044c - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-21T16:43:37.762575+00:00
---

# Meshy: Анимировать модель - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/MeshyAnimateModelNode/

Meshy

# Meshy: Анимировать модель - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел применяет анимационное действие из библиотеки или клип Video to Motion к ранее подготовленному с помощью риггинга 3D-персонажу через сервис Meshy.

Копировать страницуКопировать страницу

Этот узел применяет анимационное действие из библиотеки или клип Video to Motion к ранее подготовленному с помощью риггинга 3D-персонажу через сервис Meshy. Он принимает ID задачи из предыдущей операции риггинга, а также либо ID действия, выбирающий анимацию из библиотеки, либо ID задачи движения из узла Meshy: Video to Motion, и возвращает анимированную модель в форматах GLB и FBX.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`rig_task_id`| Уникальный ID задачи из ранее завершённой операции риггинга персонажа Meshy.| MESHY_RIGGED_TASK_ID, STRING| Да| N/A  
`action_id`| ID номер анимационного действия для применения. Список доступных значений см. на <https://docs.meshy.ai/en/api/animation-library>. Используется только когда `motion_task_id` пуст. (по умолчанию: 0)| INT| Нет| 0–1264  
`motion_task_id`| ID задачи клипа Video to Motion, который воспроизводится вместо `action_id`. Риг должен быть двуногим. Задача Video to Motion должна быть завершена не более чем за три дня до использования; после этого она истекает, поэтому создайте новую.| MESHY_MOTION_TASK_ID, STRING| Нет| -  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`model_file`| Строковый идентификатор анимированной модели. Этот выход предусмотрен только для обратной совместимости.| STRING  
`GLB`| Файл анимированной 3D-модели в формате GLB.| FILE3DGLB  
`FBX`| Файл анимированной 3D-модели в формате FBX.| FILE3DFBX  
  
**Примечание.** Клип, выбранный через `motion_task_id`, может вернуться без файла FBX. В этом случае выход `FBX` пуст и возвращается только GLB.

> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/MeshyAnimateModelNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `7eca28b2c6b8aed95f7aeacdd73abc2c880599d5986eb5a73dbd4bca5fea5682`

Последнее изменение 21 декабря 2026 г.

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/MeshyAnimateModelNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/MeshyAnimateModelNode)

[Обучить LoRA](https://docs.comfy.org/ru/built-in-nodes/TrainLoraNode)[Meshy: Изображение в модель](https://docs.comfy.org/ru/built-in-nodes/MeshyImageToModelNode)

---
url: https://docs.comfy.org/ru/built-in-nodes/MeshyRigModelNode/
title: Meshy: \u0421\u043a\u0435\u043b\u0435\u0442\u043d\u0430\u044f \u0410\u043d\u0438\u043c\u0430\u0446\u0438\u044f \u041c\u043e\u0434\u0435\u043b\u0438 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:41.282204+00:00
---

# Meshy: Скелетная Анимация Модели - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/MeshyRigModelNode/

Meshy

# Meshy: Скелетная Анимация Модели - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел Meshy: Rig Model принимает 3D-модель из предыдущей задачи Meshy и автоматически создаёт для неё скелет, формируя персонажа с ригом

Копировать страницуКопировать страницу

Узел Meshy: Rig Model принимает 3D-модель из предыдущей задачи Meshy и автоматически создаёт для неё скелет, формируя персонажа с ригом, которого можно позировать и анимировать. Узел выводит модель с ригом в форматах GLB и FBX.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`meshy_task_id`| Уникальный ID задачи из предыдущей операции Meshy (например, text-to-3D или image-to-3D), в результате которой была создана модель для риггинга.| MESHY_TASK_ID, STRING| Да| N/A  
`height_meters`| Приблизительная высота модели персонажа в метрах. Это помогает повысить точность масштабирования и риггинга (по умолчанию: 1.7).| FLOAT| Да| 0.1 до 15.0  
`texture_image`| Изображение базовой цветовой текстуры модели с UV-развёрткой.| IMAGE| Нет| N/A  
  
**Примечание:** Процесс автоматического риггинга в настоящее время не подходит для моделей без текстур, негуманоидных объектов или гуманоидных объектов с неясной структурой конечностей и тела.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`model_file`| Устаревший выход, сохранённый только для обратной совместимости, содержит имя файла GLB-модели.| STRING  
`rig_task_id`| Уникальный ID задачи для этой операции риггинга, который можно использовать для ссылки на результат в последующих узлах Meshy.| MESHY_RIGGED_TASK_ID, STRING  
`GLB`| Модель 3D-персонажа с ригом, сохранённая в формате GLB.| FILE3DGLB  
`FBX`| Модель 3D-персонажа с ригом, сохранённая в формате FBX.| FILE3DFBX  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/MeshyRigModelNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `6f1c9cdf1f27511b66fb4a26259657eb41b331b8e7e1d33e5450d275dd7cacba`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/MeshyRigModelNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/MeshyRigModelNode)

[Meshy: Улучшить Черновую Модель](https://docs.comfy.org/ru/built-in-nodes/MeshyRefineNode)[Meshy: Текст в Модель](https://docs.comfy.org/ru/built-in-nodes/MeshyTextToModelNode)

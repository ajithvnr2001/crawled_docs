---
url: https://docs.comfy.org/ru/built-in-nodes/MeshyTextToModelSmartTopologyNode/
title: Meshy: \u0442\u0435\u043a\u0441\u0442 \u0432 \u043c\u043e\u0434\u0435\u043b\u044c (\u0443\u043c\u043d\u0430\u044f \u0442\u043e\u043f\u043e\u043b\u043e\u0433\u0438\u044f) - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:41.457879+00:00
---

# Meshy: текст в модель (умная топология) - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/MeshyTextToModelSmartTopologyNode/

3d

# Meshy: текст в модель (умная топология) - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел создаёт треугольную сетку, готовую для использования в игре, с целевым количеством граней с помощью Meshy T2.5.

Копировать страницуКопировать страницу

Этот узел создаёт треугольную сетку, готовую для использования в игре, с целевым количеством граней с помощью Meshy T2.5. Топология строится сразу под запрошенное количество полигонов, а не упрощается после генерации, поэтому результат готов для игрового движка без отдельного прохода ретопологии.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`модель`| Версия модели Meshy, используемая для генерации.| COMBO| Да| `"meshy-t2.5"`  
`prompt`| Текстовое описание 3D-модели для генерации.| STRING| Да| от 1 до 800 символов  
`target_polycount`| Приблизительное количество треугольников в сгенерированной сетке. По умолчанию: 15000.| INT| Да| 100–30000  
`pose_mode`| Поза сгенерированного персонажа. Пустая строка означает, что конкретная поза не запрашивается. Это расширенная настройка. По умолчанию: `""` (пустая строка).| COMBO| Да| `""`  
`"A-pose"`  
`"T-pose"`  
`seed`| Параметр `seed` управляет тем, должен ли узел запускаться повторно; результаты недетерминированы независимо от seed. По умолчанию: 42.| INT| Да| 0–2147483647  
  
**Ограничения:**

  * Параметр `prompt` должен содержать от 1 до 800 символов.
  * `target_polycount` — это количество треугольников, из которого строится сетка, а не ограничение, применяемое после генерации.



## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`meshy_task_id`| Уникальный идентификатор задачи Meshy API.| MESHY_TASK_ID, STRING  
`GLB`| Сгенерированная 3D-модель в формате GLB.| FILE3DGLB  
`FBX`| Сгенерированная 3D-модель в формате FBX.| FILE3DFBX  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/MeshyTextToModelSmartTopologyNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `a49cdddcb2e50ce21d84a51c552bb06f049b62c316532eddd16a0c7c8416a8e4`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/MeshyTextToModelSmartTopologyNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/MeshyTextToModelSmartTopologyNode)

[Meshy: изображение в модель (умная топология)](https://docs.comfy.org/ru/built-in-nodes/MeshyImageToModelSmartTopologyNode)[Извлечение материала Patina](https://docs.comfy.org/ru/built-in-nodes/PatinaMaterialExtractNode)

---
url: https://docs.comfy.org/ru/built-in-nodes/MeshyImageToModelSmartTopologyNode/
title: Meshy: \u0438\u0437\u043e\u0431\u0440\u0430\u0436\u0435\u043d\u0438\u0435 \u0432 \u043c\u043e\u0434\u0435\u043b\u044c (\u0443\u043c\u043d\u0430\u044f \u0442\u043e\u043f\u043e\u043b\u043e\u0433\u0438\u044f) - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:40.930940+00:00
---

# Meshy: изображение в модель (умная топология) - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/MeshyImageToModelSmartTopologyNode/

3d

# Meshy: изображение в модель (умная топология) - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел генерирует треугольный меш, готовый для использования в игре, из референсного изображения с целевым количеством граней с помощью Meshy T2.5.

Копировать страницуКопировать страницу

Этот узел генерирует треугольный меш, готовый для использования в игре, из референсного изображения с целевым количеством граней с помощью Meshy T2.5. Топология строится сразу под заданное количество полигонов, а не получается последующим упрощением, поэтому результат готов для игрового движка без отдельного прохода ретопологии.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`модель`| Версия модели Meshy, используемая для генерации.| COMBO| Да| `"meshy-t2.5"`  
`изображение`| Референсное изображение, по которому генерируется модель.| IMAGE| Да| -  
`target_polycount`| Приблизительное количество треугольников в сгенерированном меше. По умолчанию: 15000.| INT| Да| 100–30000  
`should_texture`| Определяет, будут ли сгенерированы текстуры. `"false"` пропускает этап текстурирования и возвращает меш без текстуры.| DYNAMIC_COMBO| Да| `"true"`  
`"false"`  
`enable_pbr`| Генерировать PBR-карты (металличности, шероховатости и нормалей) в дополнение к базовому цвету. Этот вход доступен только когда `should_texture` имеет значение `"true"`. По умолчанию: `False`.| BOOLEAN| Нет| -  
`texture_prompt`| Текстовый промпт для управления процессом текстурирования. Максимум 800 символов. Нельзя использовать одновременно с `texture_image`. Этот вход доступен только когда `should_texture` имеет значение `"true"`. По умолчанию: `""` (пустая строка).| STRING| Нет| 1–800 символов  
`texture_image`| Референсное изображение для процесса текстурирования. Одновременно можно использовать только один из параметров `texture_image` или `texture_prompt`. Этот вход доступен только когда `should_texture` имеет значение `"true"`.| IMAGE| Нет| -  
`texture_resolution`| Разрешение текстуры. Более высокие разрешения передают больше деталей поверхности. Этот вход доступен только когда `should_texture` имеет значение `"true"`.| COMBO| Нет| `"2k"`  
`"4k"`  
`"8k"`  
`pose_mode`| Поза сгенерированного персонажа. Пустая строка означает отсутствие конкретной позы. Это расширенная настройка. По умолчанию: `""` (пустая строка).| COMBO| Да| `""`  
`"A-pose"`  
`"T-pose"`  
`seed`| Сид управляет тем, должен ли узел выполняться повторно; результаты недетерминированы независимо от сида. По умолчанию: 42.| INT| Да| 0–2147483647  
  
**Примечание:** Входы `enable_pbr`, `texture_prompt`, `texture_image` и `texture_resolution` доступны только когда `should_texture` имеет значение `"true"`. **Ограничения:**

  * `target_polycount` — это количество треугольников, из которых строится меш, а не ограничение, применяемое после генерации.
  * Когда `should_texture` имеет значение `"true"`, `texture_prompt` и `texture_image` нельзя использовать одновременно. Если указаны оба, узел выдаёт ошибку.
  * `texture_prompt` имеет максимальную длину 800 символов.



## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`meshy_task_id`| Уникальный идентификатор задачи Meshy API.| MESHY_TASK_ID, STRING  
`GLB`| Сгенерированная 3D-модель в формате GLB.| FILE3DGLB  
`FBX`| Сгенерированная 3D-модель в формате FBX.| FILE3DFBX  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/MeshyImageToModelSmartTopologyNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `17704680639b8abca5247f2a3f6392871a0feb2a67e4396ba6922cf4c11d7143`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/MeshyImageToModelSmartTopologyNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/MeshyImageToModelSmartTopologyNode)

[Tripo: Текстурирование модели](https://docs.comfy.org/ru/built-in-nodes/TripoTextureNodeV2)[Meshy: текст в модель (умная топология)](https://docs.comfy.org/ru/built-in-nodes/MeshyTextToModelSmartTopologyNode)

---
url: https://docs.comfy.org/ru/built-in-nodes/MeshyImageToModelNode/
title: Meshy: \u0418\u0437\u043e\u0431\u0440\u0430\u0436\u0435\u043d\u0438\u0435 \u0432 \u043c\u043e\u0434\u0435\u043b\u044c - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:41.507467+00:00
---

# Meshy: Изображение в модель - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/MeshyImageToModelNode/

Meshy

# Meshy: Изображение в модель - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел Meshy: Image to Model использует API Meshy для создания 3D-модели из одного входного изображения.

Копировать страницуКопировать страницу

Узел Meshy: Image to Model использует API Meshy для создания 3D-модели из одного входного изображения. Он загружает ваше изображение, отправляет задачу на обработку и возвращает созданные файлы 3D-модели (GLB и FBX) вместе с идентификатором задачи для справки.

## Входы

Параметр| Описание| Тип данных| Обязателен| Диапазон  
---|---|---|---|---  
`model`| Указывает версию модели ИИ, используемую для генерации.| COMBO| Да| `"meshy-7.1"`  
`"meshy-7"`  
`"meshy-6"`  
`"latest"`  
`image`| Входное изображение для преобразования в 3D-модель.| IMAGE| Да| -  
`should_remesh`| Если установлено значение `"false"`, возвращается необработанная треугольная сетка.| DYNAMIC_COMBO| Да| `"true"`  
`"false"`  
`topology`| Целевая полигональная топология для переработанной модели. Этот вход доступен только когда `should_remesh` установлен в `"true"`.| COMBO| Нет*| `"triangle"`  
`"quad"`  
`target_polycount`| Целевое количество полигонов для переработанной модели. Этот вход доступен только когда `should_remesh` установлен в `"true"`. По умолчанию: 300000.| INT| Нет*| 100 - 300000  
`symmetry_mode`| Управляет симметрией, применяемой к созданной 3D-модели.| COMBO| Да| `"auto"`  
`"on"`  
`"off"`  
`should_texture`| Определяет, создаются ли текстуры. Установка значения `"false"` пропускает этап текстурирования и возвращает сетку без текстур.| DYNAMIC_COMBO| Да| `"true"`  
`"false"`  
`enable_pbr`| Создавать PBR-карты (metallic, roughness, normal) в дополнение к базовому цвету. Этот вход доступен только когда `should_texture` установлен в `"true"`. По умолчанию: `False`.| BOOLEAN| Нет*| -  
`texture_prompt`| Текстовый промпт для управления процессом текстурирования. Максимум 600 символов. Не может использоваться одновременно с `texture_image`. Этот вход доступен только когда `should_texture` установлен в `"true"`. По умолчанию: пустая строка.| STRING| Нет*| -  
`texture_image`| Одновременно можно использовать только одно из значений `texture_image` или `texture_prompt`. Этот вход доступен только когда `should_texture` установлен в `"true"`.| IMAGE| Нет*| -  
`texture_resolution`| Разрешение текстуры базового цвета. Более высокое разрешение позволяет передать больше деталей поверхности. Этот вход доступен только когда `should_texture` установлен в `"true"`.| COMBO| Нет*| `"2k"`  
`"4k"`  
`"8k"`  
`pose_mode`| Задаёт режим позы для создаваемой модели. Это расширенный параметр.| COMBO| Да| `""` (пусто)  
`"A-pose"`  
`"T-pose"`  
`seed`| Сид управляет тем, должен ли узел перезапускаться; результаты недетерминированы независимо от сида. По умолчанию: 0.| INT| Да| 0 - 2147483647  
`ультра-режим`| Выполняет дополнительный проход уточнения для геометрии более высокой точности с более тонкой детализацией поверхности. По умолчанию: `False`.| BOOLEAN| Да| -  
`ultra_resolution`| Разрешение ультра-прохода: `"2k"` выполняет его при 2048³, `"4k"` при 4096³ — для наиболее детализированной поверхности. `"4k"` требует модели `"meshy-7.1"` или `"latest"`. Используется только при включённом `ultra_mode` (по умолчанию: `"2k"`).| COMBO| Нет| `"2k"`  
`"4k"`  
  
**Примечание об ограничениях параметров:**

  * Входы `topology` и `target_polycount` доступны только когда `should_remesh` установлен в `"true"`.
  * Входы `enable_pbr`, `texture_prompt`, `texture_image` и `texture_resolution` доступны только когда `should_texture` установлен в `"true"`.
  * Когда `should_texture` установлен в `"true"`, `texture_prompt` и `texture_image` не могут использоваться одновременно. Если указаны оба, узел вызывает ошибку.
  * `texture_prompt` имеет максимальную длину 600 символов.
  * Когда `ultra_mode` включён, параметр `model` должен быть установлен в `"meshy-7.1"`, `"meshy-7"` или `"latest"`; любая другая модель вызывает ошибку. С `"meshy-7"` ультра-проход всегда выполняется при 2048³, а ультра-разрешение `"4k"` требует `"meshy-7.1"` или `"latest"`.



## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`model_file`| Имя файла созданной GLB-модели. Сохраняется только для обратной совместимости.| STRING  
`meshy_task_id`| Уникальный идентификатор задачи API Meshy, который можно использовать для справки или устранения неполадок.| MESHY_TASK_ID, STRING  
`GLB`| Созданная 3D-модель в формате файла GLB.| FILE3DGLB  
`FBX`| Созданная 3D-модель в формате файла FBX.| FILE3DFBX  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/MeshyImageToModelNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `084118fd44d003e35b9ef531654be8ffbbd4845126d93101a07a7bcacfa8738e`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/MeshyImageToModelNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/MeshyImageToModelNode)

[Meshy: Анимировать модель](https://docs.comfy.org/ru/built-in-nodes/MeshyAnimateModelNode)[Meshy: Мульти-изображение в модель](https://docs.comfy.org/ru/built-in-nodes/MeshyMultiImageToModelNode)

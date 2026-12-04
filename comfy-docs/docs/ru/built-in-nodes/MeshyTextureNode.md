---
url: https://docs.comfy.org/ru/built-in-nodes/MeshyTextureNode/
title: Meshy: \u041c\u043e\u0434\u0435\u043b\u044c \u0442\u0435\u043a\u0441\u0442\u0443\u0440\u044b - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:41.650844+00:00
---

# Meshy: Модель текстуры - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/MeshyTextureNode/

Meshy

# Meshy: Модель текстуры - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел Meshy: Texture Model накладывает текстуры, сгенерированные ИИ, на существующую 3D-модель.

Копировать страницуКопировать страницу

Узел Meshy: Texture Model накладывает текстуры, сгенерированные ИИ, на существующую 3D-модель. Он использует ID задачи из предыдущей задачи генерации или конвертации Meshy 3D и управляет процессом текстурирования либо текстовым запросом стиля, либо эталонным изображением. Узел возвращает текстурированную модель в форматах файлов GLB и FBX.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`model`| Версия ИИ-модели, используемая для текстурирования.| COMBO| Да| `"meshy-7"`  
`"meshy-6"`  
`"latest"`  
`meshy_task_id`| Уникальный идентификатор (task ID) из предыдущей задачи генерации или конвертации Meshy 3D. Он предоставляет базовую 3D-модель для текстурирования.| MESHY_TASK_ID, STRING| Да| -  
`enable_original_uv`| Использовать исходные UV-координаты модели вместо генерации новых UV. Если включено (по умолчанию: `True`), Meshy сохраняет существующие текстуры из загруженной модели. Если у модели нет исходных UV, качество результата может быть ниже. Это расширенная опция.| BOOLEAN| Да| true / false  
`pbr`| Включает вывод материала с физически корректным рендерингом (PBR) для текстурированной модели (по умолчанию: `False`). Это расширенная опция.| BOOLEAN| Да| true / false  
`text_style_prompt`| Опишите желаемый стиль текстуры объекта с помощью текста (по умолчанию: пустая строка). Максимум 600 символов. Нельзя использовать одновременно с `image_style`.| STRING| Да| -  
`image_style`| 2D-изображение для управления процессом текстурирования. Нельзя использовать одновременно с `text_style_prompt`.| IMAGE| Нет| -  
`разрешение текстуры`| Разрешение текстуры базового цвета. Более высокие разрешения передают больше деталей поверхности.| COMBO| Да| `"2k"`  
`"4k"`  
`"8k"`  
  
**Ограничения параметров:**

  * Необходимо указать либо `text_style_prompt`, либо `image_style`, но нельзя указывать оба одновременно.
  * `text_style_prompt` ограничен максимумом в 600 символов.



## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`model_file`| Имя файла сгенерированной модели GLB. Этот выход предоставляется только для обратной совместимости.| STRING  
`meshy_task_id`| Уникальный идентификатор задачи для этого задания текстурирования, который можно использовать для ссылки на результат.| MESHY_TASK_ID, STRING  
`GLB`| Текстурированная 3D-модель, сохранённая в формате файла GLB.| FILE3DGLB  
`FBX`| Текстурированная 3D-модель, сохранённая в формате файла FBX.| FILE3DFBX  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/MeshyTextureNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `31a79c719799c04d1819d36dc1ec231b9954030a14dbb29461ecd782867c32cb`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/MeshyTextureNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/MeshyTextureNode)

[Meshy: Текстурировать модель (мультиракурс)](https://docs.comfy.org/ru/built-in-nodes/MeshyTextureMultiViewNode)[Rodin 3D Generate - Детальная генерация](https://docs.comfy.org/ru/built-in-nodes/Rodin3D_Detail)

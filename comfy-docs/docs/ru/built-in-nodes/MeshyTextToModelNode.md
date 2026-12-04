---
url: https://docs.comfy.org/ru/built-in-nodes/MeshyTextToModelNode/
title: Meshy: \u0422\u0435\u043a\u0441\u0442 \u0432 \u041c\u043e\u0434\u0435\u043b\u044c - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:41.339142+00:00
---

# Meshy: Текст в Модель - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/MeshyTextToModelNode/

Meshy

# Meshy: Текст в Модель - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел Meshy: Text to Model использует Meshy API для генерации 3D-модели из текстового описания.

Копировать страницуКопировать страницу

Узел Meshy: Text to Model использует Meshy API для генерации 3D-модели из текстового описания. Он отправляет запрос к API с вашим промптом и настройками, затем дожидается завершения генерации и скачивает полученные файлы модели.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`model`| Указывает версию AI-модели, используемую для генерации.| COMBO| Да| `"meshy-7.1"`  
`"meshy-7"`  
`"meshy-6"`  
`"latest"`  
`prompt`| Текстовое описание 3D-модели, которую вы хотите сгенерировать. Длина должна быть от 1 до 600 символов. По умолчанию — пустая строка.| STRING| Да| 1 - 600 символов  
`style`| Художественный стиль сгенерированной 3D-модели.| COMBO| Да| `"realistic"`  
`should_remesh`| Если установлено значение false, возвращается необработанная треугольная сетка. Выбор “true” открывает дополнительные параметры для топологии и целевого количества полигонов.| DYNAMIC_COMBO| Да| `"true"`  
`"false"`  
`topology`| Целевой тип полигонов для модели после ремеширования. Этот параметр доступен только когда для `should_remesh` установлено значение “true”.| COMBO| Нет*| `"triangle"`  
`"quad"`  
`target_polycount`| Целевое количество полигонов для модели после ремеширования. По умолчанию — 300000. Этот параметр доступен только когда для `should_remesh` установлено значение “true”.| INT| Нет*| 100 - 300000  
`symmetry_mode`| Управляет симметрией в сгенерированной модели. Это расширенный параметр. Доступные опции: `"auto"`, `"on"` и `"off"`.| COMBO| Да| `"auto"`  
`"on"`  
`"off"`  
`pose_mode`| Задает режим позы для сгенерированной модели. Пустая строка означает, что конкретная поза не запрашивается. Это расширенный параметр.| COMBO| Да| `""`  
`"A-pose"`  
`"T-pose"`  
`seed`| Seed управляет тем, должен ли узел запускаться повторно; результаты недетерминированы независимо от seed. По умолчанию — 0.| INT| Да| 0 - 2147483647  
`ультра-режим`| Запускает дополнительный проход уточнения для геометрии с более высокой точностью и более детальной поверхностью. По умолчанию — false.| BOOLEAN| Да| true  
false  
`ultra_resolution`| Разрешение ультра-прохода: `"2k"` выполняет его при 2048³, `"4k"` при 4096³ — для наиболее детализированной поверхности. `"4k"` требует модели `"meshy-7.1"` или `"latest"`. Используется только при включённом `ultra_mode` (по умолчанию: `"2k"`).| COMBO| Нет| `"2k"`  
`"4k"`  
  
*Примечание: Параметры `topology` и `target_polycount` доступны условно. Они появляются только когда для параметра `should_remesh` установлено значение “true”. Когда `ultra_mode` включён, параметр `model` должен быть установлен в `"meshy-7.1"`, `"meshy-7"` или `"latest"`; любая другая модель вызывает ошибку. С `"meshy-7"` ультра-проход всегда выполняется при 2048³, а ультра-разрешение `"4k"` требует `"meshy-7.1"` или `"latest"`.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`model_file`| Имя файла сгенерированной GLB-модели. Этот выход предусмотрен для обратной совместимости.| STRING  
`meshy_task_id`| Уникальный идентификатор задачи Meshy API.| MESHY_TASK_ID, STRING  
`GLB`| Сгенерированный файл 3D-модели в формате GLB.| FILE3DGLB  
`FBX`| Сгенерированный файл 3D-модели в формате FBX.| FILE3DFBX  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/MeshyTextToModelNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `cbd1a3d18c31a4021efdae83f597b01b1ff5ce3d7dad19fedc98db420d4e3ebb`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/MeshyTextToModelNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/MeshyTextToModelNode)

[Meshy: Скелетная Анимация Модели](https://docs.comfy.org/ru/built-in-nodes/MeshyRigModelNode)[Meshy: Текстурировать модель (мультиракурс)](https://docs.comfy.org/ru/built-in-nodes/MeshyTextureMultiViewNode)

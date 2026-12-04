---
url: https://docs.comfy.org/ru/built-in-nodes/TripoP1TextToModelNode/
title: Tripo P1: \u0422\u0435\u043a\u0441\u0442 \u0432 \u041c\u043e\u0434\u0435\u043b\u044c - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:14.940090+00:00
---

# Tripo P1: Текст в Модель - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/TripoP1TextToModelNode/

Tripo

# Tripo P1: Текст в Модель - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Tripo P1 text-to-3D. Этот узел генерирует 3D-модель по текстовому описанию с помощью API Tripo P1.

Копировать страницуКопировать страницу

Tripo P1 text-to-3D. Этот узел генерирует 3D-модель по текстовому описанию с помощью API Tripo P1. Он оптимизирован для создания низкополигональных мешей, готовых для игр, со стабильной топологией, что делает его подходящим для приложений реального времени.

## Входы

### Общие входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`output_mode`| Управляет тем, содержит ли сгенерированная модель только геометрию или также цвет/PBR-текстуры. “Geometry only” возвращает не текстурированный меш. “Textured” добавляет цветовые/PBR-карты и открывает параметры текстурирования ниже.| DYNAMIC_COMBO| Да| `"Geometry only"`  
`"Textured"`  
`prompt`| Текстовое описание 3D-модели, которую вы хотите сгенерировать. До 1024 символов. Обязательный, не может быть пустым.| STRING| Да| До 1024 символов  
`negative_prompt`| Текстовое описание того, что вы не хотите видеть в сгенерированной модели. До 255 символов. По умолчанию: не задано.| STRING| Нет| До 255 символов  
`image_seed`| Значение seed, используемое для управления случайностью. По умолчанию: 42.| INT| Нет| от 0 до 2147483647  
`face_limit`| Целевое количество граней, 48–20000. -1 позволяет Tripo выбрать адаптивно. По умолчанию: -1.| INT| Нет| от -1 до 20000  
`model_seed`| Значение seed, используемое для управления случайностью. По умолчанию: 42.| INT| Нет| от 0 до 2147483647  
`auto_size`| Масштабировать результат до приблизительных реальных размеров в метрах. По умолчанию: False.| BOOLEAN| Нет| True / False  
`export_uv`| Выполнять UV-развёртку во время генерации. Отключите для более быстрых запусков только с геометрией. По умолчанию: True.| BOOLEAN| Нет| True / False  
`compress_geometry`| Применять сжатие геометрии meshopt (EXT_meshopt_compression). Файлы меньше, но 3D-просмотр ComfyUI не может их отображать; распакуйте перед редактированием. По умолчанию: False.| BOOLEAN| Нет| True / False  
  
### Входы только геометрии

Когда `output_mode` установлен в `"Geometry only"`, дополнительные входы недоступны. Параметры, связанные с текстурами, в этом режиме в Tripo не отправляются.

### Текстурированные входы

Эти входы появляются только когда `output_mode` установлен в `"Textured"`.

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`pbr`| Включать PBR-карты. Если включено, базовая текстура также принудительно включается. По умолчанию: True.| BOOLEAN| Да| True / False  
`texture_quality`| Предустановка качества текстуры. detailed = HD-текстуры, extreme = 8K Ultra текстуры. По умолчанию: “standard”.| COMBO| Да| `"standard"`  
`"detailed"`  
`"extreme"`  
`texture_seed`| Значение seed для генерации текстуры, используемое для управления случайностью. По умолчанию: 42.| INT| Да| от 0 до 2147483647  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`model_file`| Имя файла сгенерированной модели, оставлено только для обратной совместимости.| STRING  
`model task_id`| Уникальный ID задачи для запроса генерации модели.| MODEL_TASK_ID  
`GLB`| Сгенерированная 3D-модель в формате GLB.| FILE3DGLB  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/TripoP1TextToModelNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `53a5573384294612b912558436e82f3481717d2ba3d50b73f1e40c3065aff2a0`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/TripoP1TextToModelNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/TripoP1TextToModelNode)

[Tripo P1: Мульти-вид в Модель](https://docs.comfy.org/ru/built-in-nodes/TripoP1MultiviewToModelNode)[Tripo P2: Из изображения в модель](https://docs.comfy.org/ru/built-in-nodes/TripoPSeriesImageToModelNode)

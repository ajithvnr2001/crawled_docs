---
url: https://docs.comfy.org/ru/built-in-nodes/LoadMediaPipeFaceLandmarker/
title: \u0417\u0430\u0433\u0440\u0443\u0437\u0438\u0442\u044c MediaPipe Face Landmarker - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:37.043150+00:00
---

# Загрузить MediaPipe Face Landmarker - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/LoadMediaPipeFaceLandmarker/

Loaders

# Загрузить MediaPipe Face Landmarker - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел загружает модель MediaPipe Face Landmarker v2, которая обнаруживает лица и лицевые ориентиры (такие как глаза, нос и рот) на изображениях.

Копировать страницуКопировать страницу

Этот узел загружает модель MediaPipe Face Landmarker v2, которая обнаруживает лица и лицевые ориентиры (такие как глаза, нос и рот) на изображениях. Загруженная модель объединяет два варианта обнаружения (ближнего действия и полного диапазона) вместе с общими данными mesh, blendshapes и канонической геометрией, используемыми для анализа лица.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`model_name`| Модель обнаружения лиц из models/detection/.| COMBO| Да| Список доступных имён файлов моделей, найденных в каталоге `models/detection/`  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`FACE_DETECTION_MODEL`| Загруженный объект модели FaceLandmarker, содержащий оба варианта обнаружения (short/full), наборы соединений для лицевой топологии, канонические данные и патчеры моделей для управления GPU.| FACE_DETECTION_MODEL  
  
**Примечание:** Выход представляет собой сложный объект, который может использоваться другими узлами для задач обнаружения лиц и извлечения ориентиров. Он содержит два варианта обнаружения: “short” для обнаружения на близком расстоянии и “full” для обнаружения в полном диапазоне.

> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/LoadMediaPipeFaceLandmarker/ru.md)

* * *

**Source fingerprint (SHA-256):** `33dda845b572ccffc1bd4b64fb9c338ce4313783b092fe311d89741a211f18c9`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/LoadMediaPipeFaceLandmarker.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/LoadMediaPipeFaceLandmarker)

[Загрузить LoRA (текстовый кодировщик)](https://docs.comfy.org/ru/built-in-nodes/LoadLoraTextEncoder)[Загрузить MoGe модель](https://docs.comfy.org/ru/built-in-nodes/LoadMoGeModel)

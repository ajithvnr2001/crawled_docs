---
url: https://docs.comfy.org/ru/built-in-nodes/CheckpointLoaderSimple/
title: \u0417\u0430\u0433\u0440\u0443\u0437\u0438\u0442\u044c \u0441heckpoint - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:12.399287+00:00
---

# Загрузить сheckpoint - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/CheckpointLoaderSimple/

Loaders

# Загрузить сheckpoint - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Загружает файл чекпоинта диффузионной модели и разделяет его на три основных компонента: основную модель, используемую для шумоподавления латентов

Копировать страницуКопировать страницу

Загружает файл чекпоинта диффузионной модели и разделяет его на три основных компонента: основную модель, используемую для шумоподавления латентов, текстовый энкодер CLIP и кодировщик/декодировщик изображений VAE. Узел автоматически обнаруживает все файлы моделей в папке `ComfyUI/models/checkpoints` и любые дополнительные пути, настроенные в вашем файле `extra_model_paths.yaml`.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`название_точки_проверки`| Имя загружаемого чекпоинта (модели). Выберите имя файла модели чекпоинта, которое определяет ИИ-модель, используемую для последующей генерации изображений.| COMBO| Да| Все файлы моделей, найденные в папке checkpoints  
  
**Примечание:** Если новые файлы моделей добавляются во время работы ComfyUI, необходимо обновить браузер (Ctrl+R), чтобы увидеть новые файлы в раскрывающемся списке.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`MODEL`| Модель, используемая для шумоподавления латентов. Это основная диффузионная модель, используемая для генерации изображений.| MODEL  
`CLIP`| Модель CLIP, используемая для кодирования текстовых промптов и преобразования текстовых описаний в информацию, понятную ИИ.| CLIP  
`VAE`| Модель VAE, используемая для кодирования и декодирования изображений в латентное пространство и обратно.| VAE  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/CheckpointLoaderSimple/ru.md)

* * *

**Source fingerprint (SHA-256):** `db99a8ba83a586491463df0d4e99ba5f77d4511c6d8337a721d76edd3450f310`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/CheckpointLoaderSimple.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/CheckpointLoaderSimple)

[Загрузить сheckpoint с конфигурацией (УСТАРЕЛО)](https://docs.comfy.org/ru/built-in-nodes/CheckpointLoader)[Загрузить CLIP](https://docs.comfy.org/ru/built-in-nodes/CLIPLoader)

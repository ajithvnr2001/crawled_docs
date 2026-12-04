---
url: https://docs.comfy.org/ru/built-in-nodes/ConditioningLoader/
title: \u0417\u0430\u0433\u0440\u0443\u0437\u0438\u0442\u044c \u043a\u043e\u043d\u0434\u0438\u0446\u0438\u043e\u043d\u0438\u0440\u043e\u0432\u0430\u043d\u0438\u0435 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:14.431140+00:00
---

# Загрузить кондиционирование - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/ConditioningLoader/

Loaders

# Загрузить кондиционирование - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел загружает conditioning, ранее сохранённый с помощью узла Save Conditioning, или любой файл safetensors, содержащий тензор conditioning

Копировать страницуКопировать страницу

Этот узел загружает conditioning, ранее сохранённый с помощью узла Save Conditioning, или любой файл safetensors, содержащий тензор `conditioning`, из папки embeddings. Он также восстанавливает все дополнительные параметры и значения нумерованных списков, сохранённые вместе с conditioning.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`conditioning_name`| Файл для загрузки из папки embeddings. Список вариантов формируется из файлов, доступных в этой папке в данный момент.| COMBO| Да| Все файлы в папке embeddings  
  
**Примечание:** Выбранный файл должен содержать тензор `conditioning`. Все дополнительные ключи, сохранённые в файле, восстанавливаются: нумерованные ключи (например, `key.0`, `key.1`) группируются обратно в упорядоченные списки, а остальные ключи восстанавливаются как простые параметры. Дополнительные параметры считываются из метаданных `conditioning_options` файла, если они присутствуют.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`CONDITIONING`| Conditioning, загруженный из файла, вместе с восстановленными параметрами.| CONDITIONING  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ConditioningLoader/ru.md)

* * *

**Source fingerprint (SHA-256):** `08fc58bcaa2309fcf03d4e4cc634b930aaf6ccf8097181fd3d45924abda144eb`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/ConditioningLoader.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/ConditioningLoader)

[Загрузить видение CLIP](https://docs.comfy.org/ru/built-in-nodes/CLIPVisionLoader)[Загрузить модель ControlNet (дифф)](https://docs.comfy.org/ru/built-in-nodes/DiffControlNetLoader)

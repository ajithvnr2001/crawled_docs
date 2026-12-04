---
url: https://docs.comfy.org/ru/built-in-nodes/TripleCLIPLoader/
title: \u0422\u0440\u043e\u0439\u043d\u043e\u0439 \u0437\u0430\u0433\u0440\u0443\u0437\u0447\u0438\u043a CLIP - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:14.091991+00:00
---

# Тройной загрузчик CLIP - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/TripleCLIPLoader/

Loaders

# Тройной загрузчик CLIP - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

TripleCLIPLoader загружает три модели текстового энкодера одновременно и объединяет их в одну модель CLIP.

Копировать страницуКопировать страницу

TripleCLIPLoader загружает три модели текстового энкодера одновременно и объединяет их в одну модель CLIP. Он используется в рабочих процессах, которым требуется совместная работа нескольких текстовых энкодеров, например в SD3, где используются модели clip-l, clip-g и t5. Распространённый набор для SD3: clip-l, clip-g, t5.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`clip_name1`| Первая модель текстового энкодера для загрузки из доступных текстовых энкодеров| COMBO| Да| Доступно несколько вариантов (все файлы в папке text_encoders)  
`clip_name2`| Вторая модель текстового энкодера для загрузки из доступных текстовых энкодеров| COMBO| Да| Доступно несколько вариантов (все файлы в папке text_encoders)  
`clip_name3`| Третья модель текстового энкодера для загрузки из доступных текстовых энкодеров| COMBO| Да| Доступно несколько вариантов (все файлы в папке text_encoders)  
  
**Примечание:** Все три параметра обязательны. Доступные варианты — это файлы текстовых энкодеров в вашей папке text_encoders. Если выбранный файл не найден, узел выдаёт ошибку. Узел загружает все три выбранные модели и объединяет их в одну модель CLIP.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`CLIP`| Объединённая модель CLIP, содержащая все три загруженных текстовых энкодера| CLIP  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/TripleCLIPLoader/ru.md)

* * *

**Source fingerprint (SHA-256):** `edb341093c4c86ec4d8e024dffa7e33311f600e61ec8ef1813da6d28474f8233`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/TripleCLIPLoader.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/TripleCLIPLoader)

[Загрузить модель стиля](https://docs.comfy.org/ru/built-in-nodes/StyleModelLoader)[Загрузчик контрольной точки unCLIP](https://docs.comfy.org/ru/built-in-nodes/unCLIPCheckpointLoader)

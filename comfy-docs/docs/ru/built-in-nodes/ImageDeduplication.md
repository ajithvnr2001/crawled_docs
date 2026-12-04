---
url: https://docs.comfy.org/ru/built-in-nodes/ImageDeduplication/
title: \u0423\u0434\u0430\u043b\u0435\u043d\u0438\u0435 \u0434\u0443\u0431\u043b\u0438\u043a\u0430\u0442\u043e\u0432 \u0438\u0437\u043e\u0431\u0440\u0430\u0436\u0435\u043d\u0438\u0439 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:28.833312+00:00
---

# Удаление дубликатов изображений - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/ImageDeduplication/

Batch

# Удаление дубликатов изображений - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел удаляет дубликаты или очень похожие изображения из пакета.

Копировать страницуКопировать страницу

Этот узел удаляет дубликаты или очень похожие изображения из пакета. Он работает путем создания перцептивного хеша для каждого изображения — простого числового отпечатка, основанного на его визуальном содержимом, — и последующего их сравнения. Изображения, хеши которых более схожи, чем заданный порог, считаются дубликатами и отфильтровываются.

## Входные параметры

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`изображения`| Пакет изображений для обработки с целью удаления дубликатов.| IMAGE| Да| -  
`порог сходства`| Порог схожести (0-1). Более высокое значение означает большее сходство. Изображения выше этого порога считаются дубликатами. (по умолчанию: 0.95)| FLOAT| Нет| 0.0 - 1.0  
  
## Выходные параметры

Имя выхода| Описание| Тип данных  
---|---|---  
`изображения`| Отфильтрованный список изображений с удаленными дубликатами.| IMAGE  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ImageDeduplication/ru.md)

* * *

**Source fingerprint (SHA-256):** `8904f9dee4ca911821e76d2317983cbc230c4821a9ee7876180bd7dbe42b9a54`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/ImageDeduplication.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/ImageDeduplication)

[Удалить фон](https://docs.comfy.org/ru/built-in-nodes/RemoveBackground)[Изображение из партии](https://docs.comfy.org/ru/built-in-nodes/ImageFromBatch)

---
url: https://docs.comfy.org/ru/built-in-nodes/GetImageSize/
title: \u041f\u043e\u043b\u0443\u0447\u0438\u0442\u044c \u0440\u0430\u0437\u043c\u0435\u0440 \u0438\u0437\u043e\u0431\u0440\u0430\u0436\u0435\u043d\u0438\u044f - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:24.016383+00:00
---

# Получить размер изображения - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/GetImageSize/

изображение

# Получить размер изображения - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

GetImageSize считывает входное изображение и возвращает его ширину, высоту и размер пакета.

Копировать страницуКопировать страницу

GetImageSize считывает входное изображение и возвращает его ширину, высоту и размер пакета. Узел также отображает эти измеренные значения непосредственно в интерфейсе узла.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`изображение`| Входное изображение, из которого извлекаются ширина, высота и размер пакета| IMAGE| Да| -  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`width`| Ширина входного изображения в пикселях| INT  
`height`| Высота входного изображения в пикселях| INT  
`batch_size`| Количество изображений, содержащихся во входном пакете| INT  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/GetImageSize/ru.md)

* * *

**Source fingerprint (SHA-256):** `dc29add37a3362384e63cb1e57f03758a82f77811c78797fdffd486462cb19b8`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/GetImageSize.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/GetImageSize)

[Пустое изображение](https://docs.comfy.org/ru/built-in-nodes/EmptyImage)[Партия изображений](https://docs.comfy.org/ru/built-in-nodes/ImageBatch)

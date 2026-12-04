---
url: https://docs.comfy.org/ru/built-in-nodes/MergeImageLists/
title: \u041e\u0431\u044a\u0435\u0434\u0438\u043d\u0438\u0442\u044c \u0441\u043f\u0438\u0441\u043a\u0438 \u0438\u0437\u043e\u0431\u0440\u0430\u0436\u0435\u043d\u0438\u0439 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:40.542130+00:00
---

# Объединить списки изображений - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/MergeImageLists/

Batch

# Объединить списки изображений - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Это документация была создана с помощью ИИ.

Копировать страницуКопировать страницу

Это документация была создана с помощью ИИ. Если вы нашли ошибки или у вас есть предложения по улучшению, пожалуйста, не стесняйтесь внести свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/MergeImageLists/en.md) Узел Merge Image Lists объединяет несколько отдельных списков изображений в один непрерывный список. Он работает, собирая все изображения из каждого подключенного входа и добавляя их друг за другом в порядке поступления. Это полезно для организации или пакетной обработки изображений из разных источников для дальнейшей работы.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`изображения`| Список изображений для объединения. Этот вход может принимать несколько подключений, и каждый подключенный список будет объединен в итоговый выходной список.| IMAGE| Да| -  
  
**Примечание:** Этот узел предназначен для получения нескольких входов. Вы можете подключить несколько списков изображений к одному входному сокету `images`. Узел автоматически объединит все изображения из всех подключенных списков в один выходной список.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`изображения`| Единый объединенный список, содержащий все изображения из каждого подключенного входного списка.| IMAGE  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/MergeImageLists/ru.md)

* * *

**Source fingerprint (SHA-256):** `8fc53091b817a5036aae022aa841ba11fae0ed3242a969f5ae9072f48e061366`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/MergeImageLists.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/MergeImageLists)

[Объединить список тайлов в изображение](https://docs.comfy.org/ru/built-in-nodes/ImageMergeTileList)[Перепаковать изображения](https://docs.comfy.org/ru/built-in-nodes/RebatchImages)

---
url: https://docs.comfy.org/ru/built-in-nodes/TruncateText/
title: \u041e\u0431\u0440\u0435\u0437\u0430\u0442\u044c \u0442\u0435\u043a\u0441\u0442 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:16.146574+00:00
---

# Обрезать текст - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/TruncateText/

Text

# Обрезать текст - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Эта документация была создана с помощью ИИ.

Копировать страницуКопировать страницу

Эта документация была создана с помощью ИИ. Если вы нашли ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/TruncateText/en.md) Этот узел сокращает текст, обрезая его до заданной максимальной длины. Он принимает любой входной текст и возвращает только первую часть, содержащую указанное количество символов. Это простой способ гарантировать, что текст не превышает определенный размер.

## Входные параметры

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`text`| Текстовая строка, подлежащая сокращению.| STRING| Да| Н/Д  
`максимальная длина`| Максимальная длина текста. Текст будет обрезан после указанного количества символов (по умолчанию: 77).| INT| Да| от 1 до 10000  
  
## Выходные данные

Имя выхода| Описание| Тип данных  
---|---|---  
`string`| Сокращенный текст, содержащий только первые `максимальная длина` символов из входных данных.| STRING  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/TruncateText/ru.md)

* * *

**Source fingerprint (SHA-256):** `271a77a910967c4fd86a07485449679fb8db89f6b3f2bf0a8fa2ff224ea2f7b2`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/TruncateText.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/TruncateText)

[Преобразовать текст в верхний регистр](https://docs.comfy.org/ru/built-in-nodes/TextToUppercase)[Генерировать текст](https://docs.comfy.org/ru/built-in-nodes/TextGenerateV2)

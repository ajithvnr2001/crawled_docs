---
url: https://docs.comfy.org/ru/built-in-nodes/PixverseTemplateNode/
title: \u0428\u0430\u0431\u043b\u043e\u043d PixVerse - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:49.175069+00:00
---

# Шаблон PixVerse - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/PixverseTemplateNode/

Pixverse

# Шаблон PixVerse - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел PixVerse Template позволяет выбрать один из доступных шаблонов для генерации видео PixVerse.

Копировать страницуКопировать страницу

Узел PixVerse Template позволяет выбрать один из доступных шаблонов для генерации видео PixVerse. Он преобразует выбранное название шаблона в соответствующий идентификатор шаблона, который требуется API PixVerse для создания видео.

## Входные параметры

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`шаблон`| Шаблон, используемый для генерации видео PixVerse. Доступные опции соответствуют предопределенным шаблонам в системе PixVerse.| STRING| Да| Доступно несколько опций  
  
## Выходные параметры

Имя выхода| Описание| Тип данных  
---|---|---  
`pixverse_template`| Идентификатор шаблона, соответствующий выбранному названию шаблона, который может использоваться другими узлами PixVerse для генерации видео.| STRING  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/PixverseTemplateNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `d6ea1eb1cc9a7d33cf69f101990e601189726b9ef9e199fe211087f7070f35d0`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/PixverseTemplateNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/PixverseTemplateNode)

[PixVerse: изображение в видео](https://docs.comfy.org/ru/built-in-nodes/PixverseImageToVideoNode)[PixVerse: текст в видео](https://docs.comfy.org/ru/built-in-nodes/PixverseTextToVideoNode)

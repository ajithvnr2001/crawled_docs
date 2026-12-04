---
url: https://docs.comfy.org/ru/built-in-nodes/SplitImageWithAlpha/
title: \u0420\u0430\u0437\u0434\u0435\u043b\u0438\u0442\u044c \u0438\u0437\u043e\u0431\u0440\u0430\u0436\u0435\u043d\u0438\u0435 \u0441 \u0430\u043b\u044c\u0444\u0430-\u043a\u0430\u043d\u0430\u043b\u043e\u043c - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:09.549694+00:00
---

# Разделить изображение с альфа-каналом - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/SplitImageWithAlpha/

Compositing

# Разделить изображение с альфа-каналом - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел SplitImageWithAlpha предназначен для разделения цветовой и альфа-составляющих изображения.

Копировать страницуКопировать страницу

Узел `SplitImageWithAlpha` предназначен для разделения цветовой и альфа-составляющих изображения. Он обрабатывает входной тензор изображения, извлекая RGB-каналы в качестве цветового компонента и альфа-канал в качестве компонента прозрачности, что упрощает операции, требующие отдельной работы с этими аспектами изображения.

## Входные параметры

Параметр| Описание| Тип данных  
---|---|---  
`изображение`| Параметр `изображение` представляет собой входной тензор изображения, из которого необходимо выделить RGB- и альфа-каналы. Он имеет решающее значение для операции, так как предоставляет исходные данные для разделения.| `IMAGE`  
  
## Выходные параметры

Параметр| Описание| Тип данных  
---|---|---  
`изображение`| Выходной параметр `изображение` представляет собой выделенные RGB-каналы входного изображения, предоставляя цветовой компонент без информации о прозрачности.| `IMAGE`  
`mask`| Выходной параметр `mask` представляет собой выделенный альфа-канал входного изображения, предоставляя информацию о прозрачности.| `MASK`  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/SplitImageWithAlpha/ru.md)

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/SplitImageWithAlpha.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/SplitImageWithAlpha)

[Составное изображение Портера-Даффа](https://docs.comfy.org/ru/built-in-nodes/PorterDuffImageComposite)[Разделить каналы изображения](https://docs.comfy.org/ru/built-in-nodes/SplitImageChannels)

---
url: https://docs.comfy.org/ru/built-in-nodes/IdeogramVectorImageToSVGApi/
title: Ideogram Vector: \u0438\u0437\u043e\u0431\u0440\u0430\u0436\u0435\u043d\u0438\u0435 \u0432 SVG - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:27.895537+00:00
---

# Ideogram Vector: изображение в SVG - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/IdeogramVectorImageToSVGApi/

Image

# Ideogram Vector: изображение в SVG - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел преобразует изображение в редактируемый SVG с помощью Ideogram Vector.

Копировать страницуКопировать страницу

Этот узел преобразует изображение в редактируемый SVG с помощью Ideogram Vector. Результатом является векторная разметка, а не растровое изображение, поэтому трассированные фигуры остаются редактируемыми в векторном редакторе. Прозрачные области изображения с альфа-каналом остаются прозрачными.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`модель`| Используемая модель. По умолчанию: `"ideogram-vector-1"`.| DYNAMIC_COMBO| Да| `"ideogram-vector-1"`  
`image`| Изображение для преобразования. Пакетный вход обрабатывается изображение за изображением, а полученные SVG возвращаются вместе.| IMAGE| Да| -  
`mode`| `"simple"` трассирует меньшее количество более крупных фигур; `"default"` сохраняет более мелкие детали. По умолчанию: `"default"`.| COMBO| Да| `"simple"`  
`"default"`  
  
**Ограничения:**

  * Изображения, у которых длина самой длинной стороны превышает 2048 пикселей, масштабируются в меньшую сторону перед загрузкой.



## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`SVG`| Преобразованное изображение в виде редактируемой векторной разметки.| SVG  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/IdeogramVectorImageToSVGApi/ru.md)

* * *

**Source fingerprint (SHA-256):** `6553291e9d887b31485b9cbf8f6ced4186470eb47e8621ebb0f4e5df6542123e`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/IdeogramVectorImageToSVGApi.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/IdeogramVectorImageToSVGApi)

[Ideogram Vector Generate SVG](https://docs.comfy.org/ru/built-in-nodes/IdeogramVectorGenerateApi)[Изображение MiniMax H3](https://docs.comfy.org/ru/built-in-nodes/MinimaxH3ImageNode)

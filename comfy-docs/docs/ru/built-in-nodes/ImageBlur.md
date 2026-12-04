---
url: https://docs.comfy.org/ru/built-in-nodes/ImageBlur/
title: \u0420\u0430\u0437\u043c\u044b\u0442\u0438\u0435 \u0438\u0437\u043e\u0431\u0440\u0430\u0436\u0435\u043d\u0438\u044f - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:28.103970+00:00
---

# Размытие изображения - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/ImageBlur/

Filters

# Размытие изображения - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел ImageBlur применяет размытие по Гауссу к изображению, позволяя смягчить края, уменьшить детализацию и шум.

Копировать страницуКопировать страницу

Узел `ImageBlur` применяет размытие по Гауссу к изображению, позволяя смягчить края, уменьшить детализацию и шум. Он обеспечивает контроль над интенсивностью и распространением размытия через параметры.

## Входные параметры

Поле| Описание| Тип данных  
---|---|---  
`изображение`| Входное изображение для размытия. Это основной объект применения эффекта размытия.| `IMAGE`  
`радиус_размытия`| Определяет радиус эффекта размытия. Больший радиус приводит к более выраженному размытию.| `INT`  
`сигма`| Управляет распространением размытия. Более высокое значение sigma означает, что размытие будет затрагивать более широкую область вокруг каждого пикселя.| `FLOAT`  
  
## Выходные параметры

Поле| Описание| Тип данных  
---|---|---  
`изображение`| На выходе получается размытая версия входного изображения, степень размытия определяется входными параметрами.| `IMAGE`  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ImageBlur/ru.md)

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/ImageBlur.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/ImageBlur)

[Смешивание изображений](https://docs.comfy.org/ru/built-in-nodes/ImageBlend)[Квантизация изображения](https://docs.comfy.org/ru/built-in-nodes/ImageQuantize)

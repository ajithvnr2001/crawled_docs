---
url: https://docs.comfy.org/ru/built-in-nodes/ImageRotate/
title: \u041f\u043e\u0432\u043e\u0440\u043e\u0442 \u0438\u0437\u043e\u0431\u0440\u0430\u0436\u0435\u043d\u0438\u044f - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:29.283856+00:00
---

# Поворот изображения - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/ImageRotate/

Transform

# Поворот изображения - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел ImageRotate поворачивает входное изображение на заданные углы.

Копировать страницуКопировать страницу

Узел ImageRotate поворачивает входное изображение на заданные углы. Он поддерживает четыре варианта поворота: без поворота, на 90 градусов по часовой стрелке, на 180 градусов и на 270 градусов по часовой стрелке. Поворот выполняется с помощью эффективных операций с тензорами, которые сохраняют целостность данных изображения.

## Входные параметры

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`изображение`| Входное изображение для поворота| IMAGE| Да| -  
`вращение`| Угол поворота, применяемый к изображению (по умолчанию: “none”)| STRING| Да| ”none"  
"90 degrees"  
"180 degrees"  
"270 degrees”  
  
## Выходные параметры

Имя выхода| Описание| Тип данных  
---|---|---  
`изображение`| Повернутое выходное изображение| IMAGE  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ImageRotate/ru.md)

* * *

**Source fingerprint (SHA-256):** `068946b31ebe87b2524a1e628b5bc0a3da7367d7252fa7afafe96bcbb174747d`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/ImageRotate.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/ImageRotate)

[Добавить поля к изображению для выкрашивания](https://docs.comfy.org/ru/built-in-nodes/ImagePadForOutpaint)[Сшивание изображений](https://docs.comfy.org/ru/built-in-nodes/ImageStitch)

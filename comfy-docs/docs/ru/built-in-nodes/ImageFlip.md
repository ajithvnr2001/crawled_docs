---
url: https://docs.comfy.org/ru/built-in-nodes/ImageFlip/
title: \u041f\u0435\u0440\u0435\u0432\u043e\u0440\u043e\u0442 \u0438\u0437\u043e\u0431\u0440\u0430\u0436\u0435\u043d\u0438\u044f - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:28.629061+00:00
---

# Переворот изображения - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/ImageFlip/

Transform

# Переворот изображения - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел ImageFlip выполняет отражение изображений по различным осям.

Копировать страницуКопировать страницу

Узел ImageFlip выполняет отражение изображений по различным осям. Он может отражать изображения вертикально по оси X или горизонтально по оси Y. Для выполнения отражения узел использует операции torch.flip в зависимости от выбранного метода.

## Входные параметры

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`изображение`| Входное изображение для отражения| IMAGE| Да| -  
`метод переворота`| Направление отражения (по умолчанию: “x-axis: vertically”)| STRING| Да| ”x-axis: vertically"  
"y-axis: horizontally”  
  
## Выходные параметры

Имя выхода| Описание| Тип данных  
---|---|---  
`изображение`| Результирующее отражённое изображение| IMAGE  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ImageFlip/ru.md)

* * *

**Source fingerprint (SHA-256):** `5cb9949c53653192b1a696179351976c3a87e2e7afc4634624b4d827ad75b527`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/ImageFlip.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/ImageFlip)

[Обрезка изображения](https://docs.comfy.org/ru/built-in-nodes/ImageCropV2)[Добавить поля к изображению для выкрашивания](https://docs.comfy.org/ru/built-in-nodes/ImagePadForOutpaint)

---
url: https://docs.comfy.org/ru/built-in-nodes/ImageUpscaleWithModel/
title: \u0410\u043f\u0441\u043a\u0435\u0439\u043b \u0438\u0437\u043e\u0431\u0440\u0430\u0436\u0435\u043d\u0438\u044f (\u0441 \u0438\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u043d\u0438\u0435\u043c \u043c\u043e\u0434\u0435\u043b\u0438) - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:29.812943+00:00
---

# Апскейл изображения (с использованием модели) - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/ImageUpscaleWithModel/

Upscaling

# Апскейл изображения (с использованием модели) - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел предназначен для увеличения разрешения изображений с использованием указанной модели апскейла.

Копировать страницуКопировать страницу

Этот узел предназначен для увеличения разрешения изображений с использованием указанной модели апскейла. Он эффективно управляет процессом апскейла, адаптируя изображение к соответствующему устройству, оптимизируя использование памяти и применяя модель апскейла блочным способом для предотвращения потенциальных ошибок нехватки памяти.

## Входы

Параметр| Описание| Comfy dtype  
---|---|---  
`модель_апскейла`| Модель апскейла, используемая для увеличения разрешения изображения. Имеет решающее значение для определения алгоритма апскейла и его параметров.| `UPSCALE_MODEL`  
`изображение`| Изображение, подлежащее увеличению разрешения. Этот вход необходим для определения исходного содержимого, которое будет подвергнуто процессу апскейла.| `IMAGE`  
  
## Выходы

Параметр| Описание| Тип данных  
---|---|---  
`изображение`| Увеличенное изображение, обработанное моделью апскейла. Этот выход является результатом операции апскейла, демонстрируя улучшенное разрешение или качество.| `IMAGE`  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ImageUpscaleWithModel/ru.md)

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/ImageUpscaleWithModel.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/ImageUpscaleWithModel)

[Масштабировать изображение до общего количества пикселей](https://docs.comfy.org/ru/built-in-nodes/ImageScaleToTotalPixels)[WanDancerPadKeyframes](https://docs.comfy.org/ru/built-in-nodes/WanDancerPadKeyframes)

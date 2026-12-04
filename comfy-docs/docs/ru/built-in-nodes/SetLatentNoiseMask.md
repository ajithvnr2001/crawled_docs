---
url: https://docs.comfy.org/ru/built-in-nodes/SetLatentNoiseMask/
title: \u0423\u0441\u0442\u0430\u043d\u043e\u0432\u0438\u0442\u044c \u043c\u0430\u0441\u043a\u0443 \u0448\u0443\u043c\u0430 \u043b\u0430\u0442\u0435\u043d\u0442\u0430 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:06.817530+00:00
---

# Установить маску шума латента - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/SetLatentNoiseMask/

Latent

# Установить маску шума латента - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел предназначен для применения шумовой маски к набору скрытых (latent) семплов.

Копировать страницуКопировать страницу

Этот узел предназначен для применения шумовой маски к набору скрытых (latent) семплов. Он изменяет входные семплы, интегрируя заданную маску, тем самым изменяя их шумовые характеристики.

## Входы

Параметр| Описание| Тип данных  
---|---|---  
`образцы`| Скрытые семплы, к которым будет применена шумовая маска. Этот параметр необходим для определения базового содержимого, которое будет изменено.| `LATENT`  
`маска`| Маска, применяемая к скрытым семплам. Она определяет области и интенсивность изменения шума внутри семплов.| `MASK`  
  
## Выходы

Параметр| Описание| Тип данных  
---|---|---  
`latent`| Измененные скрытые семплы с примененной шумовой маской.| `LATENT`  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/SetLatentNoiseMask/ru.md)

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/SetLatentNoiseMask.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/SetLatentNoiseMask)

[Сохранить латент](https://docs.comfy.org/ru/built-in-nodes/SaveLatent)[TrimVideoLatent](https://docs.comfy.org/ru/built-in-nodes/TrimVideoLatent)

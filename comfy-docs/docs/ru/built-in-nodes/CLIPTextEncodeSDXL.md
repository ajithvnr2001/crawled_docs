---
url: https://docs.comfy.org/ru/built-in-nodes/CLIPTextEncodeSDXL/
title: \u041a\u043e\u0434\u0438\u0440\u043e\u0432\u0430\u043d\u0438\u0435 \u0442\u0435\u043a\u0441\u0442\u0430 CLIP SDXL - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:11.999480+00:00
---

# Кодирование текста CLIP SDXL - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/CLIPTextEncodeSDXL/

Stable Diffusion

# Кодирование текста CLIP SDXL - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел предназначен для кодирования текстового ввода с помощью модели CLIP, специально адаптированной для архитектуры SDXL.

Копировать страницуКопировать страницу

Этот узел предназначен для кодирования текстового ввода с помощью модели CLIP, специально адаптированной для архитектуры SDXL. Он использует двойную систему кодировщиков (CLIP-L и CLIP-G) для обработки текстовых описаний, что обеспечивает более точную генерацию изображений.

## Входные параметры

Параметр| Описание| Тип данных  
---|---|---  
`clip`| Экземпляр модели CLIP, используемый для кодирования текста.| CLIP  
`ширина`| Задает ширину изображения в пикселях, по умолчанию 1024.| INT  
`высота`| Задает высоту изображения в пикселях, по умолчанию 1024.| INT  
`обрезка_ширины`| Ширина области кадрирования в пикселях, по умолчанию 0.| INT  
`обрезка_высоты`| Высота области кадрирования в пикселях, по умолчанию 0.| INT  
`целевая_ширина`| Целевая ширина выходного изображения, по умолчанию 1024.| INT  
`целевая_высота`| Целевая высота выходного изображения, по умолчанию 1024.| INT  
`текст_g`| Глобальное текстовое описание для общего описания сцены.| STRING  
`текст_l`| Локальное текстовое описание для детального описания.| STRING  
  
## Выходные параметры

Параметр| Описание| Тип данных  
---|---|---  
`CONDITIONING`| Содержит закодированный текст и условную информацию, необходимую для генерации изображения.| CONDITIONING  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/CLIPTextEncodeSDXL/ru.md)

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/CLIPTextEncodeSDXL.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/CLIPTextEncodeSDXL)

[Кодирование текста CLIP SD3](https://docs.comfy.org/ru/built-in-nodes/CLIPTextEncodeSD3)[Кодирование текста CLIP SDXL Refinement](https://docs.comfy.org/ru/built-in-nodes/CLIPTextEncodeSDXLRefiner)

---
url: https://docs.comfy.org/ru/built-in-nodes/CLIPTextEncodeFlux/
title: \u041a\u043e\u0434\u0438\u0440\u043e\u0432\u0430\u043d\u0438\u0435 \u0442\u0435\u043a\u0441\u0442\u0430 CLIP Flux - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:11.611859+00:00
---

# Кодирование текста CLIP Flux - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/CLIPTextEncodeFlux/

FLUX

# Кодирование текста CLIP Flux - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

CLIPTextEncodeFlux — это узел текстового кодирования, разработанный для архитектуры Flux.

Копировать страницуКопировать страницу

`CLIPTextEncodeFlux` — это узел текстового кодирования, разработанный для архитектуры Flux. Он обрабатывает два отдельных текстовых входа через разные энкодеры — CLIP-L и T5XXL — и объединяет их с масштабом guidance, формируя единый выход conditioning для генерации изображений.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`clip`| Модель CLIP, поддерживающая архитектуру Flux, включая оба энкодера CLIP-L и T5XXL.| CLIP| Да| -  
`clip_l`| Текстовый вход, обрабатываемый энкодером CLIP-L. Подходит для кратких описаний ключевыми словами, например стиля или темы. Поддерживает многострочный ввод и динамические промпты.| STRING| Да| -  
`t5xxl`| Текстовый вход, обрабатываемый энкодером T5XXL. Подходит для подробных описаний на естественном языке, выражающих сложные сцены и детали. Поддерживает многострочный ввод и динамические промпты.| STRING| Да| -  
`руководство`| Управляет влиянием текстовых условий на процесс генерации. Более высокие значения означают более строгое следование тексту. По умолчанию: 3.5. Регулируется с шагом 0.1.| FLOAT| Да| 0.0 - 100.0  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`CONDITIONING`| Содержит объединённые эмбеддинги от обоих энкодеров и параметр guidance, используемые для условной генерации изображений.| CONDITIONING  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/CLIPTextEncodeFlux/ru.md)

* * *

**Source fingerprint (SHA-256):** `022928fa6917102f5dc599364df9541b2451b42eb36a11813931b5fd71990b74`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/CLIPTextEncodeFlux.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/CLIPTextEncodeFlux)

[CosmosPredict2ImageToVideoLatent](https://docs.comfy.org/ru/built-in-nodes/CosmosPredict2ImageToVideoLatent)[Промпт макета FLUX 3 Image](https://docs.comfy.org/ru/built-in-nodes/Flux3LayoutPrompt)

---
url: https://docs.comfy.org/ru/built-in-nodes/CLIPTextEncodeHiDream/
title: CLIPTextEncodeHiDream - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:11.927777+00:00
---

# CLIPTextEncodeHiDream - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/CLIPTextEncodeHiDream/

Hidream

# CLIPTextEncodeHiDream - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел CLIPTextEncodeHiDream обрабатывает четыре отдельных текстовых входа с использованием различных языковых моделей (CLIP-L, CLIP-G

Копировать страницуКопировать страницу

Узел CLIPTextEncodeHiDream обрабатывает четыре отдельных текстовых входа с использованием различных языковых моделей (CLIP-L, CLIP-G, T5-XXL и LLaMA) и объединяет их в единый выход conditioning. Он токенизирует каждый текстовый вход соответствующей моделью и кодирует их вместе с помощью подхода запланированного кодирования, что обеспечивает более сложное текстовое conditioning за счёт одновременного использования нескольких языковых моделей.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`clip`| Модель CLIP, используемая для токенизации и кодирования| CLIP| Да| -  
`clip_l`| Текстовый вход для обработки моделью CLIP-L. Поддерживает многострочный текст и динамические промпты.| STRING| Да| -  
`clip_g`| Текстовый вход для обработки моделью CLIP-G. Поддерживает многострочный текст и динамические промпты.| STRING| Да| -  
`t5xxl`| Текстовый вход для обработки моделью T5-XXL. Поддерживает многострочный текст и динамические промпты.| STRING| Да| -  
`llama`| Текстовый вход для обработки моделью LLaMA. Поддерживает многострочный текст и динамические промпты.| STRING| Да| -  
  
**Примечание:** Все четыре текстовых входа (`clip_l`, `clip_g`, `t5xxl` и `llama`) обязательны для корректной работы, поскольку каждый из них вносит вклад в итоговый выход conditioning через процесс запланированного кодирования.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`CONDITIONING`| Совокупный выход conditioning из всех обработанных текстовых входов, закодированный с использованием метода запланированного кодирования| CONDITIONING  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/CLIPTextEncodeHiDream/ru.md)

* * *

**Source fingerprint (SHA-256):** `c5e269c17bd2dd7d7171c02598a87983a988d953dd7df285978fc25a9c896e46`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/CLIPTextEncodeHiDream.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/CLIPTextEncodeHiDream)

[Применить текстовое поле GLIGEN](https://docs.comfy.org/ru/built-in-nodes/GLIGENTextBoxApply)[Референсные изображения HiDream-O1](https://docs.comfy.org/ru/built-in-nodes/HiDreamO1ReferenceImages)

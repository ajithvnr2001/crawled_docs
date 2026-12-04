---
url: https://docs.comfy.org/ru/built-in-nodes/CLIPTextEncodeLumina2/
title: CLIP Text Encode \u0434\u043b\u044f Lumina2 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:11.771542+00:00
---

# CLIP Text Encode для Lumina2 - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/CLIPTextEncodeLumina2/

Lumina

# CLIP Text Encode для Lumina2 - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел кодирует системный запрос и пользовательский запрос с помощью модели CLIP в эмбеддинг

Копировать страницуКопировать страницу

Этот узел кодирует системный запрос и пользовательский запрос с помощью модели CLIP в эмбеддинг, который можно использовать для направления диффузионной модели на генерацию конкретных изображений. Он объединяет предопределённый системный запрос Lumina 2 с вашим пользовательским текстовым запросом и обрабатывает их через модель CLIP для создания данных кондиционирования для генерации изображений.

## Входы

Параметр| Описание| Тип данных| Обязательно| Диапазон  
---|---|---|---|---  
`system_prompt`| Lumina2 предоставляет два типа системных запросов: Superior: «Вы — ассистент, предназначенный для генерации превосходных изображений с высокой степенью соответствия изображения и текста на основе текстовых запросов или пользовательских запросов.» Alignment: «Вы — ассистент, предназначенный для генерации высококачественных изображений с наивысшей степенью соответствия изображения и текста на основе текстовых запросов.»| COMBO| Да| `"superior"`  
`"alignment"`  
`user_prompt`| Текст для кодирования. Поддерживает многострочный ввод и динамические промпты.| STRING| Да| N/A  
`clip`| Модель CLIP, используемая для кодирования текста.| CLIP| Да| N/A  
  
**Примечание:** Вход `clip` является обязательным и не может быть None. Если вход `clip` недействителен, узел выдаст ошибку, указывающую на то, что контрольная точка может не содержать действительную модель CLIP или модель текстового энкодера.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`CONDITIONING`| Кондиционирование, содержащее текстовый эмбеддинг, используемый для управления диффузионной моделью.| CONDITIONING  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/CLIPTextEncodeLumina2/ru.md)

* * *

**Source fingerprint (SHA-256):** `0c7540e6232c93b0f76c4903f5646e00a639ccb0b7720f70b5ac727513358a02`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/CLIPTextEncodeLumina2.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/CLIPTextEncodeLumina2)

[LTXV Отделить сгенерированные ключевые кадры](https://docs.comfy.org/ru/built-in-nodes/LTXVSeparateGeneratedKeyframes)[TextEncodeMageFlowEdit](https://docs.comfy.org/ru/built-in-nodes/TextEncodeMageFlowEdit)

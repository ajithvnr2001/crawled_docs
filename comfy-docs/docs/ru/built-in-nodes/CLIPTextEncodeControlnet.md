---
url: https://docs.comfy.org/ru/built-in-nodes/CLIPTextEncodeControlnet/
title: \u041a\u043e\u0434\u0438\u0440\u043e\u0432\u0430\u043d\u0438\u0435 \u0442\u0435\u043a\u0441\u0442\u0430 CLIP \u0434\u043b\u044f Controlnet - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:11.512119+00:00
---

# Кодирование текста CLIP для Controlnet - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/CLIPTextEncodeControlnet/

Conditioning

# Кодирование текста CLIP для Controlnet - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел CLIP Text Encode (Controlnet) кодирует текстовый промпт с помощью модели CLIP и добавляет полученное текстовое кодирование к существующим данным

Копировать страницуКопировать страницу

Узел CLIP Text Encode (Controlnet) кодирует текстовый промпт с помощью модели CLIP и добавляет полученное текстовое кодирование к существующим данным conditioning. Он сохраняет текстовые эмбеддинги как параметры перекрёстного внимания ControlNet внутри каждой записи conditioning, поэтому возвращаемые данные conditioning несут эту дополнительную информацию ControlNet.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`clip`| Модель CLIP, используемая для токенизации и кодирования текста| CLIP| Да| -  
`кондиционирование`| Существующие данные conditioning, которые нужно объединить с текстовым кодированием CLIP| CONDITIONING| Да| -  
`текст`| Текстовый промпт, который должен быть обработан моделью CLIP. Поддерживает многострочный текст и динамические промпты| STRING| Да| -  
  
**Примечание:** Все три входа (`clip`, `conditioning` и `text`) обязательны для работы этого узла. Вход `text` поддерживает многострочный текст и динамические промпты для гибкой обработки текста. В исходном коде этот узел помечен как экспериментальный.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`CONDITIONING`| Расширенные данные conditioning с добавленными параметрами перекрёстного внимания ControlNet (`cross_attn_controlnet` и `pooled_output_controlnet`), полученными из текстового кодирования CLIP| CONDITIONING  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/CLIPTextEncodeControlnet/ru.md)

* * *

**Source fingerprint (SHA-256):** `95a798684ca8734bfff53c7b979b320f6834dc1a9553163d0e567243761000f1`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/CLIPTextEncodeControlnet.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/CLIPTextEncodeControlnet)

[Кодирование текста CLIP (Запрос)](https://docs.comfy.org/ru/built-in-nodes/CLIPTextEncode)[Кодирование видения CLIP](https://docs.comfy.org/ru/built-in-nodes/CLIPVisionEncode)

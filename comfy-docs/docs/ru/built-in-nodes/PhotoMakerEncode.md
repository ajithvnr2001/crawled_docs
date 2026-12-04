---
url: https://docs.comfy.org/ru/built-in-nodes/PhotoMakerEncode/
title: \u041a\u043e\u0434\u0438\u0440\u043e\u0432\u0430\u043d\u0438\u0435 PhotoMaker - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:48.565915+00:00
---

# Кодирование PhotoMaker - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/PhotoMakerEncode/

Photomaker

# Кодирование PhotoMaker - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел PhotoMakerEncode объединяет эталонное изображение с текстовым запросом для создания данных кондиционирования для генерации изображений.

Копировать страницуКопировать страницу

Узел PhotoMakerEncode объединяет эталонное изображение с текстовым запросом для создания данных кондиционирования для генерации изображений. Когда текст содержит слово «photomaker», узел использует модель PhotoMaker для вставки визуальной идентичности эталонного изображения в кондиционирование в этой позиции запроса.

## Входы

Параметр| Описание| Тип данных| Обязательно| Диапазон  
---|---|---|---|---  
`photomaker`| Модель PhotoMaker, используемая для обработки эталонного изображения и создания эмбеддингов на основе изображения| PHOTOMAKER| Да| -  
`изображение`| Эталонное изображение, которое обеспечивает визуальные характеристики для кондиционирования| IMAGE| Да| -  
`clip`| Модель CLIP, используемая для токенизации и кодирования текста| CLIP| Да| -  
`текст`| Текстовый запрос для генерации кондиционирования. Поддерживает многострочный текст и динамические запросы (по умолчанию: “photograph of photomaker”)| STRING| Да| Любая строка  
  
**Примечание:** Когда текст содержит «photomaker» как отдельное слово, узел удаляет это слово из закодированного запроса и применяет идентичность эталонного изображения в этой позиции с помощью модели PhotoMaker. Если «photomaker» не найдено в тексте, узел возвращает стандартное текстовое кондиционирование без влияния изображения.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`CONDITIONING`| Данные кондиционирования, содержащие эмбеддинги текста и изображения, которые направляют генерацию изображения, а также объединённый вывод текстового кодировщика CLIP| CONDITIONING  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/PhotoMakerEncode/ru.md)

* * *

**Source fingerprint (SHA-256):** `490a90c504ade253c2bb055e0efb1eb015ba6d7faf8f2370cac188871f678986`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/PhotoMakerEncode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/PhotoMakerEncode)

[Промпт макета MOSS-Image](https://docs.comfy.org/ru/built-in-nodes/MOSSImageLayoutPrompt)[CLIPTextEncodePixArtAlpha](https://docs.comfy.org/ru/built-in-nodes/CLIPTextEncodePixArtAlpha)

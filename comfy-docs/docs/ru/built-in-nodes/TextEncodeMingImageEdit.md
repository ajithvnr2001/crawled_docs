---
url: https://docs.comfy.org/ru/built-in-nodes/TextEncodeMingImageEdit/
title: \u041a\u043e\u0434\u0438\u0440\u043e\u0432\u0430\u043d\u0438\u0435 \u0442\u0435\u043a\u0441\u0442\u0430 Ming Image Edit - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:11.852019+00:00
---

# Кодирование текста Ming Image Edit - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/TextEncodeMingImageEdit/

Ming Image

# Кодирование текста Ming Image Edit - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Text Encode Ming Image Edit кодирует текстовый промпт в conditioning для редактирования изображений Ming, при необходимости подмешивая референсные изображения.

Копировать страницуКопировать страницу

Text Encode Ming Image Edit кодирует текстовый промпт в conditioning для редактирования изображений Ming, при необходимости подмешивая референсные изображения. Промпт и референсные изображения токенизируются моделью CLIP, а при подключении VAE референсные изображения также кодируются в латентные кадры, которые добавляются к conditioning.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`clip`| Модель CLIP, используемая для токенизации промпта и референсных изображений.| CLIP| Да| -  
`vae`| Необязательный VAE, который кодирует референсные изображения в латентные кадры, добавляемые к conditioning. Без VAE изображения влияют на текстовый энкодер только через визуальный кодировщик (vision tower).| VAE| Нет| -  
`промпт`| Текстовый промпт для кодирования. Поддерживает многострочный ввод и динамические промпты.| STRING| Да| Многострочный текст  
`изображения`| Расширяемый слот: необязательные референсные изображения, которые видит текстовый энкодер и которые добавляются в латентную последовательность как чистые кадры. Подключите от 1 до 8 изображений (`image_1`, `image_2`, …); последующие изображения масштабируются под первое, и сэмплированный латент должен соответствовать его размеру. Используются только каналы RGB.| IMAGE| Нет| 0 до 8  
  
**Примечание:** Референсные изображения считываются в числовом порядке их имён слотов, пустые слоты игнорируются. Референсные латенты создаются только когда заданы и `vae`, и хотя бы одно изображение.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`CONDITIONING`| Conditioning, содержащий закодированный промпт, а также референсные латенты, если предоставлены VAE и референсные изображения.| CONDITIONING  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/TextEncodeMingImageEdit/ru.md)

* * *

**Source fingerprint (SHA-256):** `675fb3cc0af006e1284fdb2a5ca2c268c540ee92e1ede90b2359f4e3fc8ba5ea`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/TextEncodeMingImageEdit.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/TextEncodeMingImageEdit)

[TextEncodeMageFlowEdit](https://docs.comfy.org/ru/built-in-nodes/TextEncodeMageFlowEdit)[Добавить направляющую для MiniMax H3](https://docs.comfy.org/ru/built-in-nodes/MiniMaxH3AddGuide)

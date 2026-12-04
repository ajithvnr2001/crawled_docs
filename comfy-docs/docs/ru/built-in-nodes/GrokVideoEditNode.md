---
url: https://docs.comfy.org/ru/built-in-nodes/GrokVideoEditNode/
title: Grok Video Edit - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:24.753515+00:00
---

# Grok Video Edit - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/GrokVideoEditNode/

Grok

# Grok Video Edit - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел использует Grok API для редактирования существующего видео на основе текстового промпта.

Копировать страницуКопировать страницу

Этот узел использует Grok API для редактирования существующего видео на основе текстового промпта. Он загружает ваше видео, отправляет запрос ИИ-модели на изменение согласно вашему описанию и возвращает новое сгенерированное видео.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`model`| Модель ИИ для редактирования видео (по умолчанию: “grok-imagine-video”).| COMBO| Да| ”grok-imagine-video”  
`prompt`| Текстовое описание желаемого видео.| STRING| Да| N/A  
`video`| Входное видео для редактирования. Максимальная поддерживаемая длительность — 8,7 секунды, размер файла — 50 МБ.| VIDEO| Да| N/A  
`seed`| Сид, определяющий, должен ли узел перезапускаться; фактические результаты недетерминированы независимо от сида (по умолчанию: 0).| INT| Нет| от 0 до 2147483647  
  
**Ограничения:**

  * `prompt` не должен быть пустым.
  * Длительность входного `video` должна составлять от 1 до 8,7 секунды.
  * Размер файла входного `video` не должен превышать 50 МБ.

**Примечание:** Этот узел является API-узлом; для его запуска требуются аккаунт Comfy.org и ключ API. Использование тарифицируется приблизительно по $0.06 за секунду видео.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`video`| Отредактированное видео, сгенерированное моделью ИИ.| VIDEO  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/GrokVideoEditNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `7ceedff2f858bc0849b5e0d92d10ed51e7fdccd1391c6a6966561cb05999b4b1`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/GrokVideoEditNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/GrokVideoEditNode)

[Google Gemini Omni (Видео)](https://docs.comfy.org/ru/built-in-nodes/GeminiVideoOmniV2)[Grok Video Extend](https://docs.comfy.org/ru/built-in-nodes/GrokVideoExtendNode)

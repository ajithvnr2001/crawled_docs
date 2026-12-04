---
url: https://docs.comfy.org/ru/built-in-nodes/ModelNoiseScale/
title: \u041c\u0430\u0441\u0448\u0442\u0430\u0431 \u0448\u0443\u043c\u0430 \u043c\u043e\u0434\u0435\u043b\u0438 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:45.567694+00:00
---

# Масштаб шума модели - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/ModelNoiseScale/

Patch

# Масштаб шума модели - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел регулирует масштаб шума, используемый во время сэмплирования модели.

Копировать страницуКопировать страницу

Этот узел регулирует масштаб шума, используемый во время сэмплирования модели. Он создаёт копию входной модели, применяет указанный масштаб шума к её конфигурации сэмплирования и возвращает изменённую модель.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`модель`| Модель, к которой применяется настройка масштаба шума.| MODEL| Да| -  
`масштаб_шума`| Абсолютный масштаб шума при обучении. Например, HiDream-O1 base: 8.0, dev: 7.5. (по умолчанию: 1.0)| FLOAT| Да| от 0.0 до 64.0 (шаг: 0.01)  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`MODEL`| Модифицированная модель с применённым новым масштабом шума.| MODEL  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ModelNoiseScale/ru.md)

* * *

**Source fingerprint (SHA-256):** `75b0b99323fc15ff3cafc23de05a9d6b52d059494fbc229e5fb685d2908dd5d3`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/ModelNoiseScale.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/ModelNoiseScale)

[Бэкенд внимания модели](https://docs.comfy.org/ru/built-in-nodes/ModelAttentionBackend)[Выборка модели AuraFlow](https://docs.comfy.org/ru/built-in-nodes/ModelSamplingAuraFlow)

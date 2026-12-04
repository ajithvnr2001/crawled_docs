---
url: https://docs.comfy.org/ru/built-in-nodes/ModelAttentionBackend/
title: \u0411\u044d\u043a\u0435\u043d\u0434 \u0432\u043d\u0438\u043c\u0430\u043d\u0438\u044f \u043c\u043e\u0434\u0435\u043b\u0438 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:44.767228+00:00
---

# Бэкенд внимания модели - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/ModelAttentionBackend/

Patch

# Бэкенд внимания модели - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел выбирает реализацию dense attention для модели, клонирует модель, применяет выбранный бэкенд и возвращает пропатченную копию.

Копировать страницуКопировать страницу

Этот узел выбирает реализацию dense attention для модели, клонирует модель, применяет выбранный бэкенд и возвращает пропатченную копию. При использовании с Block Sparse Attention этот бэкенд применяется всякий раз, когда sparse attention неактивно или не поддерживается. Если выбранный бэкенд недоступен, узел автоматически переключается на PyTorch attention.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`model`| Модель, которую нужно пропатчить.| MODEL| Да|   
`attention`| Применяемый бэкенд dense attention. Comfy Kitchen attention использует квантованное INT8 attention и доступен только на GPU Nvidia и AMD. По умолчанию: “pytorch attention”. Если выбранный бэкенд недоступен, в качестве запасного используется PyTorch attention.| COMBO| Да| ”pytorch attention"  
"comfy kitchen attention”  
  
Примечание. Опция “comfy kitchen attention” отображается только в том случае, если модуль Comfy Kitchen INT8 attention доступен в текущей среде.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`model`| Клон входной модели с применённым выбранным бэкендом attention.| MODEL  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ModelAttentionBackend/ru.md)

* * *

**Source fingerprint (SHA-256):** `4f6e4800c2a3bb09b47b7c8f0481e1b6de3070f57234e610df5d3ce60dfdb309`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/ModelAttentionBackend.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/ModelAttentionBackend)

[Контекстные окна (Ручная настройка)](https://docs.comfy.org/ru/built-in-nodes/ContextWindowsManual)[Масштаб шума модели](https://docs.comfy.org/ru/built-in-nodes/ModelNoiseScale)

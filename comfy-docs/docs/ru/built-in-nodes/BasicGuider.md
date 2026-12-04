---
url: https://docs.comfy.org/ru/built-in-nodes/BasicGuider/
title: \u041e\u0441\u043d\u043e\u0432\u043d\u043e\u0439 \u0433\u0438\u0434 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:06.581639+00:00
---

# Основной гид - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/BasicGuider/

Guiders

# Основной гид - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел BasicGuider создаёт простой механизм управления для процесса семплирования.

Копировать страницуКопировать страницу

Узел BasicGuider создаёт простой механизм управления для процесса семплирования. Он принимает модель и данные кондиционирования в качестве входных данных и создаёт объект guider, который можно использовать для управления процессом генерации во время семплирования. Этот узел обеспечивает базовую функциональность управления, необходимую для контролируемой генерации.

## Входы

Параметр| Описание| Тип данных| Обязательность| Диапазон  
---|---|---|---|---  
`модель`| Модель, используемая для управления| MODEL| Да| -  
`кондиционирование`| Данные кондиционирования, управляющие процессом генерации| CONDITIONING| Да| -  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`GUIDER`| Объект guider, который можно использовать во время процесса семплирования для управления генерацией| GUIDER  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/BasicGuider/ru.md)

* * *

**Source fingerprint (SHA-256):** `8ea6b56be58ae99baaf13a04c4fadbf8ad921801d8f2ce2aecce768cc34a3b20`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/BasicGuider.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/BasicGuider)

[Пользовательский сэмплер (Расширенный)](https://docs.comfy.org/ru/built-in-nodes/SamplerCustomAdvanced)[CFG Гид](https://docs.comfy.org/ru/built-in-nodes/CFGGuider)

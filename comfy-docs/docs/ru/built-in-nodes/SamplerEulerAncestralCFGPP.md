---
url: https://docs.comfy.org/ru/built-in-nodes/SamplerEulerAncestralCFGPP/
title: \u0421\u044d\u043c\u043f\u043b\u0435\u0440 \u042d\u0439\u043b\u0435\u0440\u0430 (\u0410\u043d\u0430\u0441\u0442\u0440.) CFG++ - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:01.048718+00:00
---

# Сэмплер Эйлера (Анастр.) CFG++ - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/SamplerEulerAncestralCFGPP/

Samplers

# Сэмплер Эйлера (Анастр.) CFG++ - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел SamplerEulerAncestralCFG++ создаёт сэмплер, который использует метод Euler Ancestral с classifier-free guidance (CFG++) для генерации изображений.

Копировать страницуКопировать страницу

Узел SamplerEulerAncestralCFG++ создаёт сэмплер, который использует метод Euler Ancestral с classifier-free guidance (CFG++) для генерации изображений. Этот сэмплер сочетает методы ancestral-сэмплирования с условным управлением, чтобы создавать разнообразные вариации изображений, сохраняя согласованность, и позволяет выполнять тонкую настройку через параметры, управляющие шумом и корректировкой размера шага.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`eta`| Управляет размером шага во время сэмплирования; более высокие значения приводят к более агрессивным обновлениям (по умолчанию: 1.0)| FLOAT| Да| 0.0 - 1.0  
`s_noise`| Регулирует количество шума, добавляемого в процессе сэмплирования (по умолчанию: 1.0)| FLOAT| Да| 0.0 - 10.0  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`sampler`| Возвращает настроенный объект сэмплера, который можно использовать в пайплайне генерации изображений| SAMPLER  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/SamplerEulerAncestralCFGPP/ru.md)

* * *

**Source fingerprint (SHA-256):** `de83cb4c3e9aeee60f1554ad1af8181adb4fa62e3d23cec02a6f4396b96500c1`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/SamplerEulerAncestralCFGPP.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/SamplerEulerAncestralCFGPP)

[Сэмплер Эйлера (Анастр.)](https://docs.comfy.org/ru/built-in-nodes/SamplerEulerAncestral)[SamplerLCM](https://docs.comfy.org/ru/built-in-nodes/SamplerLCM)

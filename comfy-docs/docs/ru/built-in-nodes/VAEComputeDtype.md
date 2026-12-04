---
url: https://docs.comfy.org/ru/built-in-nodes/VAEComputeDtype/
title: \u0422\u0438\u043f \u0434\u0430\u043d\u043d\u044b\u0445 \u0432\u044b\u0447\u0438\u0441\u043b\u0435\u043d\u0438\u0439 VAE - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:17.316799+00:00
---

# Тип данных вычислений VAE - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/VAEComputeDtype/

Debug

# Тип данных вычислений VAE - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел задаёт dtype вычислений, используемый при кодировании или декодировании VAE, не изменяя остальную часть графа модели.

Копировать страницуКопировать страницу

Этот узел задаёт dtype вычислений, используемый при кодировании или декодировании VAE, не изменяя остальную часть графа модели. Он возвращает копию входного VAE с запрошенной точностью, поэтому рабочий процесс может запускать одну ветвь с более высокой точностью, пока другие остаются без изменений. «default» сохраняет текущий dtype вычислений, уже используемый входным VAE.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`vae`| VAE, который нужно настроить. Узел работает с копией, поэтому подключённый VAE не изменяется.| VAE| Да| -  
`dtype`| dtype вычислений для кодирования и декодирования VAE. «default» сохраняет dtype вычислений входного VAE (по умолчанию: «default»).| COMBO| Да| ”default"  
"fp32"  
"fp16"  
"bf16”  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`vae`| Копия VAE с применённым выбранным dtype вычислений.| VAE  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/VAEComputeDtype/ru.md)

* * *

**Source fingerprint (SHA-256):** `239e5829d76b4bd43ec300fc2b7c8c408b5bd4a93918da417ecf43817aee3e12`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/VAEComputeDtype.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/VAEComputeDtype)

[ModelComputeDtype](https://docs.comfy.org/ru/built-in-nodes/ModelComputeDtype)[CFGNorm](https://docs.comfy.org/ru/built-in-nodes/CFGNorm)

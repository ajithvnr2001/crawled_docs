---
url: https://docs.comfy.org/ru/built-in-nodes/FluxKontextMultiReferenceLatentMethod/
title: FluxKontextMultiReferenceLatentMethod - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:22.219012+00:00
---

# FluxKontextMultiReferenceLatentMethod - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/FluxKontextMultiReferenceLatentMethod/

FLUX

# FluxKontextMultiReferenceLatentMethod - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел FluxKontextMultiReferenceLatentMethod обновляет данные кондиционирования, сохраняя в них выбранный метод эталонных латентов.

Копировать страницуКопировать страницу

Узел FluxKontextMultiReferenceLatentMethod обновляет данные кондиционирования, сохраняя в них выбранный метод эталонных латентов. Сохранённый метод затем используется, когда эталонные латенты обрабатываются на последующих шагах генерации. Этот узел помечен как экспериментальный и относится к системе кондиционирования Flux.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`кондиционирование`| Данные кондиционирования, которые нужно изменить с помощью метода эталонных латентов| CONDITIONING| Да| -  
`метод_референтных_латентов`| Метод, используемый для обработки эталонных латентов. Если выбрано значение, содержащее “uxo” или “uso”, перед сохранением оно преобразуется в “uxo”. Этот параметр помечен как расширенный.| COMBO| Да| `"offset"`  
`"index"`  
`"uxo/uno"`  
`"index_timestep_zero"`  
`"index_timestep_zero_isolated"`  
`"index_timestep_zero_text_start"`  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`conditioning`| Изменённые данные кондиционирования с применённым методом эталонных латентов| CONDITIONING  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/FluxKontextMultiReferenceLatentMethod/ru.md)

* * *

**Source fingerprint (SHA-256):** `de2e3d34f9e47a90ff37300489bffef8082eb92deefbc2ce338b17b0d853ac77`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/FluxKontextMultiReferenceLatentMethod.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/FluxKontextMultiReferenceLatentMethod)

[FluxKontextImageScale](https://docs.comfy.org/ru/built-in-nodes/FluxKontextImageScale)[Применить текстовое поле GLIGEN](https://docs.comfy.org/ru/built-in-nodes/GLIGENTextBoxApply)

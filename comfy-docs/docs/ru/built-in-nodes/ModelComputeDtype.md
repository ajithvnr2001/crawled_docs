---
url: https://docs.comfy.org/ru/built-in-nodes/ModelComputeDtype/
title: ModelComputeDtype - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:44.212298+00:00
---

# ModelComputeDtype - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/ModelComputeDtype/

Debug

# ModelComputeDtype - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел ModelComputeDtype изменяет вычислительный тип данных (точность), используемый моделью во время обработки.

Копировать страницуКопировать страницу

Узел ModelComputeDtype изменяет вычислительный тип данных (точность), используемый моделью во время обработки. Он создает копию входной модели и применяет выбранную настройку точности, что может помочь оптимизировать использование памяти и производительность в зависимости от вашего оборудования. Это полезно для отладки и тестирования различных конфигураций точности.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`модель`| Входная модель для изменения с новым вычислительным типом данных| MODEL| Да| -  
`dtype`| Вычислительный тип данных, применяемый к модели (по умолчанию: “default”). Этот параметр помечен как расширенный.| COMBO| Да| ”default"  
"fp32"  
"fp16"  
"bf16”  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`model`| Измененная модель с примененным новым вычислительным типом данных| MODEL  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ModelComputeDtype/ru.md)

* * *

**Source fingerprint (SHA-256):** `ad9c39e1217fd2e343ad4f49df9d1acabbc4708966dadec5340bb975adb59854`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/ModelComputeDtype.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/ModelComputeDtype)

[Ленивый кэш](https://docs.comfy.org/ru/built-in-nodes/LazyCache)[Тип данных вычислений VAE](https://docs.comfy.org/ru/built-in-nodes/VAEComputeDtype)

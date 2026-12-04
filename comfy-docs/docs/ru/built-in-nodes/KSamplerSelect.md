---
url: https://docs.comfy.org/ru/built-in-nodes/KSamplerSelect/
title: \u0412\u044b\u0431\u043e\u0440 KSampler - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:30.357372+00:00
---

# Выбор KSampler - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/KSamplerSelect/

Samplers

# Выбор KSampler - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел KSamplerSelect предназначен для выбора конкретного сэмплера на основе указанного имени сэмплера.

Копировать страницуКопировать страницу

Узел KSamplerSelect предназначен для выбора конкретного сэмплера на основе указанного имени сэмплера. Он абстрагирует сложность выбора сэмплера, позволяя пользователям легко переключаться между различными стратегиями сэмплирования для своих задач.

## Входные параметры

Параметр| Описание| Тип данных  
---|---|---  
`название_сэмплера`| Указывает имя сэмплера, который необходимо выбрать. Этот параметр определяет, какая стратегия сэмплирования будет использоваться, влияя на общее поведение и результаты сэмплирования.| COMBO[STRING]  
  
## Выходные параметры

Параметр| Описание| Тип данных  
---|---|---  
`sampler`| Возвращает выбранный объект сэмплера, готовый к использованию для задач сэмплирования.| `SAMPLER`  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/KSamplerSelect/ru.md)

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/KSamplerSelect.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/KSamplerSelect)

[Случайный шум](https://docs.comfy.org/ru/built-in-nodes/RandomNoise)[Sampler AR Video](https://docs.comfy.org/ru/built-in-nodes/SamplerARVideo)

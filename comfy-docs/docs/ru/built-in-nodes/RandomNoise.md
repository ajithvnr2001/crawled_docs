---
url: https://docs.comfy.org/ru/built-in-nodes/RandomNoise/
title: \u0421\u043b\u0443\u0447\u0430\u0439\u043d\u044b\u0439 \u0448\u0443\u043c - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:52.021718+00:00
---

# Случайный шум - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/RandomNoise/

Noise

# Случайный шум - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел RandomNoise создает генератор шума на основе значения seed для использования в процессе сэмплирования.

Копировать страницуКопировать страницу

Узел RandomNoise создает генератор шума на основе значения seed для использования в процессе сэмплирования. Одно и то же seed всегда создает один и тот же паттерн шума, что обеспечивает стабильные и воспроизводимые результаты при многократных запусках. Сэмплеры используют сгенерированный шум при обработке латентных изображений.

## Входы

Параметр| Описание| Тип данных| Обязательность| Диапазон  
---|---|---|---|---  
`сид_шума`| Значение seed, используемое для генерации случайного паттерна шума (по умолчанию: 0). Одно и то же seed всегда дает одинаковый шум на выходе. Этот вход включает опцию control-after-generate для автоматического обновления seed после каждой генерации.| INT| Да| 0 до 18446744073709551615  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`noise`| Объект шума, который генерирует случайный шум для латентных образцов на основе заданного значения seed. Используется сэмплерами в процессе сэмплирования.| NOISE  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/RandomNoise/ru.md)

* * *

**Source fingerprint (SHA-256):** `b55ff98c636c55f064ede82c6848ffa163d1fd9b0cf6195f4a35603cfbe2bc1e`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/RandomNoise.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/RandomNoise)

[Отключить шум](https://docs.comfy.org/ru/built-in-nodes/DisableNoise)[Выбор KSampler](https://docs.comfy.org/ru/built-in-nodes/KSamplerSelect)

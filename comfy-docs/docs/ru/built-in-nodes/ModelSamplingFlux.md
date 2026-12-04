---
url: https://docs.comfy.org/ru/built-in-nodes/ModelSamplingFlux/
title: \u0412\u044b\u0431\u043e\u0440\u043a\u0430 \u043c\u043e\u0434\u0435\u043b\u0438 Flux - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:45.931810+00:00
---

# Выборка модели Flux - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/ModelSamplingFlux/

FLUX

# Выборка модели Flux - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел ModelSamplingFlux применяет сэмплирование Flux к заданной модели, вычисляя параметр сдвига на основе размеров изображения.

Копировать страницуКопировать страницу

Узел ModelSamplingFlux применяет сэмплирование Flux к заданной модели, вычисляя параметр сдвига на основе размеров изображения. Он создает специализированную конфигурацию сэмплирования, которая корректирует поведение модели в соответствии с указанными шириной, высотой и параметрами сдвига, а затем возвращает измененную модель с примененными новыми настройками сэмплирования.

## Входы

Параметр| Описание| Тип данных| Обязательность| Диапазон  
---|---|---|---|---  
`модель`| Модель, к которой применяется сэмплирование Flux| MODEL| Да| -  
`макс_сдвиг`| Максимальное значение сдвига для вычисления сэмплирования (по умолчанию: 1.15)| FLOAT| Да| 0.0 - 100.0 (шаг 0.01)  
`базовый_сдвиг`| Базовое значение сдвига для вычисления сэмплирования (по умолчанию: 0.5)| FLOAT| Да| 0.0 - 100.0 (шаг 0.01)  
`ширина`| Ширина целевого изображения в пикселях (по умолчанию: 1024)| INT| Да| 16 - MAX_RESOLUTION (шаг 8)  
`высота`| Высота целевого изображения в пикселях (по умолчанию: 1024)| INT| Да| 16 - MAX_RESOLUTION (шаг 8)  
  
`max_shift` и `base_shift` являются дополнительными параметрами. Сдвиг, применяемый к конфигурации сэмплирования, вычисляется на основе размеров изображения: латентное разрешение вычисляется как `width × height / 256`, а значение сдвига интерполируется между `base_shift` при латентном разрешении 256 и `max_shift` при латентном разрешении 4096.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`model`| Модифицированная модель с примененной конфигурацией сэмплирования Flux| MODEL  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ModelSamplingFlux/ru.md)

* * *

**Source fingerprint (SHA-256):** `04065b54ace30a2b20476ed085df871ea89794650e98ae30c40f750357663834`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/ModelSamplingFlux.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/ModelSamplingFlux)

[ChromaRadianceOptions](https://docs.comfy.org/ru/built-in-nodes/ChromaRadianceOptions)[USOStyleReference](https://docs.comfy.org/ru/built-in-nodes/USOStyleReference)

---
url: https://docs.comfy.org/ru/built-in-nodes/SenseNovaSamplingOptions/
title: \u041f\u0430\u0440\u0430\u043c\u0435\u0442\u0440\u044b \u0441\u044d\u043c\u043f\u043b\u0438\u0440\u043e\u0432\u0430\u043d\u0438\u044f SenseNova - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:05.951115+00:00
---

# Параметры сэмплирования SenseNova - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/SenseNovaSamplingOptions/

Sensenova

# Параметры сэмплирования SenseNova - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

SenseNova Sampling Options задаёт flow shift SenseNova для модели.

Копировать страницуКопировать страницу

SenseNova Sampling Options задаёт flow shift SenseNova для модели. Он клонирует входную модель, прикрепляет конфигурацию сэмплирования модели SenseNova с выбранным значением flow shift и возвращает пропатченную модель для использования при сэмплировании.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`model`| Модель, к которой применяется конфигурация сэмплирования с flow shift SenseNova.| MODEL| Да| -  
`shift`| Значение flow shift, устанавливаемое для сэмплирования модели SenseNova (по умолчанию: 3.0; шаг в UI: 0.01).| FLOAT| Да| Минимум и максимум не определены  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`MODEL`| Клон входной модели с применённым flow shift SenseNova к её конфигурации сэмплирования.| MODEL  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/SenseNovaSamplingOptions/ru.md)

* * *

**Source fingerprint (SHA-256):** `b0dea4a5c226bccb54bb1d70e8ea2791a645018853571429c556034351e9e75a`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/SenseNovaSamplingOptions.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/SenseNovaSamplingOptions)

[QwenImageDiffsynthControlnet](https://docs.comfy.org/ru/built-in-nodes/QwenImageDiffsynthControlnet)[Выборка модели Stable Cascade](https://docs.comfy.org/ru/built-in-nodes/ModelSamplingStableCascade)

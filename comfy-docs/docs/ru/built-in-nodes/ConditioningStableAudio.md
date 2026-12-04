---
url: https://docs.comfy.org/ru/built-in-nodes/ConditioningStableAudio/
title: ConditioningStableAudio - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:15.183316+00:00
---

# ConditioningStableAudio - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/ConditioningStableAudio/

Stable Audio

# ConditioningStableAudio - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел ConditioningStableAudio добавляет информацию о времени к входам положительного и отрицательного кондиционирования для генерации аудио.

Копировать страницуКопировать страницу

Узел ConditioningStableAudio добавляет информацию о времени к входам положительного и отрицательного кондиционирования для генерации аудио. Он задаёт время начала и общую длительность, которые помогают управлять тем, когда и как долго должен создаваться аудиоконтент. Этот узел изменяет существующие данные кондиционирования, добавляя аудиоспецифичные временные метаданные.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`положительный`| Положительный вход кондиционирования, который будет изменён с добавлением информации о времени аудио| CONDITIONING| Да| -  
`отрицательный`| Отрицательный вход кондиционирования, который будет изменён с добавлением информации о времени аудио| CONDITIONING| Да| -  
`секунды_начала`| Время начала генерации аудио в секундах (по умолчанию: 0.0)| FLOAT| Да| 0.0 до 1000.0  
`всего_секунд`| Общая длительность генерации аудио в секундах (по умолчанию: 47.0)| FLOAT| Да| 0.0 до 1000.0  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`положительный`| Изменённое положительное кондиционирование с применённой информацией о времени аудио| CONDITIONING  
`отрицательный`| Изменённое отрицательное кондиционирование с применённой информацией о времени аудио| CONDITIONING  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ConditioningStableAudio/ru.md)

* * *

**Source fingerprint (SHA-256):** `8bdf29514002837090c549b9921e8cb19c07d385881fe09a58885fcbfe968261`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/ConditioningStableAudio.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/ConditioningStableAudio)

[Кодирование текста Qwen Image Edit Plus](https://docs.comfy.org/ru/built-in-nodes/TextEncodeQwenImageEditPlus)[StableCascade_Этап B_Кондиционирование](https://docs.comfy.org/ru/built-in-nodes/StableCascade_StageB_Conditioning)

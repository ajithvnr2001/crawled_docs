---
url: https://docs.comfy.org/ru/built-in-nodes/TemporalScoreRescaling/
title: TSR - \u0412\u0440\u0435\u043c\u0435\u043d\u043d\u043e\u0435 \u043f\u0435\u0440\u0435\u043c\u0430\u0441\u0448\u0442\u0430\u0431\u0438\u0440\u043e\u0432\u0430\u043d\u0438\u0435 \u043e\u0446\u0435\u043d\u043a\u0438 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:10.417341+00:00
---

# TSR - Временное перемасштабирование оценки - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/TemporalScoreRescaling/

Unet

# TSR - Временное перемасштабирование оценки - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел применяет Temporal Score Rescaling (TSR) к диффузионной модели.

Копировать страницуКопировать страницу

Этот узел применяет Temporal Score Rescaling (TSR) к диффузионной модели. Он модифицирует модель таким образом, что во время сэмплирования предсказанная оценка или шум масштабируются для управления разнообразием генерируемых результатов. Это реализовано как функция пост-CFG (Classifier-Free Guidance).

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`модель`| Диффузионная модель, к которой применяется функция TSR.| MODEL| Да| -  
`tsr_k`| Управляет силой масштабирования. Меньшее значение k дает более детализированные результаты; большее значение k дает более гладкие результаты при генерации изображений. Установка k = 1 отключает масштабирование. (по умолчанию: 0.95)| FLOAT| Да| 0.01 - 100.0  
`tsr_sigma`| Управляет тем, как рано начинает действовать масштабирование. Большие значения начинают действовать раньше. (по умолчанию: 1.0)| FLOAT| Да| 0.01 - 100.0  
  
Примечание: Масштабирование пропускается, когда `tsr_k` установлен в 1, когда значение sigma равно 0 или когда отношение сигнал/шум равно 0.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`patched_model`| Входная модель, теперь модифицированная с применением функции Temporal Score Rescaling к ее процессу сэмплирования.| MODEL  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/TemporalScoreRescaling/ru.md)

* * *

**Source fingerprint (SHA-256):** `4d4e3c64fb6e3a3fe4725ea944a361b46d871943a10e65d72d70e0e6d757dfca`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/TemporalScoreRescaling.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/TemporalScoreRescaling)

[Направление с учётом возмущений](https://docs.comfy.org/ru/built-in-nodes/PerturbedAttentionGuidance)[Модель патча Tome](https://docs.comfy.org/ru/built-in-nodes/TomePatchModel)

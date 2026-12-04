---
url: https://docs.comfy.org/ru/built-in-nodes/ModelSamplingAuraFlow/
title: \u0412\u044b\u0431\u043e\u0440\u043a\u0430 \u043c\u043e\u0434\u0435\u043b\u0438 AuraFlow - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:45.758696+00:00
---

# Выборка модели AuraFlow - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/ModelSamplingAuraFlow/

Patch

# Выборка модели AuraFlow - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел ModelSamplingAuraFlow применяет специализированную конфигурацию сэмплирования к диффузионным моделям

Копировать страницуКопировать страницу

Узел ModelSamplingAuraFlow применяет специализированную конфигурацию сэмплирования к диффузионным моделям, специально разработанную для архитектур моделей AuraFlow. Он изменяет поведение сэмплирования модели, применяя значение сдвига, которое корректирует распределение сэмплирования. Этот узел наследуется от фреймворка сэмплирования модели SD3 и обеспечивает тонкий контроль над процессом сэмплирования.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`модель`| Диффузионная модель, к которой применяется конфигурация сэмплирования AuraFlow| MODEL| Да| -  
`сдвиг`| Значение сдвига, применяемое к распределению сэмплирования (по умолчанию: 1.73, шаг: 0.01)| FLOAT| Да| 0.0 - 100.0  
`sampling`| Режим сэмплирования, используемый при патчинге модели (по умолчанию: “flow”). Отмечен как расширенная опция.| COMBO| Нет| ”flow"  
"img_to_img_velocity”  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`model`| Модифицированная модель с применённой конфигурацией сэмплирования AuraFlow| MODEL  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ModelSamplingAuraFlow/ru.md)

* * *

**Source fingerprint (SHA-256):** `5c1381d2dec9ac84a7ee6cd134de444ab50f657eafd960263c63a055d0a139d6`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/ModelSamplingAuraFlow.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/ModelSamplingAuraFlow)

[Масштаб шума модели](https://docs.comfy.org/ru/built-in-nodes/ModelNoiseScale)[Выборка модели Continuous EDM](https://docs.comfy.org/ru/built-in-nodes/ModelSamplingContinuousEDM)

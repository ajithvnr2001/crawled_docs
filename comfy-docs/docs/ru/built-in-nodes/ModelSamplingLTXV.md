---
url: https://docs.comfy.org/ru/built-in-nodes/ModelSamplingLTXV/
title: \u0412\u044b\u0431\u043e\u0440\u043a\u0430 \u043c\u043e\u0434\u0435\u043b\u0438 LTXV - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:46.300224+00:00
---

# Выборка модели LTXV - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/ModelSamplingLTXV/

Ltxv

# Выборка модели LTXV - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел ModelSamplingLTXV применяет расширенные параметры сэмплирования к модели на основе количества токенов.

Копировать страницуКопировать страницу

Узел ModelSamplingLTXV применяет расширенные параметры сэмплирования к модели на основе количества токенов. Он вычисляет значение сдвига путём линейной интерполяции между `base_shift` и `max_shift` по диапазону токенов, затем модифицирует входную модель с помощью специализированной конфигурации сэмплирования. Если передан `latent`, его размерности определяют количество токенов; в противном случае используется 4096 токенов.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`модель`| Входная модель, к которой применяются параметры сэмплирования.| MODEL| Да| -  
`макс_сдвиг`| Максимальное значение сдвига, используемое в расчёте линейной интерполяции (по умолчанию: 2.05).| FLOAT| Да| от 0.0 до 100.0 (шаг: 0.01)  
`базовый_сдвиг`| Базовое значение сдвига, используемое в расчёте линейной интерполяции (по умолчанию: 0.95).| FLOAT| Да| от 0.0 до 100.0 (шаг: 0.01)  
`скрытый`| Необязательный вход `latent`, используемый для определения количества токенов для расчёта сдвига. Если он не указан, используется количество токенов по умолчанию — 4096.| LATENT| Нет| -  
  
Значение сдвига вычисляется путём интерполяции между `base_shift` при 1024 токенах и `max_shift` при 4096 токенах. Если `latent` передан, количество токенов равно произведению всех размерностей после первых двух в сэмплах `latent` (пространственных/временных размерностей). Если `latent` не предоставлен, количество токенов по умолчанию равно 4096.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`model`| Модифицированная модель с применёнными параметрами сэмплирования.| MODEL  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ModelSamplingLTXV/ru.md)

* * *

**Source fingerprint (SHA-256):** `aba596c5478e9d6ee821eec1eca15506935bcc765a368087ccc442fc2ed6671b`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/ModelSamplingLTXV.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/ModelSamplingLTXV)

[Окна контекста LTXV](https://docs.comfy.org/ru/built-in-nodes/LTXVContextWindows)[Применить MiniMax H3 Fun ControlNet](https://docs.comfy.org/ru/built-in-nodes/MiniMaxH3FunControlNetApply)

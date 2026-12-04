---
url: https://docs.comfy.org/ru/built-in-nodes/PerturbedAttentionGuidance/
title: \u041d\u0430\u043f\u0440\u0430\u0432\u043b\u0435\u043d\u0438\u0435 \u0441 \u0443\u0447\u0451\u0442\u043e\u043c \u0432\u043e\u0437\u043c\u0443\u0449\u0435\u043d\u0438\u0439 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:48.416597+00:00
---

# Направление с учётом возмущений - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/PerturbedAttentionGuidance/

Unet

# Направление с учётом возмущений - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел PerturbedAttentionGuidance применяет управление с возмущённым вниманием (perturbed attention guidance) к диффузионной модели для повышения качества

Копировать страницуКопировать страницу

Узел PerturbedAttentionGuidance применяет управление с возмущённым вниманием (perturbed attention guidance) к диффузионной модели для повышения качества генерации. Во время сэмплирования он делает дополнительное предсказание, в котором self-attention среднего блока заменяется упрощённой версией, пропускающей проекции значений напрямую, после чего добавляет масштабированную разность между обычным условным предсказанием и этим возмущённым предсказанием к результату денойзинга. Установка `scale` в 0 полностью отключает эффект.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`модель`| Диффузионная модель, к которой применяется управление с возмущённым вниманием| MODEL| Да| -  
`масштаб`| Сила эффекта управления с возмущённым вниманием (по умолчанию: 3.0). При значении 0 узел не оказывает эффекта и возвращает исходный результат денойзинга без изменений.| FLOAT| Да| 0.0 - 100.0 (шаг: 0.01)  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`model`| Модифицированная модель с патчем управления с возмущённым вниманием, прикреплённым к её процессу сэмплирования| MODEL  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/PerturbedAttentionGuidance/ru.md)

* * *

**Source fingerprint (SHA-256):** `1cf824486ae695a9e563c70a4798aaf4c9c067ae3b53172c9767e3c5093d0096`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/PerturbedAttentionGuidance.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/PerturbedAttentionGuidance)

[Добавить уменьшение модели патча (Kohya Deep Shrink)](https://docs.comfy.org/ru/built-in-nodes/PatchModelAddDownscale)[TSR - Временное перемасштабирование оценки](https://docs.comfy.org/ru/built-in-nodes/TemporalScoreRescaling)

---
url: https://docs.comfy.org/ru/built-in-nodes/Epsilon Scaling/
title: \u041c\u0430\u0441\u0448\u0442\u0430\u0431\u0438\u0440\u043e\u0432\u0430\u043d\u0438\u0435 \u044d\u043f\u0441\u0438\u043b\u043e\u043d - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:20.232903+00:00
---

# Масштабирование эпсилон - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/Epsilon Scaling/

Unet

# Масштабирование эпсилон - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Данный узел реализует метод Epsilon Scaling из исследовательской статьи «Elucidating the Exposure Bias in Diffusion Models» (arxiv.org/abs/2308.15321v6).

Копировать страницуКопировать страницу

Данный узел реализует метод Epsilon Scaling из исследовательской статьи «Elucidating the Exposure Bias in Diffusion Models» (arxiv.org/abs/2308.15321v6). Этот метод масштабирует предсказанный шум во время процесса семплирования, что помогает снизить экспозиционное смещение (exposure bias) и может улучшить качество генерируемых изображений. В данной реализации используется «равномерное расписание» (uniform schedule), рекомендованное авторами статьи за практичность и эффективность.

## Входы

Параметр| Описание| Тип данных| Обязательно| Диапазон  
---|---|---|---|---  
`модель`| Модель, к которой будет применён патч масштабирования эпсилон.| MODEL| Да| -  
`коэффициент_масштабирования`| Коэффициент, на который масштабируется предсказанный шум. Значение больше 1.0 уменьшает шум, а значение меньше 1.0 увеличивает его (по умолчанию: 1.005). Это дополнительный параметр.| FLOAT| Нет| 0.5 - 1.5 (шаг: 0.001)  
  
Примечание: если для `scaling_factor` установлено значение 0, узел автоматически заменяет его очень малым значением (1e-9), чтобы предотвратить деление на ноль. Минимальное значение 0.5 в интерфейсе обычно предотвращает возникновение такой ситуации.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`model`| Модифицированная версия входной модели, к процессу семплирования которой применена функция масштабирования эпсилон.| MODEL  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](<https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Epsilon> Scaling/ru.md)

* * *

**Source fingerprint (SHA-256):** `8d258c7bb853940922402f1009d777bfc71e88704fd2f615f569c214ddbeac64`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/Epsilon%20Scaling.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/Epsilon%20Scaling)

[SUPIRApply](https://docs.comfy.org/ru/built-in-nodes/SUPIRApply)[FreeU](https://docs.comfy.org/ru/built-in-nodes/FreeU)

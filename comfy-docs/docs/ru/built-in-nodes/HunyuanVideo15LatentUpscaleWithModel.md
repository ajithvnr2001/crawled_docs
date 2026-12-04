---
url: https://docs.comfy.org/ru/built-in-nodes/HunyuanVideo15LatentUpscaleWithModel/
title: \u041c\u0430\u0441\u0448\u0442\u0430\u0431\u0438\u0440\u043e\u0432\u0430\u043d\u0438\u0435 \u043b\u0430\u0442\u0435\u043d\u0442\u0430 Hunyuan Video 1.5 \u0441 \u043c\u043e\u0434\u0435\u043b\u044c\u044e - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:27.069305+00:00
---

# Масштабирование латента Hunyuan Video 1.5 с моделью - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/HunyuanVideo15LatentUpscaleWithModel/

Hunyuan Video

# Масштабирование латента Hunyuan Video 1.5 с моделью - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел Hunyuan Video 15 Latent Upscale With Model повышает разрешение латентного представления изображения.

Копировать страницуКопировать страницу

Узел Hunyuan Video 15 Latent Upscale With Model повышает разрешение латентного представления изображения. Сначала он увеличивает латентные образцы до заданного размера с помощью выбранного метода интерполяции, а затем улучшает результат апскейла с использованием специализированной модели апскейла Hunyuan Video 1.5 для повышения качества.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`model`| Модель латентного апскейла Hunyuan Video 1.5, используемая для улучшения увеличенных образцов.| LATENT_UPSCALE_MODEL| Да| N/A  
`samples`| Латентное представление изображения, которое нужно увеличить.| LATENT| Да| N/A  
`upscale_method`| Алгоритм интерполяции, используемый на начальном этапе увеличения (по умолчанию: `"bilinear"`).| COMBO| Да| `"nearest-exact"`  
`"bilinear"`  
`"area"`  
`"bicubic"`  
`"bislerp"`  
`width`| Целевая ширина увеличенного латента в пикселях. Значение 0 означает, что ширина будет рассчитана автоматически на основе целевой высоты и исходного соотношения сторон. Итоговая ширина выхода будет кратна 16 (по умолчанию: 1280).| INT| Да| от 0 до 16384 (шаг: 8)  
`height`| Целевая высота увеличенного латента в пикселях. Значение 0 означает, что высота будет рассчитана автоматически на основе целевой ширины и исходного соотношения сторон. Итоговая высота выхода будет кратна 16 (по умолчанию: 720).| INT| Да| от 0 до 16384 (шаг: 8)  
`crop`| Определяет, как увеличенный латент обрезается, чтобы соответствовать целевым размерам.| COMBO| Да| `"disabled"`  
`"center"`  
  
**Примечание о размерах:** Если и `width`, и `height` равны 0, узел возвращает входной `samples` без изменений. Если только один размер равен 0, другой рассчитывается с сохранением исходного соотношения сторон. Оба значения ограничиваются снизу значением 64, а целевой размер для апскейла, передаваемый на этап интерполяции, равен `width // 16` на `height // 16`, поэтому запрошенные размеры фактически округляются вниз до кратных 16.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`LATENT`| Увеличенное и улучшенное моделью латентное представление изображения, возвращаемое как тензор типа float на CPU.| LATENT  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/HunyuanVideo15LatentUpscaleWithModel/ru.md)

* * *

**Source fingerprint (SHA-256):** `71af49eefb010aadd30f8699b751ad901b1ee385d6cbeedd3a83995a1a623516`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/HunyuanVideo15LatentUpscaleWithModel.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/HunyuanVideo15LatentUpscaleWithModel)

[Пустой латент Hunyuan Video 1.5](https://docs.comfy.org/ru/built-in-nodes/EmptyHunyuanVideo15Latent)[Пустое латентное видео LTXV](https://docs.comfy.org/ru/built-in-nodes/EmptyLTXVLatentVideo)

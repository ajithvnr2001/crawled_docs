---
url: https://docs.comfy.org/ru/built-in-nodes/MagnificImageUpscalerPreciseV2Node/
title: Magnific Image Upscale (Precise V2) - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:39.693032+00:00
---

# Magnific Image Upscale (Precise V2) - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/MagnificImageUpscalerPreciseV2Node/

Magnific

# Magnific Image Upscale (Precise V2) - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел Magnific Image Upscale (Precise V2) выполняет высокоточное масштабирование изображений с тонкой настройкой резкости, зернистости и детализации.

Копировать страницуКопировать страницу

Узел **Magnific Image Upscale (Precise V2)** выполняет высокоточное масштабирование изображений с тонкой настройкой резкости, зернистости и детализации. Он обрабатывает изображения через внешний API, поддерживая максимальное разрешение на выходе до 10060×10060 пикселей. Узел предлагает различные стили обработки и может автоматически уменьшать масштаб входного изображения, если запрошенный результат превышает максимально допустимый размер.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`изображение`| Входное изображение для масштабирования. Требуется ровно одно изображение. Минимальные размеры — 160x160 пикселей. Соотношение сторон должно быть от 1:3 до 3:1.| IMAGE| Да| -  
`коэффициент увеличения`| Желаемый множитель масштабирования.| COMBO| Да| `"2x"`  
`"4x"`  
`"8x"`  
`"16x"`  
`стиль обработки`| Стиль обработки: sublime для общего использования, photo для фотографий, photo_denoiser для шумных фотографий.| COMBO| Да| `"sublime"`  
`"photo"`  
`"photo_denoiser"`  
`резкость`| Интенсивность резкости изображения. Более высокие значения увеличивают четкость краёв и ясность. По умолчанию: 7.| INT| Да| 0 до 100  
`умная зернистость`| Интеллектуальное улучшение зернистости/текстуры для предотвращения слишком гладкого или искусственного вида изображения. По умолчанию: 7.| INT| Да| 0 до 100  
`ультра-детализация`| Управляет тонкими деталями, текстурами и микро-деталями, добавляемыми при масштабировании. По умолчанию: 30.| INT| Да| 0 до 100  
`автоматическое уменьшение`| Автоматически уменьшать масштаб входного изображения, если выходной размер превышает максимальное разрешение. По умолчанию: False.| BOOLEAN| Да| -  
  
**Примечание:** Если `auto_downscale` отключен и запрошенный размер выходного изображения (размер входного изображения × `scale_factor`) превышает 10060x10060 пикселей, узел вызовет ошибку. Когда `auto_downscale` включен, узел попытается найти оптимальный коэффициент масштабирования, который минимизирует потерю качества.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`image`| Результирующее масштабированное изображение.| IMAGE  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/MagnificImageUpscalerPreciseV2Node/ru.md)

* * *

**Source fingerprint (SHA-256):** `aeb2b3569fd7b1d2417890586b8ac84ff921c4405f63f190188af93044ccfd28`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/MagnificImageUpscalerPreciseV2Node.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/MagnificImageUpscalerPreciseV2Node)

[Magnific Image Upscale (Creative)](https://docs.comfy.org/ru/built-in-nodes/MagnificImageUpscalerCreativeNode)[Meta Muse Image: Редактирование](https://docs.comfy.org/ru/built-in-nodes/MetaMuseImageEditApi)

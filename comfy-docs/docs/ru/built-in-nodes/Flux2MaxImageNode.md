---
url: https://docs.comfy.org/ru/built-in-nodes/Flux2MaxImageNode/
title: Flux.2 [max] Image - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:20.911642+00:00
---

# Flux.2 [max] Image - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/Flux2MaxImageNode/

Image

# Flux.2 [max] Image - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Создаёт изображение с помощью Flux.2 [max] через BFL API по промпту и явно заданным выходным размерам

Копировать страницуКопировать страницу

Создаёт изображение с помощью Flux.2 [max] через BFL API по промпту и явно заданным выходным размерам, опционально с использованием эталонных изображений в качестве направляющих. Он предоставляет те же входы, что и Flux.2 [pro] Image. **Примечание:** В исходном коде этот узел помечен как устаревший.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`prompt`| Промпт для генерации или редактирования изображения.| STRING| Да| -  
`width`| Ширина генерируемого изображения в пикселях (по умолчанию: 1024).| INT| Да| 256–2048 (шаг 32)  
`height`| Высота генерируемого изображения в пикселях (по умолчанию: 768).| INT| Да| 256–2048 (шаг 32)  
`seed`| Случайное зерно, используемое для создания шума (по умолчанию: 0).| INT| Да| 0–18446744073709551615  
`prompt_upsampling`| Выполнять ли апсемплинг промпта. Если активно, промпт автоматически изменяется для более креативной генерации (по умолчанию: `True`). Это дополнительная настройка.| BOOLEAN| Да| True / False  
`images`| Необязательные эталонные изображения для генерации по схеме «изображение в изображение». Каждое изображение перед загрузкой уменьшается до максимум 2048x2048 пикселей.| IMAGE| Нет| 0–9 изображений  
  
**Ограничения:**

  * Подключение более 9 эталонных изображений вызывает ошибку.
  * Размер выходного изображения оплачивается за мегапиксель, поэтому большие значения `width` и `height` стоят дороже.



## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`IMAGE`| Сгенерированное изображение.| IMAGE  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Flux2MaxImageNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `cd540606835e7808861d9a96584731100b1bf9c996f18586fed39e8a2d32a29f`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/Flux2MaxImageNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/Flux2MaxImageNode)

[Виртуальная примерка Bria](https://docs.comfy.org/ru/built-in-nodes/BriaVirtualTryOn)[Flux.2 [pro] Image](https://docs.comfy.org/ru/built-in-nodes/Flux2ProImageNode)

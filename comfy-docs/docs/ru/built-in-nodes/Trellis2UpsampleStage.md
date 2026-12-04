---
url: https://docs.comfy.org/ru/built-in-nodes/Trellis2UpsampleStage/
title: \u042d\u0442\u0430\u043f \u0430\u043f\u0441\u0435\u043c\u043f\u043b\u0438\u043d\u0433\u0430 Trellis2 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:13.805136+00:00
---

# Этап апсемплинга Trellis2 - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/Trellis2UpsampleStage/

Trellis

# Этап апсемплинга Trellis2 - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел выполняет апскейл латента формы с разрешением 512 в высокоразрешённые разреженные координаты и подготавливает второй проход сэмплирования этапа формы

Копировать страницуКопировать страницу

Этот узел выполняет апскейл латента формы с разрешением 512 в высокоразрешённые разреженные координаты и подготавливает второй проход сэмплирования этапа формы при целевом разрешении. Он прикрепляет поэтапные метаданные к conditioning, чтобы модель могла использовать их во время генерации.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`positive`| Положительный conditioning, к которому прикрепляются метаданные формы этапа апскейла.| CONDITIONING| Да|   
`negative`| Отрицательный conditioning, к которому прикрепляются метаданные формы этапа апскейла.| CONDITIONING| Да|   
`shape_latent`| Латент формы с разрешением 512, выходящий с первого KSampler этапа формы.| LATENT| Да|   
`vae`| VAE Trellis2, используемый для декодирования латента формы в высокоразрешённые разреженные координаты.| VAE| Да|   
`target_resolution`| Воксельное разрешение апскейленной формы. Выше = больше деталей, больше VRAM. По умолчанию: 1024.| INT| Да| 1024 - 2048 (шаг: 128)  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`positive`| Положительный conditioning с прикреплёнными метаданными формы этапа апскейла.| CONDITIONING  
`negative`| Отрицательный conditioning с прикреплёнными метаданными формы этапа апскейла.| CONDITIONING  
`latent`| Латент, заполненный нулями, подготовленный для второго прохода сэмплирования этапа формы при целевом разрешении; содержит апскейленные координаты, количество координат для каждого образца и метаданные разрешения координат.| LATENT  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Trellis2UpsampleStage/ru.md)

* * *

**Source fingerprint (SHA-256):** `0582579bfab487718d69789de508a5ec243d98a0e06ad7165c406154a64677d6`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/Trellis2UpsampleStage.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/Trellis2UpsampleStage)

[Этап текстуры Trellis2](https://docs.comfy.org/ru/built-in-nodes/Trellis2TextureStage)[TripoSplat кондиционирование](https://docs.comfy.org/ru/built-in-nodes/TripoSplatConditioning)

---
url: https://docs.comfy.org/ru/built-in-nodes/ComfyCloudMageFlowTextToImageNode/
title: Comfy Cloud Mage Flow \u0422\u0435\u043a\u0441\u0442 \u0432 \u0438\u0437\u043e\u0431\u0440\u0430\u0436\u0435\u043d\u0438\u0435 [\u0411\u0415\u0422\u0410] - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:13.359085+00:00
---

# Comfy Cloud Mage Flow Текст в изображение [БЕТА] - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/ComfyCloudMageFlowTextToImageNode/

расширенный

# Comfy Cloud Mage Flow Текст в изображение [БЕТА] - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел генерирует изображение по текстовому промпту, отправляя запрос в рабочий процесс Mage-Flow для преобразования текста в изображение в Comfy Cloud.

Копировать страницуКопировать страницу

Этот узел генерирует изображение по текстовому промпту, отправляя запрос в рабочий процесс Mage-Flow для преобразования текста в изображение в Comfy Cloud. Он выполняет полный 30-шаговый проход генерации, а не более быстрый дистиллированный turbo-проход, и принимает негативный промпт, чтобы можно было описать содержимое, которое вы не хотите видеть в итоговом изображении. Негативный промпт поддерживается в этом 30-шаговом режиме; согласно описанию узла, дистиллированный turbo-вариант не может эффективно его использовать.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`prompt`| Текстовое описание изображения для генерации.| STRING| Да| Произвольный текст  
`negative_prompt`| Текст, описывающий содержимое, которое не должно появляться в сгенерированном изображении. Этот вход используется во время стандартного 30-шагового прохода генерации, но дистиллированный turbo-вариант плохо использует негативные промпты.| STRING| Нет| Произвольный текст  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`image`| Изображение, сгенерированное на основе предоставленного текстового промпта и негативного промпта.| IMAGE  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ComfyCloudMageFlowTextToImageNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `80f4ecf1df3f2c46d94138f8ada817e12cc49e69e69a001630776ed644868367`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/ComfyCloudMageFlowTextToImageNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/ComfyCloudMageFlowTextToImageNode)

[Comfy Cloud Flux 2 Текст в изображение [БЕТА]](https://docs.comfy.org/ru/built-in-nodes/ComfyCloudFlux2TextToImageNode)[Comfy Cloud Mage Flow Turbo Текст в изображение [БЕТА]](https://docs.comfy.org/ru/built-in-nodes/ComfyCloudMageFlowTurboTextToImageNode)

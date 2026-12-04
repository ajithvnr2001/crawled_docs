---
url: https://docs.comfy.org/ru/built-in-nodes/EmptyHiDreamO1LatentImage/
title: \u041f\u0443\u0441\u0442\u043e\u0435 HiDream-O1 \u043b\u0430\u0442\u0435\u043d\u0442\u043d\u043e\u0435 \u0438\u0437\u043e\u0431\u0440\u0430\u0436\u0435\u043d\u0438\u0435 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:19.428792+00:00
---

# Пустое HiDream-O1 латентное изображение - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/EmptyHiDreamO1LatentImage/

Hidream

# Пустое HiDream-O1 латентное изображение - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел создаёт пустое латентное изображение в пространстве пикселей для модели HiDream-O1-Image.

Копировать страницуКопировать страницу

Этот узел создаёт пустое латентное изображение в пространстве пикселей для модели HiDream-O1-Image. Он генерирует пустой тензор, заполненный нулями, который служит начальной точкой для генерации изображения; его размеры определяются входными параметрами `width`, `height` и `batch_size`.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`ширина`| Ширина латентного изображения в пикселях. По умолчанию: 2048. Значение должно быть кратно 32. Модель обучалась примерно на 4 мегапикселях; более низкие разрешения могут заметно снизить качество.| INT| Да| от 64 до 4096 (шаг: 32)  
`высота`| Высота латентного изображения в пикселях. По умолчанию: 2048. Значение должно быть кратно 32. Модель обучалась примерно на 4 мегапикселях; более низкие разрешения могут заметно снизить качество.| INT| Да| от 64 до 4096 (шаг: 32)  
`размер_пакета`| Количество латентных изображений для генерации в одном пакете. По умолчанию: 1.| INT| Да| от 1 до 64  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`samples`| Тензор, заполненный нулями, представляющий пустое латентное изображение, с формой (batch_size, 3, height, width).| LATENT  
  
## Примечания

  * Модель HiDream-O1-Image обучалась примерно на 4 мегапикселях. Использование значительно более низких разрешений может привести к заметному снижению качества изображения.
  * Обучение выполнялось на следующих разрешениях: 2048x2048, 2304x1728, 1728x2304, 2560x1440, 1440x2560, 2496x1664, 1664x2496, 3104x1312, 1312x3104, 2304x1792, 1792x2304.



> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/EmptyHiDreamO1LatentImage/ru.md)

* * *

**Source fingerprint (SHA-256):** `7412639e261512d9174e60009143c8c06c354e2a20ada7271837d72053426be5`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/EmptyHiDreamO1LatentImage.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/EmptyHiDreamO1LatentImage)

[Пустой Flux 2 latent](https://docs.comfy.org/ru/built-in-nodes/EmptyFlux2LatentImage)[Пустой латент Hunyuan 3D v2](https://docs.comfy.org/ru/built-in-nodes/EmptyLatentHunyuan3Dv2)

---
url: https://docs.comfy.org/ru/built-in-nodes/EmptySD3LatentImage/
title: \u041f\u0443\u0441\u0442\u043e\u0439 SD3LatentImage - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:20.284475+00:00
---

# Пустой SD3LatentImage - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/EmptySD3LatentImage/

Stable Diffusion

# Пустой SD3LatentImage - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

EmptySD3LatentImage создаёт пустое (состоящее из нулей) латентное изображение в формате, который ожидают модели Stable Diffusion 3.

Копировать страницуКопировать страницу

EmptySD3LatentImage создаёт пустое (состоящее из нулей) латентное изображение в формате, который ожидают модели Stable Diffusion 3. Поскольку латент пуст, обычно он используется как отправная точка, которую рабочий процесс генерации заполняет изображением. Выбранные ширина и высота определяют размер итогового изображения.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`ширина`| Ширина латентного изображения в пикселях (по умолчанию: 1024). Значения изменяются с шагом 16.| INT| Да| от 16 до MAX_RESOLUTION (шаг: 16)  
`высота`| Высота латентного изображения в пикселях (по умолчанию: 1024). Значения изменяются с шагом 16.| INT| Да| от 16 до MAX_RESOLUTION (шаг: 16)  
`размер_пакета`| Количество латентных изображений для генерации в пакете (по умолчанию: 1).| INT| Да| от 1 до 4096  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`LATENT`| Латентный тензор, содержащий пустые (состоящие из нулей) сэмплы в формате, совместимом с SD3. Тензор имеет 16 каналов, уменьшен в 8 раз относительно `width` и `height` и имеет коэффициент пространственного уменьшения, равный 8.| LATENT  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/EmptySD3LatentImage/ru.md)

* * *

**Source fingerprint (SHA-256):** `694ede56f43e3f3889b4d23e636fa6b33b490bcbd214584557f0dc883fa0a32d`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/EmptySD3LatentImage.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/EmptySD3LatentImage)

[Кодирование VAE этапа C Stable Cascade](https://docs.comfy.org/ru/built-in-nodes/StableCascade_StageC_VAEEncode)[Обрезка латента](https://docs.comfy.org/ru/built-in-nodes/LatentCrop)

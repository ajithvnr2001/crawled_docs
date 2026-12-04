---
url: https://docs.comfy.org/ru/built-in-nodes/EmptyLatentHunyuan3Dv2/
title: \u041f\u0443\u0441\u0442\u043e\u0439 \u043b\u0430\u0442\u0435\u043d\u0442 Hunyuan 3D v2 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:19.734253+00:00
---

# Пустой латент Hunyuan 3D v2 - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/EmptyLatentHunyuan3Dv2/

Hunyuan 3d

# Пустой латент Hunyuan 3D v2 - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел создаёт пакет пустых (полностью нулевых) латентных образцов, отформатированных для моделей 3D-генерации Hunyuan3Dv2.

Копировать страницуКопировать страницу

Этот узел создаёт пакет пустых (полностью нулевых) латентных образцов, отформатированных для моделей 3D-генерации Hunyuan3Dv2. Он создаёт латентный тензор корректной формы, который служит начальной точкой для рабочих процессов 3D-генерации, при этом латент помечается типом “hunyuan3dv2”.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`разрешение`| Размер разрешения создаваемого латентного пространства (по умолчанию: 3072)| INT| Да| 1 - 8192  
`размер_пакета`| Количество латентных изображений в пакете (по умолчанию: 1)| INT| Да| 1 - 4096  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`LATENT`| Пустой латентный тензор формы [batch_size, 64, resolution], содержащий заполненные нулями образцы, помеченный типом “hunyuan3dv2”| LATENT  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/EmptyLatentHunyuan3Dv2/ru.md)

* * *

**Source fingerprint (SHA-256):** `e9061301341ab84290cd2b16d5307636310a0772562cf485e3444876e4786ddd`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/EmptyLatentHunyuan3Dv2.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/EmptyLatentHunyuan3Dv2)

[Пустое HiDream-O1 латентное изображение](https://docs.comfy.org/ru/built-in-nodes/EmptyHiDreamO1LatentImage)[Декодирование Hunyuan 3D VAE](https://docs.comfy.org/ru/built-in-nodes/VAEDecodeHunyuan3D)

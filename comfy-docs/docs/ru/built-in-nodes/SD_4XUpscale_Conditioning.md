---
url: https://docs.comfy.org/ru/built-in-nodes/SD_4XUpscale_Conditioning/
title: SD_4XUpscale_Conditioning - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:00.093853+00:00
---

# SD_4XUpscale_Conditioning - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/SD_4XUpscale_Conditioning/

Stable Diffusion Upscaler

# SD_4XUpscale_Conditioning - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел SD4XUpscaleConditioning подготавливает данные кондиционирования для увеличения изображений с помощью диффузионных моделей.

Копировать страницуКопировать страницу

Узел SD_4XUpscale_Conditioning подготавливает данные кондиционирования для увеличения изображений с помощью диффузионных моделей. Он масштабирует входные изображения с выбранным коэффициентом, добавляет опциональную аугментацию шума и возвращает изменённые положительное и отрицательное кондиционирование вместе с пустым латентным представлением для увеличенного размера.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`изображения`| Входные изображения для увеличения.| IMAGE| Да| -  
`положительный`| Данные положительного кондиционирования, направляющие генерацию к желаемому содержимому.| CONDITIONING| Да| -  
`отрицательный`| Данные отрицательного кондиционирования, уводящие генерацию от нежелательного содержимого.| CONDITIONING| Да| -  
`коэффициент_масштабирования`| Множитель, применяемый к размерам входного изображения при подготовке кондиционирования и латентного представления для увеличения (по умолчанию: 4.0).| FLOAT| Да| 0.0 - 10.0 (шаг: 0.01)  
`шумовое_увеличение`| Количество шума, добавляемого в процессе увеличения (по умолчанию: 0.0).| FLOAT| Да| 0.0 - 1.0 (шаг: 0.001)  
  
Примечание: `noise_augmentation` — это расширенный параметр, отображаемый в интерфейсе узла под переключателем «Дополнительно».

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`positive`| Изменённые данные положительного кондиционирования с применёнными масштабированными данными изображения и настройками аугментации шума.| CONDITIONING  
`negative`| Изменённые данные отрицательного кондиционирования с применёнными масштабированными данными изображения и настройками аугментации шума.| CONDITIONING  
`latent`| Пустое латентное представление, соответствующее увеличенным размерам.| LATENT  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/SD_4XUpscale_Conditioning/ru.md)

* * *

**Source fingerprint (SHA-256):** `f215e890bd86f42d4da9c6f575fc92e65844e2e2056c5610310d8089e5d61902`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/SD_4XUpscale_Conditioning.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/SD_4XUpscale_Conditioning)

[Кодирование текста CLIP SDXL Refinement](https://docs.comfy.org/ru/built-in-nodes/CLIPTextEncodeSDXLRefiner)[SV3D_Кондиционирование](https://docs.comfy.org/ru/built-in-nodes/SV3D_Conditioning)

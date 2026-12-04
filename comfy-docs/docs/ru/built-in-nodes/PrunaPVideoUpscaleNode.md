---
url: https://docs.comfy.org/ru/built-in-nodes/PrunaPVideoUpscaleNode/
title: Pruna P-Video Upscale - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:16.513083+00:00
---

# Pruna P-Video Upscale - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/PrunaPVideoUpscaleNode/

Video

# Pruna P-Video Upscale - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Pruna P-Video Upscale увеличивает видео до 720p, 1080p, 2K или 4K, сохраняя его соотношение сторон и звуковую дорожку.

Копировать страницуКопировать страницу

Pruna P-Video Upscale увеличивает видео до 720p, 1080p, 2K или 4K, сохраняя его соотношение сторон и звуковую дорожку. Клип отправляется в Pruna, статус предсказания опрашивается, и возвращается увеличенное видео. Исходник, который уже соответствует целевому размеру или превышает его, сохраняет свои размеры и только улучшается.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`видео`| Видео для увеличения, до 512 МиБ. Видео размером более 10 мегапикселей можно отправлять только в целевое разрешение 2K или 4K.| VIDEO| Да| До 512 МиБ  
`целевое разрешение`| Площадь выходного изображения в пикселях: 720p — около 0,9 мегапикселя, 1080p — 2,1, 2K — 3,7 и 4K — 8,3. Максимальная длина клипа ограничена целевым разрешением: 2400, 1200, 600 или 300 кадров, примерно 100, 50, 25 или 12,5 секунды при 24 кадрах/с (по умолчанию: “1080p”).| COMBO| Да| ”720p"  
"1080p"  
"2K"  
"4K”  
`fps`| Выходная частота кадров (по умолчанию: “source”). “source” сохраняет частоту видео, до 60; более высокая частота интерполируется. Вывод выше 30 кадров/с стоит вдвое дороже, кроме режима `turbo`.| COMBO| Да| ”source"  
"16"  
"24"  
"25"  
"30"  
"48"  
"50"  
"60”  
`турбо`| Более быстрое увеличение с менее резкими деталями по более низкой цене (по умолчанию: false).| BOOLEAN| Нет| true  
false  
  
### Ограничения параметров

  * Размер клипа должен быть 512 МиБ или меньше; измеряется после перекодирования в H.264 MP4.
  * Ограничение на количество кадров рассчитывается при частоте до 30 кадров/с: 2400 кадров для 720p, 1200 для 1080p, 600 для 2K и 300 для 4K. Для более длинного клипа требуется более низкое целевое разрешение, более низкое значение `fps` или более короткий фрагмент.



## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`video`| Увеличенное видео с исходной аудиодорожкой.| VIDEO  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/PrunaPVideoUpscaleNode/ru.md)

* * *

**Source fingerprint (SHA-256):** `0c475fe2afc5804811ddacc6caf8565cf414e27cbbbc2d57175f39b28f927ab6`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/PrunaPVideoUpscaleNode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/PrunaPVideoUpscaleNode)

[MiniMax H3 Max Reframe Video](https://docs.comfy.org/ru/built-in-nodes/MinimaxHailuo03MaxReframeVideoNode)[Flux Video Upscale](https://docs.comfy.org/ru/built-in-nodes/FluxVideoUpscaleNodeV2)

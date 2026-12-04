---
url: https://docs.comfy.org/ru/built-in-nodes/WanPhantomSubjectToVideo/
title: WanPhantomSubjectToVideo - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:22.883433+00:00
---

# WanPhantomSubjectToVideo - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/WanPhantomSubjectToVideo/

Phantom Subject

# WanPhantomSubjectToVideo - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел WanPhantomSubjectToVideo подготавливает conditioning-данные и latent для генерации видео Wan.

Копировать страницуКопировать страницу

Узел WanPhantomSubjectToVideo подготавливает conditioning-данные и latent для генерации видео Wan. Он создаёт пустое latent-видео на основе заданных width, height, length и batch size, а при наличии эталонных изображений кодирует их с помощью VAE и добавляет в conditioning как визуальное управление по временному измерению.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`позитивный`| Положительный conditioning-вход для управления генерацией видео| CONDITIONING| Да| -  
`негативный`| Отрицательный conditioning-вход, чтобы избежать определённых характеристик| CONDITIONING| Да| -  
`vae`| Модель VAE, используемая для кодирования эталонных изображений, когда они предоставлены| VAE| Да| -  
`ширина`| Ширина выходного видео в пикселях (по умолчанию: 832)| INT| Да| 16 до MAX_RESOLUTION (шаг 16)  
`высота`| Высота выходного видео в пикселях (по умолчанию: 480)| INT| Да| 16 до MAX_RESOLUTION (шаг 16)  
`длина`| Количество кадров в генерируемом видео (по умолчанию: 81)| INT| Да| 1 до MAX_RESOLUTION (шаг 4)  
`размер_пакета`| Количество видео, генерируемых одновременно (по умолчанию: 1)| INT| Да| 1 до 4096  
`изображения`| Необязательные эталонные изображения, используемые как визуальное управление по временному измерению| IMAGE| Нет| -  
  
**Примечание:** Когда `images` предоставлены, они автоматически масштабируются до указанных `width` и `height`, и для обработки используются только первые `length` изображений. Каждое изображение кодируется с помощью `vae` и объединяется по временному измерению, при этом используются только RGB-каналы каждого изображения. Когда `images` не предоставлены, все три выхода conditioning возвращаются без изменений из входных conditioning.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`positive`| Положительный conditioning с конкатенацией закодированных эталонных изображений по временному измерению, когда изображения предоставлены; иначе входной `positive` возвращается без изменений| CONDITIONING  
`negative_text`| Отрицательный conditioning с конкатенацией закодированных эталонных изображений по временному измерению, когда изображения предоставлены; иначе входной `negative` возвращается без изменений| CONDITIONING  
`negative_img_text`| Отрицательный conditioning с обнулённой конкатенацией по временному измерению, когда изображения предоставлены; иначе входной `negative` возвращается без изменений| CONDITIONING  
`latent`| Латентный тензор видео, заполненный нулями, с 16 каналами; количество кадров определяется по `length`, а пространственные размеры — по `height` и `width`| LATENT  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/WanPhantomSubjectToVideo/ru.md)

* * *

**Source fingerprint (SHA-256):** `a1853382f6e564f66262b69dd7b06cc58e26b93386a460a98e6fcc2ff6acf12b`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/WanPhantomSubjectToVideo.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/WanPhantomSubjectToVideo)

[WanTrackToVideo](https://docs.comfy.org/ru/built-in-nodes/WanTrackToVideo)[Создать цветную маску SCAIL-2](https://docs.comfy.org/ru/built-in-nodes/SCAIL2ColoredMask)

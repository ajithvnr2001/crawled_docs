---
url: https://docs.comfy.org/ru/built-in-nodes/GetLatentSize/
title: \u041f\u043e\u043b\u0443\u0447\u0438\u0442\u044c \u0440\u0430\u0437\u043c\u0435\u0440 latent \u0438\u0437\u043e\u0431\u0440\u0430\u0436\u0435\u043d\u0438\u044f/\u0432\u0438\u0434\u0435\u043e - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:24.361730+00:00
---

# Получить размер latent изображения/видео - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/GetLatentSize/

латентный

# Получить размер latent изображения/видео - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Читает латент изображения или видео и возвращает его ширину, высоту, количество кадров и размер пакета

Копировать страницуКопировать страницу

Читает латент изображения или видео и возвращает его ширину, высоту, количество кадров и размер пакета, чтобы геометрию можно было повторно использовать без декодирования латента. Используйте его для задания размера шумовых масок, выравнивания разрешений или расчёта перекрытий при тайлинге сэмплера. Измеренные значения также отображаются на самом узле.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`latent`| Латент изображения или видео для анализа. Если латент содержит несколько потоков, измеряется первый.| LATENT| Да| -  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`width`| Ширина латента, в латентных ячейках, а не в пикселях.| INT  
`height`| Высота латента, в латентных ячейках, а не в пикселях.| INT  
`frames`| Количество кадров в латенте. У латентов изображений один кадр.| INT  
`batch_size`| Количество латентов в пакете.| INT  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/GetLatentSize/ru.md)

* * *

**Source fingerprint (SHA-256):** `f75b3347cb1853b035b0bb283d5487ab1532d561d66d3cae3c67f54bf693d31a`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/GetLatentSize.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/GetLatentSize)

[Захват с веб-камеры](https://docs.comfy.org/ru/built-in-nodes/WebcamCapture)[Декодирование VSR](https://docs.comfy.org/ru/built-in-nodes/VSRDecode)

---
url: https://docs.comfy.org/ru/built-in-nodes/FrameInterpolationModelLoader/
title: \u0417\u0430\u0433\u0440\u0443\u0437\u043a\u0430 \u043c\u043e\u0434\u0435\u043b\u0438 \u0438\u043d\u0442\u0435\u0440\u043f\u043e\u043b\u044f\u0446\u0438\u0438 \u043a\u0430\u0434\u0440\u043e\u0432 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:22.792823+00:00
---

# Загрузка модели интерполяции кадров - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/FrameInterpolationModelLoader/

Loaders

# Загрузка модели интерполяции кадров - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел загружает файл модели интерполяции кадров и подготавливает его для использования в рабочем процессе.

Копировать страницуКопировать страницу

Этот узел загружает файл модели интерполяции кадров и подготавливает его для использования в рабочем процессе. Он автоматически определяет, является ли файл моделью FILM или RIFE, и настраивает модель для доступного оборудования.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`название модели`| Выберите модель интерполяции кадров для загрузки. Модели должны быть размещены в папке ‘frame_interpolation’.| COMBO| Да| Список файлов моделей в папке `frame_interpolation`  
  
Примечание: узел поддерживает форматы моделей FILM и RIFE. Если выбранный файл не относится к распознанному формату, возникает ошибка.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`FRAME_INTERPOLATION_MODEL`| Загруженная и настроенная модель интерполяции кадров, готовая к использованию в других узлах.| INTERP_MODEL  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/FrameInterpolationModelLoader/ru.md)

* * *

**Source fingerprint (SHA-256):** `21f470ee2852dbd1b332ac4a506eaa20dc8578c04b63c4fe1a072878b57beaba`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/FrameInterpolationModelLoader.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/FrameInterpolationModelLoader)

[Двойной загрузчик CLIP](https://docs.comfy.org/ru/built-in-nodes/DualCLIPLoader)[Загрузчик GLIGEN](https://docs.comfy.org/ru/built-in-nodes/GLIGENLoader)

---
url: https://docs.comfy.org/ru/built-in-nodes/LoadMoGeModel/
title: \u0417\u0430\u0433\u0440\u0443\u0437\u0438\u0442\u044c MoGe \u043c\u043e\u0434\u0435\u043b\u044c - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:36.999150+00:00
---

# Загрузить MoGe модель - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/LoadMoGeModel/

Loaders

# Загрузить MoGe модель - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Загружает модель MoGe (Monocular Geometry) из файла и подготавливает её к использованию в задачах оценки геометрии.

Копировать страницуКопировать страницу

Загружает модель MoGe (Monocular Geometry) из файла и подготавливает её к использованию в задачах оценки геометрии. Узел считывает выбранный файл модели из папки `geometry_estimation` и инициализирует модель MoGe с сохранёнными весами.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`model_name`| Имя файла модели MoGe для загрузки. Выберите из файлов моделей, доступных в папке `geometry_estimation` вашей установки ComfyUI.| COMBO| Да| Список доступных файлов моделей в папке `geometry_estimation`  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`MOGE_MODEL`| Загруженный экземпляр модели MoGe, готовый к использованию в рабочих процессах оценки геометрии.| MOGE_MODEL  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/LoadMoGeModel/ru.md)

* * *

**Source fingerprint (SHA-256):** `b5b55f94d3762852d5a1480c0b00d15da4e534adbeb544bf7c47da012e5a6353`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/LoadMoGeModel.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/LoadMoGeModel)

[Загрузить MediaPipe Face Landmarker](https://docs.comfy.org/ru/built-in-nodes/LoadMediaPipeFaceLandmarker)[Загрузка LoRA (Обход) (для отладки)](https://docs.comfy.org/ru/built-in-nodes/LoraLoaderBypass)

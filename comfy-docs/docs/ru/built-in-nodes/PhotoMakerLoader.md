---
url: https://docs.comfy.org/ru/built-in-nodes/PhotoMakerLoader/
title: \u0417\u0430\u0433\u0440\u0443\u0437\u0447\u0438\u043a PhotoMaker - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:48.516846+00:00
---

# Загрузчик PhotoMaker - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/PhotoMakerLoader/

Loaders

# Загрузчик PhotoMaker - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел PhotoMakerLoader загружает модель PhotoMaker из доступных файлов моделей.

Копировать страницуКопировать страницу

Узел PhotoMakerLoader загружает модель PhotoMaker из доступных файлов моделей. Он читает выбранный файл, загружает веса ID-энкодера и подготавливает ID-энкодер PhotoMaker для использования в задачах генерации изображений на основе идентичности. Этот узел помечен как экспериментальный и предназначен для тестирования.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`название_модели_photomaker`| Имя загружаемого файла модели PhotoMaker. Доступные варианты определяются файлами моделей, присутствующими в папке `photomaker`.| COMBO| Да| Доступно несколько вариантов (динамически заполняется из папки `photomaker`)  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`photomaker_model`| Загруженная модель PhotoMaker, содержащая ID-энкодер и готовая к использованию в операциях кодирования идентичности.| PHOTOMAKER  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/PhotoMakerLoader/ru.md)

* * *

**Source fingerprint (SHA-256):** `1b26630fadbdc144cd42ca7393f743b079ee7463deb9c8b31b628b5dc7432317`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/PhotoMakerLoader.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/PhotoMakerLoader)

[Загрузка модели оптического потока](https://docs.comfy.org/ru/built-in-nodes/OpticalFlowLoader)[QuadrupleCLIPLoader](https://docs.comfy.org/ru/built-in-nodes/QuadrupleCLIPLoader)

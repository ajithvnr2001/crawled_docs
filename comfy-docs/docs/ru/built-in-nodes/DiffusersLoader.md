---
url: https://docs.comfy.org/ru/built-in-nodes/DiffusersLoader/
title: \u0417\u0430\u0433\u0440\u0443\u0437\u0447\u0438\u043a \u0434\u0438\u0444\u0444\u0443\u0437\u043e\u0440\u043e\u0432 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:17.996168+00:00
---

# Загрузчик диффузоров - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/DiffusersLoader/

Loaders

# Загрузчик диффузоров - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел DiffusersLoader загружает предварительно обученные модели, сохранённые в формате diffusers.

Копировать страницуКопировать страницу

Узел DiffusersLoader загружает предварительно обученные модели, сохранённые в формате diffusers. Он выполняет поиск в настроенных папках `diffusers` на наличие каталогов, содержащих файл `model_index.json`, позволяет выбрать один из них и загружает его как компоненты MODEL, CLIP и VAE, используемые в конвейере. Этот узел устарел, но остаётся доступным для совместимости с моделями diffusers от Hugging Face.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`путь_модели`| Путь к каталогу модели diffusers для загрузки. Узел автоматически сканирует настроенные папки diffusers на наличие допустимых моделей и выводит список доступных вариантов.| COMBO| Да| Доступно несколько вариантов  
(автоматически заполняется из папок diffusers)  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
MODEL| Загруженный компонент модели из формата diffusers.| MODEL  
CLIP| Загруженный компонент CLIP-модели из формата diffusers.| CLIP  
VAE| Загруженный компонент VAE (вариационного автокодировщика) из формата diffusers.| VAE  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/DiffusersLoader/ru.md)

* * *

**Source fingerprint (SHA-256):** `75238342d05eac7528f981a2d4544accb6053891cd078a77751cc838054225d4`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/DiffusersLoader.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/DiffusersLoader)

[Загрузить модель ControlNet (дифф)](https://docs.comfy.org/ru/built-in-nodes/DiffControlNetLoader)[Двойной загрузчик CLIP](https://docs.comfy.org/ru/built-in-nodes/DualCLIPLoader)

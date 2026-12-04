---
url: https://docs.comfy.org/ru/built-in-nodes/LoadTrainingDataset/
title: \u0417\u0430\u0433\u0440\u0443\u0437\u0438\u0442\u044c \u043e\u0431\u0443\u0447\u0430\u044e\u0449\u0438\u0439 \u043d\u0430\u0431\u043e\u0440 \u0434\u0430\u043d\u043d\u044b\u0445 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:37.090536+00:00
---

# Загрузить обучающий набор данных - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/LoadTrainingDataset/

Training

# Загрузить обучающий набор данных - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел загружает закодированный набор данных для обучения (латентные векторы и conditioning), который ранее был сохранён на диск.

Копировать страницуКопировать страницу

Этот узел загружает закодированный набор данных для обучения (латентные векторы и conditioning), который ранее был сохранён на диск. Он читает все файлы сегментов данных `shard_*.pkl` из выбранной папки набора данных в каталоге datasets и возвращает объединённые латентные векторы и данные conditioning для использования в рабочих процессах обучения.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`folder_name`| Сохранённый набор данных для загрузки из каталога datasets.| COMBO| Да| Один вариант на каждую папку набора данных, найденную в каталоге datasets  
  
Примечание: варианты для `folder_name` создаются автоматически путём сканирования каталога datasets. Подпапка считается набором данных, если она содержит файл `metadata.json` или хотя бы один файл `.safetensors` (сканирование не заходит внутрь папки, которая соответствует этому условию). Выбранная папка набора данных ищется среди всех настроенных корневых каталогов datasets, и имя папки должно указывать на подпапку внутри одного из этих корневых каталогов. Узел читает все файлы с именем `shard_*.pkl` в выбранной папке в отсортированном порядке и выдаёт ошибку, если не найдено ни одного файла сегмента или если папку не удаётся найти.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`latents`| Список латентных словарей (выходной список), где каждый словарь содержит ключ `"samples"` с тензором.| LATENT  
`conditioning`| Список списков conditioning (выходной список), где каждый внутренний список содержит данные conditioning для соответствующего образца.| CONDITIONING  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/LoadTrainingDataset/ru.md)

* * *

**Source fingerprint (SHA-256):** `9f914b27f067460f6f3b54f3f2a7bb793c65b99c85e8aa14ab64894be26bd816`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/LoadTrainingDataset.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/LoadTrainingDataset)

[Декодирование чередования SenseNova](https://docs.comfy.org/ru/built-in-nodes/SenseNovaInterleaveDecode)[Построить график потерь](https://docs.comfy.org/ru/built-in-nodes/LossGraphNode)

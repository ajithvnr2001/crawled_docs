---
url: https://docs.comfy.org/ru/built-in-nodes/SaveTrainingDataset/
title: \u0421\u043e\u0445\u0440\u0430\u043d\u0438\u0442\u044c \u043e\u0431\u0443\u0447\u0430\u044e\u0449\u0438\u0439 \u043d\u0430\u0431\u043e\u0440 \u0434\u0430\u043d\u043d\u044b\u0445 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:04.594494+00:00
---

# Сохранить обучающий набор данных - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/SaveTrainingDataset/

Training

# Сохранить обучающий набор данных - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел сохраняет закодированный набор данных для обучения на диск для эффективной загрузки во время обучения.

Копировать страницуКопировать страницу

Этот узел сохраняет закодированный набор данных для обучения на диск для эффективной загрузки во время обучения. Он принимает латенты изображений и соответствующее текстовое кондиционирование, разбивает их на более мелкие файлы, называемые шардами, и сохраняет их в папке внутри каталога datasets. Он также записывает файл метаданных с описанием набора данных.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`latents`| Список словарей латентов из MakeTrainingDataset.| LATENT| Да| N/A  
`conditioning`| Список списков кондиционирования из MakeTrainingDataset.| CONDITIONING| Да| N/A  
`folder_name`| Имя папки для сохранения набора данных внутри каталога datasets. Разрешены подпапки, например ‘project/run1’. (по умолчанию: “training_dataset”)| STRING| Да| N/A  
`shard_size`| Количество образцов на файл-шард. (по умолчанию: 1000)| INT| Да| от 1 до 100000  
  
**Примечание:** Количество элементов в `latents` должно точно совпадать с количеством элементов в `conditioning`; узел выдаёт ошибку, если эти количества не совпадают. Значение `folder_name` должно указывать на подпапку каталога datasets (например, `my_dataset`) — оно не может быть самим каталогом datasets, а имена папок, которые при разрешении оказываются за пределами каталога datasets, отклоняются. Параметр `shard_size` является расширенной настройкой.

## Выходы

Этот узел не создаёт никаких выходных данных. Его функция — сохранять файлы на диск. Каждый шард сохраняется как файл `shard_XXXX.pkl` в выбранной папке, а файл `metadata.json` фиксирует общее количество образцов, количество шардов и размер шарда.

> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/SaveTrainingDataset/ru.md)

* * *

**Source fingerprint (SHA-256):** `6d7b63a24ac42907b0f4a1358712cd0ed085982ecd308bce87e5376d9bbc2274`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/SaveTrainingDataset.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/SaveTrainingDataset)

[Группировка по разрешению](https://docs.comfy.org/ru/built-in-nodes/ResolutionBucket)[Обучить LoRA](https://docs.comfy.org/ru/built-in-nodes/TrainLoraNode)

---
url: https://docs.comfy.org/ru/built-in-nodes/OpticalFlowLoader/
title: \u0417\u0430\u0433\u0440\u0443\u0437\u043a\u0430 \u043c\u043e\u0434\u0435\u043b\u0438 \u043e\u043f\u0442\u0438\u0447\u0435\u0441\u043a\u043e\u0433\u043e \u043f\u043e\u0442\u043e\u043a\u0430 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:47.289599+00:00
---

# Загрузка модели оптического потока - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/OpticalFlowLoader/

Loaders

# Загрузка модели оптического потока - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Загружает модель оптического потока из папки models/opticalflow/.

Копировать страницуКопировать страницу

Загружает модель оптического потока из папки `models/optical_flow/`. В настоящее время поддерживается только формат RAFT-large из torchvision, который используется узлом VOIDWarpedNoise. ComfyUI не загружает веса оптического потока автоматически; вы должны вручную поместить файл контрольной точки в каталог `models/optical_flow/`.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`model_name`| Модель оптического потока для загрузки. Файлы должны быть размещены в папке `optical_flow`. В настоящее время поддерживается только `raft_large.pth` из torchvision.| COMBO| Да| Список файлов в папке `models/optical_flow/`  
  
Примечание: выбранная контрольная точка должна быть state dict формата RAFT-large из torchvision, содержащим ключи с префиксами `feature_encoder.`, `context_encoder.` и `update_block.`. Если файл не соответствует этому формату, узел вызывает ValueError.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`OPTICAL_FLOW`| Загруженная модель оптического потока, переведённая в режим оценки, с точностью fp16 на устройствах, которые её поддерживают и без `--force-fp32` (иначе float32), обёрнутая в ModelPatcher для использования с другими узлами.| OPTICAL_FLOW  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/OpticalFlowLoader/ru.md)

* * *

**Source fingerprint (SHA-256):** `82e5d747679ede113ec4d72fd6eda4b8f20d098832612bebf26ef65de8b4b3dc`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/OpticalFlowLoader.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/OpticalFlowLoader)

[ModelPatchLoader](https://docs.comfy.org/ru/built-in-nodes/ModelPatchLoader)[Загрузчик PhotoMaker](https://docs.comfy.org/ru/built-in-nodes/PhotoMakerLoader)

---
url: https://docs.comfy.org/ru/built-in-nodes/SaveLoRANode/
title: SaveLoRANode - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:04.049127+00:00
---

# SaveLoRANode - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/SaveLoRANode/

Model Merging

# SaveLoRANode - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел SaveLoRA сохраняет модели LoRA (Low-Rank Adaptation) в ваш выходной каталог.

Копировать страницуКопировать страницу

Узел SaveLoRA сохраняет модели LoRA (Low-Rank Adaptation) в ваш выходной каталог. Он принимает модель LoRA на вход и создает файл safetensors с автоматически сгенерированным именем. Вы можете настроить префикс имени файла и при необходимости включить количество шагов обучения в имя файла для лучшей организации.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`lora`| Модель LoRA для сохранения. Не используйте модель со слоями LoRA.| LORA_MODEL| Да| -  
`prefix`| Префикс для сохраняемого файла LoRA (по умолчанию: “loras/ComfyUI_trained_lora”).| STRING| Да| -  
`steps`| Необязательно: количество шагов, на которых обучалась LoRA, используется для именования сохраняемого файла.| INT| Нет| -  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
 _Нет_|  Этот узел не возвращает никаких выходных данных, но сохраняет модель LoRA в выходной каталог.| -  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/SaveLoRANode/ru.md)

* * *

**Source fingerprint (SHA-256):** `06a1067433aa4b720b51050b09fbad4870caf12c5e92f788d44ea022a39efef4`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/SaveLoRANode.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/SaveLoRANode)

[DeprecatedDiffusersLoader](https://docs.comfy.org/ru/built-in-nodes/DeprecatedDiffusersLoader)[Мульти-GPU разделение CFG](https://docs.comfy.org/ru/built-in-nodes/MultiGPU_WorkUnits)

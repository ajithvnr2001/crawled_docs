---
url: https://docs.comfy.org/ru/built-in-nodes/SaveLoRA/
title: \u0421\u043e\u0445\u0440\u0430\u043d\u0438\u0442\u044c \u0432\u0435\u0441\u0430 LoRA - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:04.804810+00:00
---

# Сохранить веса LoRA - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/SaveLoRA/

Merging

# Сохранить веса LoRA - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Узел SaveLoRA сохраняет модель LoRA (Low-Rank Adaptation) в файл.

Копировать страницуКопировать страницу

Узел SaveLoRA сохраняет модель LoRA (Low-Rank Adaptation) в файл. Он принимает модель LoRA в качестве входа и записывает её в файл `.safetensors` в выходном каталоге. Вы можете указать префикс имени файла и необязательное количество шагов, которое будет включено в итоговое имя файла.

## Входы

Параметр| Описание| Тип данных| Обязательный| Диапазон  
---|---|---|---|---  
`lora`| Модель LoRA для сохранения. Не используйте модель со слоями LoRA.| LORA_MODEL| Да| N/A  
`prefix`| Префикс для имени сохраняемого файла LoRA (по умолчанию: “loras/ComfyUI_trained_lora”).| STRING| Да| N/A  
`steps`| Необязательно: количество шагов, за которое обучалась LoRA; используется для имени сохраняемого файла.| INT| Нет| N/A  
  
**Примечание:** Вход `lora` должен быть чистой моделью LoRA. Не передавайте базовую модель, к которой применены слои LoRA. **Примечание:** Файл сохраняется в выходном каталоге ComfyUI с расширением `.safetensors`. Имя файла формируется из `prefix` и счётчика с ведущими нулями (5 цифр), чтобы избежать перезаписи существующих файлов. Если указан `steps`, количество шагов также включается в имя файла (например, `1000_steps` для 1000 шагов). **Примечание:** Этот узел помечен как экспериментальный.

## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
 _None_|  Этот узел не выводит данные в рабочий процесс. Это выходной узел, который сохраняет файл на диск.| N/A  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/SaveLoRA/ru.md)

* * *

**Source fingerprint (SHA-256):** `02f1d15dd7a5181666f2dbf06c45c07b12c4a178985464e07b5f613bd628f906`

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/SaveLoRA.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/SaveLoRA)

[Сохранить модель](https://docs.comfy.org/ru/built-in-nodes/ModelSave)[Сохранить VAE](https://docs.comfy.org/ru/built-in-nodes/VAESave)

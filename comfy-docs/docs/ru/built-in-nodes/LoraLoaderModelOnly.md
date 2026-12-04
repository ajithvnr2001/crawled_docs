---
url: https://docs.comfy.org/ru/built-in-nodes/LoraLoaderModelOnly/
title: \u0417\u0430\u0433\u0440\u0443\u0437\u0447\u0438\u043a LoRA (\u0422\u043e\u043b\u044c\u043a\u043e \u043c\u043e\u0434\u0435\u043b\u044c) - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:37.688666+00:00
---

# Загрузчик LoRA (Только модель) - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/LoraLoaderModelOnly/

изображение

# Загрузчик LoRA (Только модель) - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел обнаруживает модели, расположенные в папке ComfyUI/models/loras, а также считывает модели из дополнительных путей

Копировать страницуКопировать страницу

Этот узел обнаруживает модели, расположенные в папке `ComfyUI/models/loras`, а также считывает модели из дополнительных путей, указанных в файле extra_model_paths.yaml. Иногда может потребоваться **обновить интерфейс ComfyUI** , чтобы он смог прочитать файлы моделей из соответствующей папки. Данный узел специализируется на загрузке LoRA-модели без необходимости использования CLIP-модели, фокусируясь на улучшении или модификации заданной модели на основе параметров LoRA. Он позволяет динамически регулировать силу воздействия модели через параметры LoRA, обеспечивая точный контроль над поведением модели.

## Входные данные

Поле| Описание| Тип Comfy  
---|---|---  
`модель`| Базовая модель для модификаций, к которой будут применены корректировки LoRA.| `MODEL`  
`название_lora`| Имя загружаемого LoRA-файла, определяющее корректировки, применяемые к модели.| `COMBO[STRING]`  
`сила_модели`| Определяет интенсивность корректировок LoRA: более высокие значения указывают на более сильные модификации.| `FLOAT`  
  
## Выходные данные

Поле| Описание| Тип данных  
---|---|---  
`модель`| Модифицированная модель с применёнными корректировками LoRA, отражающая изменения в поведении или возможностях модели.| `MODEL`  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/LoraLoaderModelOnly/ru.md)

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/LoraLoaderModelOnly.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/LoraLoaderModelOnly)

[Загрузить LoRA](https://docs.comfy.org/ru/built-in-nodes/LoraLoader)[Painter](https://docs.comfy.org/ru/built-in-nodes/Painter)

---
url: https://docs.comfy.org/ru/built-in-nodes/ControlNetLoader/
title: \u0417\u0430\u0433\u0440\u0443\u0437\u0438\u0442\u044c \u043c\u043e\u0434\u0435\u043b\u044c ControlNet - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:15.810459+00:00
---

# Загрузить модель ControlNet - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/ControlNetLoader/

Loader

# Загрузить модель ControlNet - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел обнаруживает модели, расположенные в папке ComfyUI/models/controlnet, а также считывает модели из дополнительных путей

Копировать страницуКопировать страницу

Этот узел обнаруживает модели, расположенные в папке `ComfyUI/models/controlnet`, а также считывает модели из дополнительных путей, настроенных в файле extra_model_paths.yaml. В некоторых случаях может потребоваться **обновить интерфейс ComfyUI** , чтобы он смог прочитать файлы моделей из соответствующей папки. Узел ControlNetLoader предназначен для загрузки модели ControlNet из указанного пути. Он играет ключевую роль в инициализации моделей ControlNet, которые необходимы для применения механизмов управления над сгенерированным контентом или изменения существующего контента на основе управляющих сигналов.

## Входные данные

Поле| Описание| Тип Comfy  
---|---|---  
`название_control_net`| Указывает имя загружаемой модели ControlNet, используемое для поиска файла модели в заданной структуре каталогов.| `COMBO[STRING]`  
  
## Выходные данные

Поле| Описание| Тип Comfy  
---|---|---  
`control_net`| Возвращает загруженную модель ControlNet, готовую к использованию для управления или изменения процессов генерации контента.| `CONTROL_NET`  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ControlNetLoader/ru.md)

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/ControlNetLoader.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/ControlNetLoader)

[Декодирование VSR](https://docs.comfy.org/ru/built-in-nodes/VSRDecode)[TextEncodeAceStepAudio](https://docs.comfy.org/ru/built-in-nodes/TextEncodeAceStepAudio)

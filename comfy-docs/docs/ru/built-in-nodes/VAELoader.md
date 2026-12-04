---
url: https://docs.comfy.org/ru/built-in-nodes/VAELoader/
title: \u0417\u0430\u0433\u0440\u0443\u0437\u0438\u0442\u044c VAE - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:47:17.939756+00:00
---

# Загрузить VAE - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/VAELoader/

Loaders

# Загрузить VAE - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел обнаруживает модели, расположенные в папке ComfyUI/models/vae, а также считывает модели из дополнительных путей

Копировать страницуКопировать страницу

Этот узел обнаруживает модели, расположенные в папке `ComfyUI/models/vae`, а также считывает модели из дополнительных путей, указанных в файле extra_model_paths.yaml. Иногда может потребоваться **обновить интерфейс ComfyUI** , чтобы он смог прочитать файлы моделей из соответствующей папки. Узел VAELoader предназначен для загрузки вариационных автоэнкодеров (VAE), специально адаптированных для работы как со стандартными, так и с приближенными VAE. Он поддерживает загрузку VAE по имени, включая специализированную обработку моделей ‘taesd’ и ‘taesdxl’, и динамически настраивается в зависимости от конкретной конфигурации VAE.

## Входные данные

Поле| Описание| Comfy dtype  
---|---|---  
`название_vae`| Указывает имя загружаемого VAE, определяя, какая модель VAE будет получена и загружена, с поддержкой ряда предопределенных имен VAE, включая ‘taesd’ и ‘taesdxl.| `COMBO[STRING]`  
  
## Выходные данные

Поле| Описание| Тип данных  
---|---|---  
`vae`| Возвращает загруженную модель VAE, готовую к дальнейшим операциям, таким как кодирование или декодирование. Выходные данные представляют собой объект модели, инкапсулирующий состояние загруженной модели.| `VAE`  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/VAELoader/ru.md)

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/VAELoader.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/VAELoader)

[Загрузить модель апскейла](https://docs.comfy.org/ru/built-in-nodes/UpscaleModelLoader)[Слияние моделей Auraflow](https://docs.comfy.org/ru/built-in-nodes/ModelMergeAuraflow)
